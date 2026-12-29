# 02｜让同一组特征经过发布、训练和服务

[导航](README.md) · [架构](01-architecture.md) · [本地实验证据](05-validation.md)

以下沿一条业务线追踪：实体 `account` 的连接键是 `id`，视图 `stats` 的特征为 `x`，输入是带 `ts`、`created` 的 Parquet，通过 `PushSource("incoming")` 也能写入。按实际控制入口分开看，不要求线上请求之前必然有一次历史查询。

## 1. 进程启动与定义发布

```mermaid
sequenceDiagram
    participant C as CLI
    participant F as FeatureStore
    participant R as Registry
    participant I as 基础设施
    C->>C: chdir 参数、YAML、日志和仓库模块
    C->>F: 创建实例，访问 registry 和 provider
    F->>R: 初始化快照，读已有定义
    C->>C: 计算仓库保留与删除集合
    alt local + sqlite 仓库级发布
        C->>F: plan
        F-->>C: RegistryDiff、InfraDiff、目标 Infra
        C->>F: _apply_diffs
        F->>I: infra_diff.update
        F->>R: 定义差异，随后更新 Infra 并提交
    else 其他仓库级发布
        C->>F: apply，partial 为 false
        F->>R: 按对象登记及删除
        F->>I: provider.update_infra
        F->>R: commit，按模式刷新
    end
```

【源码确认】入口是 `feast.cli.cli:cli → apply 子命令 → apply_total → apply_total_with_repo_instance`。CLI 上下文负责路径；`load_repo_config` 展开环境变量并校验 YAML。`parse_repo` 导入 Python 模块收集对象；数据源校验、视图推断和删除计算分别有自己的边界。见 `sdk/python/feast/cli/cli.py:119-157`、`sdk/python/feast/cli/cli.py:334-366`、`sdk/python/feast/repo_config.py:1013-1029`、`sdk/python/feast/repo_operations.py:535-582`、`sdk/python/feast/repo_operations.py:389-449`。

【源码确认】示例若通过 CLI 发布，命中 `_should_use_plan` 的本地分支；若直接 `s.apply([e, view])`，即便相同配置也走对象路径，默认 `partial=True`。差异路径 `finally` 清理进度条，不负责恢复刚变更的表。详细分支：[发布](modules/apply.md)、[定义](modules/model.md)、[Registry](modules/registry.md)。定位 `sdk/python/feast/feature_store.py:1159-1164`、`sdk/python/feast/feature_store.py:1545-1583`、`sdk/python/feast/feature_store.py:1625-1645`、`sdk/python/feast/feature_store.py:1910-1944`。

【设计推断】发布后首先分别验证：能从新进程按项目名取回视图、目标资源存在、视图下有可读数据。前两项通过不推出第三项。计划与正式发布之间如果有其他写者，不应把上次打印的差异当成已锁定的部署清单。

## 2. 历史查询：为什么拿到 job 后还会失败

```mermaid
sequenceDiagram
    participant T as 训练脚本
    participant F as SDK
    participant R as Registry
    participant O as DaskOfflineStore
    participant J as RetrievalJob
    T->>F: get_historical_features(samples, refs)
    F->>R: 展开投影、实体、ODFV 的输入
    F->>O: Provider 转交样本、视图、开关
    O-->>T: 作业对象和元数据
    T->>J: to_df
    J->>O: 求值闭包读取 Parquet
    O->>O: 键连接、时间过滤、排序选版本
    O-->>J: compute 后转 Arrow
    J->>J: 衍生列、删隐式列、可选验证
    J-->>T: pandas 训练表
```

【源码确认】`get_historical_features → PassthroughProvider.get_historical_features → DaskOfflineStore.get_historical_features` 先决议引用、校验请求和样本结构，返回包含求值函数的作业。`RetrievalJob.to_df → to_arrow → DaskRetrievalJob._to_arrow_internal` 才在该路径真正计算结果；框架会做额外转换和校验。见 `sdk/python/feast/feature_store.py:2146-2253`、`sdk/python/feast/infra/passthrough_provider.py:643-667`、`sdk/python/feast/infra/offline_stores/dask.py:205-264`、`sdk/python/feast/infra/offline_stores/dask.py:391-463`、`sdk/python/feast/infra/offline_stores/dask.py:118-127`、`sdk/python/feast/infra/offline_stores/offline_store.py:233-285`。

【运行验证】同一实体同一事件时间有两个版本，第二版在查询时刻之后才创建。默认读到修订值 6；显式过滤创建时间得到 4。不要仅凭 `created_timestamp_column` 已配置就宣称训练集没有使用事后更正。详见[离线检索](modules/offline.md)、[ODFV](modules/transform.md)。

## 3. 显式窗口与增量：停止点决定重跑方式

```mermaid
sequenceDiagram
    participant F as FeatureStore
    participant R as Registry
    participant P as PassthroughProvider
    participant E as LocalComputeEngine
    participant O as SQLite
    F->>R: 解析目标及既有区间
    opt 有状态且允许迁移
        F->>R: MATERIALIZING
    end
    F->>P: materialize_single_feature_view
    P->>E: materialize(task)
    E->>E: LocalFeatureBuilder.build → plan.execute
    loop 每个输出批
        E->>O: 写入实体键、值、时间
    end
    alt 已返回错误作业并带异常
        E-->>P: ERROR
        P-->>F: 抛出异常
        F->>R: 条件允许时恢复视图状态
    else 正常完成
        E-->>P: SUCCEEDED
        P-->>F: 返回
        F->>R: apply_materialization，登记区间
        F->>F: 检查受影响的预计算服务
    end
```

