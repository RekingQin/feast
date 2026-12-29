# Feast Operator：从声明式配置到物化任务

[导航](../README.md)

## 设计目的、模块目录与输入输出

【源码确认】Operator 把一个命名空间内的 `FeatureStore` 声明转换为工作负载、访问入口和可查询状态。`api/v1/` 定义契约，`cmd/` 注册控制器，`internal/controller/` 处理事件与状态；其中 `authz/` 调谐授权，`services/` 组装资源，`handler/` 提供按所有者清理的操作。定位：`infra/feast-operator/api/v1/featurestore_types.go:1241-1256`、`infra/feast-operator/cmd/main.go:221-237`、`infra/feast-operator/internal/controller/featurestore_controller.go:184-212`、`infra/feast-operator/internal/controller/handler/handler.go:10-28`。

【源码确认】CRD 的组为 `feast.dev`，简称 `feast`，存储版本为 `v1`，另保留已弃用的 `v1alpha1`。`v1` 启用状态和伸缩子资源，伸缩接口分别读取期望副本数、实际副本数和标签选择器。定位：`infra/feast-operator/config/crd/bases/feast.dev_featurestores.yaml:7-29`、`infra/feast-operator/config/crd/bases/feast.dev_featurestores.yaml:15911-15929`、`infra/feast-operator/config/crd/bases/feast.dev_featurestores.yaml:25416-25419`。

【源码确认】输入以 `spec.feastProject` 标识项目，仓库来源在初始化、Git、镜像内置三者中选一。服务、授权、定时任务、物化参数分别配置。输出不只有 `phase`：`status.applied` 保存补齐默认值的规格，另有条件、服务地址、副本状态、客户端配置和定时任务名称。排查问题时，可以把用户提交的值与本轮控制器采用的值逐项对照。定位：`infra/feast-operator/api/v1/featurestore_types.go:238-277`、`infra/feast-operator/api/v1/featurestore_types.go:1203-1239`。

## 事件如何驱动一次调谐

【源码确认】管理器注入客户端、类型系统与可选指标，再启动控制器。除了主资源，控制器还监听受管的配置、部署、服务、卷声明、权限、定时任务和伸缩资源。远程注册表引用另有映射器：列出集群中的实例，跳过自身，把引用变更对象的实例重新入队。定位：`infra/feast-operator/cmd/main.go:230-241`、`infra/feast-operator/cmd/main.go:266-279`、`infra/feast-operator/internal/controller/featurestore_controller.go:264-304`、`infra/feast-operator/internal/controller/featurestore_controller.go:379-420`。

【源码确认】`Reconcile` 每次按命名空间与名称重新取对象，保留原状态副本。正常路径先应用默认值，再调谐授权，最后部署服务；任一步报错都会跳过后续部署步骤。下图依据 `infra/feast-operator/internal/controller/featurestore_controller.go:94-181`、`infra/feast-operator/internal/controller/featurestore_controller.go:184-260`。

```mermaid
flowchart TD
  A[主资源或子资源事件] --> B[读取 FeatureStore]
  B -->|不存在或删除中| C[清理指标与发现条目]
  B -->|正常| D[从规格构建生效配置]
  D --> E[部署授权与服务资源]
  D -->|失败| F[Failed]
  E -->|失败| F
  E -->|成功| G{主部署可用}
  G -->|否或读取失败| H[Pending]
  G -->|是| I[Ready]
  F --> J[仅在状态变化时回写]
  H --> J
  I --> J
  J --> K[返回调谐结果与错误]
```

【源码确认】每轮以规格深拷贝覆盖 `status.applied`，缺省选择项目初始化、启动时执行 `feast apply`、Kubernetes 授权。未显式禁用在线存储时补足其服务和持久化配置。切换授权模式还会清理上一种模式的相关角色或绑定。定位：`infra/feast-operator/internal/controller/services/util.go:89-108`、`infra/feast-operator/internal/controller/services/util.go:169-202`、`infra/feast-operator/internal/controller/services/util.go:215-221`、`infra/feast-operator/internal/controller/authz/authz.go:26-55`。

## 工作负载与资源生命周期

【源码确认】`FeastServices.Deploy` 要求本地注册表、在线或离线服务器至少有一个；本地注册表服务不能同时关闭两种协议。控制器按服务类型校验持久化，增删相应入口，再处理服务账号、批引擎权限、主部署、伸缩、干扰预算、血缘部署、客户端配置、发现信息、定时任务和监控。定位：`infra/feast-operator/internal/controller/services/services.go:104-169`、`infra/feast-operator/internal/controller/services/services.go:174-214`、`infra/feast-operator/internal/controller/services/services.go:1607-1629`。

【源码确认】主 Deployment 的同一 Pod 模板按需加入注册表、在线、离线、界面和 MCP 容器，同时挂载证书、持久卷及临时卷。初始化容器准备仓库，把环境变量中的 Base64 配置解码为服务端 `feature_store.yaml`，按开关追加执行 `apply` 的容器。客户端使用另行生成的 ConfigMap，其名字写进状态。定位：`infra/feast-operator/internal/controller/services/services.go:491-570`、`infra/feast-operator/internal/controller/services/services.go:943-1016`、`infra/feast-operator/internal/controller/services/services.go:1027-1058`、`infra/feast-operator/internal/controller/services/client.go:32-57`。

