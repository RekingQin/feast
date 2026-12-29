# 01｜三种状态、两条读取路径

[全景与版本](00-landscape.md) · [导航](README.md)

## 系统上下文

【设计推断】先把系统拆成三个可以独立变化的事实：**定义**（这个名字指什么）、**历史**（什么时间发生过什么）、**服务副本**（现在能按键读到什么）。另有部署状态（这些进程是否就绪）。同一个 `FeatureStore` 名字既指 Python 对象也指 Kubernetes 自定义资源，两者没有共同的进程内生命周期。

```mermaid
flowchart LR
  Repo["Python 定义 + YAML"] --> CLI["feast apply"]
  CLI --> SDK["Python FeatureStore"]
  SDK -->|定义与进度| R[(Registry)]
  SDK -->|按样本时间查询| H["OfflineStore"]
  H <--> D[(文件或数仓)]
  H -->|训练集| T["训练 / 批评分"]
  SDK -->|物化任务| E["ComputeEngine"]
  H -->|源数据| E
  E -->|批写| O[(在线存储)]
  P["事件生产者"] -->|Push| SDK
  SDK -->|在线写入或查询| O
  C["预测服务"] --> S["Python HTTP 或 Go 服务"]
  S -->|元数据| R
  S -->|按键读取| O
  K["Kubernetes Operator"] -.部署.-> S
```

【源码确认】图中线上两条箭头表示逻辑依赖。Python 路由会复用 SDK，Go 自己初始化 Registry 和 OnlineStore，并可另接转换服务，**不是每个请求都跨语言 RPC**。证据：`sdk/python/feast/feature_server.py:738-788`、`go/internal/feast/featurestore.go:49-82`、`go/internal/feast/featurestore.go:90-130`。控制器在 `infra/feast-operator/internal/controller/featurestore_controller.go:144-180` 和 `infra/feast-operator/internal/controller/featurestore_controller.go:184-212` 依次处理默认值、授权部署、服务部署和状态更新；这不是实体查询路径。

## 模块划分：谁拥有状态

```mermaid
flowchart TB
  subgraph Definitions["声明层"]
    Entity --> View["FeatureView"]
    Source["DataSource"] --> View
    View --> Projection["投影 / 别名"]
    Projection --> Service["FeatureService"]
    Projection --> ODFV["OnDemandFeatureView"]
    Input["请求数据"] --> ODFV
  end
  subgraph Control["定义发布"]
    RepoContents --> Diff["RegistryDiff 与 InfraDiff"]
    Diff --> Meta["Registry 对象"]
    Diff --> Resources["存储资源"]
  end
  subgraph Data["数据执行"]
    Job["RetrievalJob"] --> Frame["表 / DataFrame"]
    Task["MaterializationTask"] --> Write["在线写入"]
    Keys["实体键与列投影"] --> Response["OnlineResponse"]
  end
  Definitions --> RepoContents
  Meta --> Data
  Resources --> Write
```

【源码确认】`protos/feast/core/Registry.proto:41-62` 将实体、数据源、普通/流式/按需视图、服务、历史版本及 `Infra` 放在同一协议；不含每次查询返回的实体值矩阵。`sdk/python/feast/repo_operations.py:389-456` 的全仓发布先算保留/删除集合，再分计划与直接路径，自动基线作业在后。图画出计划路径；直接路径在 `sdk/python/feast/feature_store.py:1910-1950` 传保留/删除集合给 Provider，再提交 Registry、按模式刷新和发送事件。切勿把这个顺序套到所有后端的所有分支。

【设计推断】`FeatureService` 是模型消费的列集合，不是运行的 HTTP 服务。`FeatureView` 是定义，不等于已有物理表；表存在也不等于已填值。问题定位时按“引用能否解析 → 源表是否有合格行 → 写入使用什么键 → 客户端如何解释状态”逐层检查，比看到空值就重新发布更容易区分原因。

## 依赖图：以默认 Python 路径为例

```mermaid
flowchart TD
  Entry["CLI / FastAPI / 直接调用"] --> FS["FeatureStore"]
  FS --> Config["RepoConfig"]
  FS --> R["BaseRegistry"]
  FS --> P["Provider"]
  R --> File["Registry + RegistryStore"]
  R --> Other["SQL / Snowflake / Remote"]
  P --> Pass["PassthroughProvider"]
  Pass --> On["OnlineStore"]
  Pass --> Off["OfflineStore"]
  Pass --> Batch["ComputeEngine"]
  Batch --> On
  Batch --> Off
  On -.解析视图.-> R
  Off -.查询上下文.-> R
```

【源码确认】箭头表示调用或注入，不是继承图。对应四个接缝：

1. `FeatureStore.__init__ → registry / provider`：明确 `config` 和 `fs_yaml_file` 互斥，路径缺省为当前目录。构造只初始化缓存、`ContextVar` 与空句柄；Registry 第一次访问时选择具体实现，Provider 也按需获取。项目名可由请求上下文覆盖并用 token 恢复。见 `sdk/python/feast/feature_store.py:217-255`、`sdk/python/feast/feature_store.py:451-510`。
2. `get_provider → import_class → cls(config)`：`local/aws/gcp/azure` 指向同一个 `PassthroughProvider`，另有专用 Provider 和点分路径。不能从云名推断一定调用某个 SDK。`sdk/python/feast/infra/provider.py:42-50`、`sdk/python/feast/infra/provider.py:570-585`。
3. `PassthroughProvider.batch_engine` 接受字符串或含 `type` 的字典，按映射导入类并注入两种存储；缺 `type` 报 `ValueError`，非支持形态报 `RuntimeError`。`update_infra` 对线上保留集过滤 `online`，对引擎传的是未过滤集合。见 `sdk/python/feast/infra/passthrough_provider.py:176-242`、`sdk/python/feast/infra/passthrough_provider.py:244-287`。
4. `get_online_features` 把 Registry、project 和查询选项一同下传，分组与预计算决策在 OnlineStore；历史调用则返回后端的 `RetrievalJob`。同一个 Provider 的 `materialize_single_feature_view` 创建 task，检查单 job 和错误；遇到 ODFV 有独立提前返回分支。见 `sdk/python/feast/infra/passthrough_provider.py:376-428`、`sdk/python/feast/infra/online_stores/online_store.py:287-362`、`sdk/python/feast/infra/passthrough_provider.py:605-667`。

【运行验证】通过 `PYTHONPATH` 从本提交 `sdk/python` 导入，实例化 local 模板后得到 `my_project`、`_registry=None`、`_provider=None`；接着访问属性得到 `PassthroughProvider / DaskOfflineStore / LocalComputeEngine`。这验证了该模板的实际组合，未据此推断云环境默认值。

【设计推断】延迟初始化把可选依赖及连接开销移到首次访问；统一抽象让脚本和服务复用代码，但连接建立、异步能力、历史过滤与重复写语义仍须逐实现核对。将“配置可构造”“首次读成功”“发布后多副本都看到新版本”作为三项独立验收条件。