【源码确认】图限定普通视图、单视图调度与本地引擎。CLI 时间解析见 `sdk/python/feast/cli/cli.py:417-517`。增量起点取已有区间最大终点或按首跑策略计算；显式窗口由调用者给定。`MaterializationTask` 携带项目、视图、时间和进度回调；Local 构造 `ExecutionContext`，执行计划并将构图/执行异常存入 job。见 `sdk/python/feast/feature_store.py:2863-2899`、`sdk/python/feast/infra/passthrough_provider.py:605-641`、`sdk/python/feast/infra/compute_engines/local/compute.py:78-99`、`sdk/python/feast/infra/compute_engines/local/nodes.py:438-484`。

【源码确认】Provider 调用的异常恢复分支不包围其后的 `apply_materialization`。文件 Registry 恢复旧对象、加入区间、置 `AVAILABLE_ONLINE`、重新序列化。LabelView 则被拒绝。见 `sdk/python/feast/feature_store.py:3116-3183`、`sdk/python/feast/infra/registry/registry.py:1129-1170`。批量引擎、ODFV、远程调度另见[物化](modules/materialize.md)与[计算引擎](modules/engine.md)。

【设计推断】若写完最后一批后登记失败，线上可能已是新值而水位未变。先核对物理键和水位，再决定重放显式窗口、修复源数据还是检查 Registry。对追加和聚合写，先证明重复事件能被识别。

## 4. 实时更新和一次在线预测

```mermaid
sequenceDiagram
    participant A as 应用
    participant H as HTTP 服务
    participant F as SDK
    participant O as OnlineStore
    participant B as 批源
    A->>F: 同步 push，要求双写
    F->>O: 写入当前批
    F->>B: 检查源列并写入
    alt 列不符
        F-->>A: ValueError，先前在线写可能已成功
    else 成功
        F->>F: 检查预计算
    end
    A->>H: POST /get-online-features
    H->>F: 解析授权，异步读或在线程池读
    F->>O: 传入列、特征引用及 Registry
    O->>O: 按视图分组，去重、批读并按位置还原
    O-->>F: OnlineResponse
    F-->>H: proto 含值、状态和事件时间
    H-->>A: 转为 JSON
```

【源码确认】两个入口相互独立。图中 Push 是同步 SDK 调用，不等同于 HTTP 离线缓冲写。[Push](modules/push.md) 的双写有先后顺序；[在线检索](modules/online.md) 基类再区分预计算、窗口、最新和序列。普通 SQLite 读走 `online_read → IN 查询 → _populate_response_from_feature_data`，请求时转换发生在读取后、删列前。见 `sdk/python/feast/feature_store.py:3582-3630`、`sdk/python/feast/feature_server.py:738-788`、`sdk/python/feast/feature_store.py:4235-4248`、`sdk/python/feast/infra/online_stores/online_store.py:322-430`、`sdk/python/feast/infra/online_stores/sqlite.py:427-459`、`sdk/python/feast/utils.py:1937-1968`。

【运行验证】实验中请求 `[1,2,1]`，得到 `[8,None,8]`，两个 8 都已过期，2 是缺键。额外一列使双写抛错后，重读在线得到 11，源表没有 11。[复现实验](05-validation.md)包含完整断言。

## 5. 服务启动与退出

```mermaid
flowchart LR
  A["serve_command"] --> B["FeatureStore.serve"]
  B --> C["start_server / get_app"]
  C --> D["lifespan: initialize + 首次刷新"]
  D --> E["请求处理"]
  D --> F["可选定时刷新"]
  F --> F
  E --> G["退出：取消定时器、停止批写与执行器"]
  G --> H["关闭审计、await store.close"]
```

【源码确认】`serve_command` 校验 TLS 参数配对，`workers=-1` 时计算进程数；`FeatureStore.serve` 这里只接受 `http`。服务通过 `lifespan` 初始化，刷新 Registry 失败可记警告继续。退出阶段 `materialize_executor.shutdown(wait=False)`，不能将返回 202 当作工作已完成。见 `sdk/python/feast/cli/serve.py:128-171`、`sdk/python/feast/feature_store.py:4982-5021`、`sdk/python/feast/feature_server.py:645-709`。其他进程参考 [Go](modules/go.md)、[远端服务](modules/remote.md)、[Operator](modules/operator.md)。

【源码确认】`FeatureStore.close → PassthroughProvider.close → online_store.close` 是异步钩子；基类默认空实现。SQLite `_get_conn` 缓存连接，`teardown` 除了关连接还会删除数据库文件。**不能用 teardown 代替正常请求清理。** 见 `sdk/python/feast/feature_store.py:5353-5359`、`sdk/python/feast/infra/passthrough_provider.py:764-768`、`sdk/python/feast/infra/online_stores/online_store.py:1476-1480`、`sdk/python/feast/infra/online_stores/sqlite.py:264-272`、`sdk/python/feast/infra/online_stores/sqlite.py:552-574`。