【源码确认】Service 与 Deployment 使用 `CreateOrUpdate`；PVC 只在查无对象时创建，已存在视为成功，不改写既有规格。配置自动伸缩后，部署构造器保留当前副本数，HPA 通过服务端应用管理；移除配置则尝试删除受管 HPA。删除助手只有在控制者引用与实例 UID 匹配时才发出删除请求。定位：`infra/feast-operator/internal/controller/services/services.go:408-448`、`infra/feast-operator/internal/controller/services/services.go:468-505`、`infra/feast-operator/internal/controller/services/scaling.go:46-86`、`infra/feast-operator/internal/controller/handler/handler.go:10-28`。

【设计推断】共用 Pod 使仓库准备和挂载可以复用，但主部署扩容也会复制同一模板里的其他容器。远程引用映射需要遍历实例，集群规模增长时还应观察单次事件引起的列表读取和队列长度。依据：`infra/feast-operator/internal/controller/services/services.go:503-539`、`infra/feast-operator/internal/controller/services/services.go:554-570`、`infra/feast-operator/internal/controller/featurestore_controller.go:389-420`。

【源码确认】主部署更新优先采用用户指定的发布策略；没有显式配置时，开启伸缩选择滚动更新，否则选择重建。对于已配置的注册表服务，控制器还会分别检查两种协议：启用时创建对应入口，关闭时尝试删除原入口。因此关闭 REST 无需撤下仍在使用的 gRPC 服务。定位：`infra/feast-operator/internal/controller/services/services.go:929-941`、`infra/feast-operator/internal/controller/services/services.go:334-367`。

## 就绪、重试与删除

【源码确认】部署步骤报错对应 `Ready=False` 和 `Failed`；主部署读取失败或没有可用条件则为 `Unknown` 和 `Pending`，还会尝试附加容器失败信息。代码设置五秒重排参数，但部署错误和状态写冲突也会返回非空错误，不能据此承诺固定五秒重试。发现登记依据是无返回错误，因此等待部署就绪的实例也可能被登记。定位：`infra/feast-operator/internal/controller/featurestore_controller.go:54-57`、`infra/feast-operator/internal/controller/featurestore_controller.go:144-181`、`infra/feast-operator/internal/controller/featurestore_controller.go:205-260`、`infra/feast-operator/internal/controller/services/services.go:2031-2063`。

【源码确认】带删除时间戳时，控制器删除指标并清理命名空间目录及 OpenLineage 发现条目，清理函数返回错误会中止本轮。对象已经消失时，仅凭名称和命名空间再次尝试，失败只记日志，不重排。带所有者引用的子对象由集群垃圾回收；这条路径没有逐个清除外部数据库中的特征数据。定位：`infra/feast-operator/internal/controller/featurestore_controller.go:97-142`、`infra/feast-operator/internal/controller/services/services.go:519-523`、`infra/feast-operator/internal/controller/services/client.go:48-57`。

## 物化 CronJob 与测试

【源码确认】`spec.cronJob` 控制何时执行，`spec.materialization` 则把在线写批量等选项写入仓库配置。省略定时任务仍会补建对象；没有计划时设为每年一次，并在相应字段未指定时补上暂停、替换并发任务及五秒启动期限。指定计划后不能套用这组默认值。定位：`infra/feast-operator/api/v1/featurestore_types.go:241-258`、`infra/feast-operator/internal/controller/services/repo_config.go:556-569`、`infra/feast-operator/internal/controller/services/util.go:198-202`、`infra/feast-operator/internal/controller/services/cronjob.go:326-353`。

【源码确认】控制器先创建任务账号、角色及绑定，再生成 CronJob。除最后一条命令外都放入初始化容器，最后一条进入主容器。任务通过 `kubectl exec` 在目标部署内执行命令，默认先 `feast apply`，再以当前 UTC 时间作增量物化截止点。任务模板的并行度、退避上限与完成后保留时间独立于控制器重排。定位：`infra/feast-operator/internal/controller/services/cronjob.go:18-46`、`infra/feast-operator/internal/controller/services/cronjob.go:111-147`、`infra/feast-operator/internal/controller/services/cronjob.go:164-204`、`infra/feast-operator/internal/controller/services/cronjob.go:259-280`、`infra/feast-operator/internal/controller/services/cronjob.go:347-353`。

【源码确认】任务 Pod 使用独立服务账号，重启策略为从不重启。角色允许读取指定部署、列出 Pod 并创建远程执行请求。容器禁止提权并丢弃全部额外能力；普通 Kubernetes 显式指定非根用户编号，OpenShift 分支则让平台分配。检查物化失败时，应区分任务容器无法启动、无法连接目标部署、目标内命令执行失败三个阶段。定位：`infra/feast-operator/internal/controller/services/cronjob.go:150-170`、`infra/feast-operator/internal/controller/services/cronjob.go:186-205`、`infra/feast-operator/internal/controller/services/cronjob.go:259-280`、`infra/feast-operator/internal/controller/services/cronjob.go:306-320`。

【待验证】扩展任务配置时应同时更新 API、模板赋值和断言。现有用例核对计划、任务参数与容器顺序；还应在多副本滚动更新时验证命令实际落点、失败重试及物化结果，不能只看主部署就绪。本文未运行集群或测试。参考：`infra/feast-operator/internal/controller/featurestore_controller_cronjob_test.go:290-366`、`infra/feast-operator/internal/controller/services/cronjob.go:186-197`。
