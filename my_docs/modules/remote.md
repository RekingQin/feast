# 两条远程链路：Registry gRPC 与离线 Arrow Flight

[导航](../README.md) · [Registry 持久化](registry.md)

目录：[目标和边界](#目标和边界) · [定义读写](#定义读写) · [离线检索](#离线检索) · [持久化和回收](#持久化和回收) · [故障与超时](#故障与超时) · [扩展与验证](#扩展与验证)

## 目标和边界

【源码确认】项目配置中有两个独立的 `remote`。注册表选 `RemoteRegistry`，由 `FeatureStore` 传入认证配置；离线存储选 `RemoteOfflineStore`，由它构造 Flight 客户端。前者的实体接口传定义和控制参数，后者的历史检索传查询参数、实体表并返回特征表。只配置远程注册表不会自动把离线计算移到服务端。`sdk/python/feast/feature_store.py:467-488`、`sdk/python/feast/repo_config.py:99-112`、`sdk/python/feast/infra/registry/remote.py:167-196`、`sdk/python/feast/infra/offline_stores/remote.py:217-272`

```mermaid
flowchart LR
    A[Python SDK] --> B[RemoteRegistry]
    B -->|一元 RPC：定义 proto| C[RegistryServer]
    C --> D[服务端 BaseRegistry]
    D --> E[本地快照或 SQL 行]
    A --> F[RemoteRetrievalJob]
    F -->|do_exchange：命令和实体表| G[OfflineServer]
    G -->|按名称查定义| H[离线服务所配 Registry]
    G --> I[服务端 OfflineStore]
    I --> J[例如 Parquet]
    G -->|同一流返回 Arrow 批次| F
```

【设计推断】应分别确认两个服务连接的项目、注册表和离线源。客户端能描述一个视图，只证明元数据接口可访问；离线服务仍要在自己的 Registry 解析定义并判断读取权限。`sdk/python/feast/registry_server.py:405-413`、`sdk/python/feast/offline_server.py:301-326`、`sdk/python/feast/offline_server.py:448-488`

## 定义读写

【源码确认】`RemoteRegistry` 建立通道，装上 `GrpcClientAuthHeaderInterceptor`，再创建 `RegistryServerStub`。设置 `cert` 或 `is_tls` 才进 TLS 分支，根证书依次取 `cert`、`SSL_CERT_FILE`、`REQUESTS_CA_BUNDLE`，都没有会报错；客户端证书和私钥须成对提供。普通分支是明文通道。服务端启动函数只有同时拿到证书和私钥才开放安全端口；此处并未要求校验客户端证书，不能由客户端支持 mTLS 推断服务端强制双向认证。`sdk/python/feast/infra/registry/remote.py:97-161`、`sdk/python/feast/registry_server.py:2587-2602`

【源码确认】服务端用十个工作线程，把 `store.registry` 注入 `RegistryServer`。启用认证时，客户端附加 Bearer 元数据，服务端拦截器提取令牌、解析用户；一元请求执行前设置当前项目，`finally` 恢复。未启用认证时仍安装错误拦截器。`sdk/python/feast/registry_server.py:2560-2574`、`sdk/python/feast/registry_server.py:2634-2637`、`sdk/python/feast/permissions/client/grpc_client_auth_interceptor.py:45-54`、`sdk/python/feast/permissions/client/grpc_client_auth_interceptor.py:81-89`、`sdk/python/feast/permissions/server/grpc.py:30-65`

【源码确认】以实体 `driver` 为例，数据从 SDK 到磁盘再返回的过程如下。

1. `ApplyEntity` 发送实体 proto、项目和 `commit`，返回 `Empty`。启用授权时，服务端先按名称找旧对象；不存在则检查 `CREATE`，已存在则对旧对象和提交对象检查 `DESCRIBE`、`UPDATE`。`sdk/python/feast/infra/registry/remote.py:167-171`、`sdk/python/feast/registry_server.py:387-403`、`sdk/python/feast/permissions/security_manager.py:183-204`
2. 服务端 `_resolve_commit` 遇到文件或对象存储型 `Registry` 强制取真，避免其他 RPC 的非缓存读覆盖暂存修改。本地实现按项目和名称替换实体，将整个快照写入并 fsync。其他后端收到原标志；SQL 实体写直接进入数据库事务，最终 `commit()` 为空。因此远程 `commit=False` 不能当作批量原子提交。`sdk/python/feast/registry_server.py:192-199`、`sdk/python/feast/infra/registry/registry.py:393-414`、`sdk/python/feast/infra/registry/file.py:41-49`、`sdk/python/feast/infra/registry/sql.py:1073-1080`、`sdk/python/feast/infra/registry/sql.py:2426-2444`、`sdk/python/feast/infra/registry/sql.py:2393-2395`
3. `GetEntity` 仍发 RPC，`allow_cache` 传给服务端后端。服务端检查 `DESCRIBE` 后返回 proto，客户端再构造实体；列表先过滤可见对象再排序分页。`Proto()` 也按项目和对象类别过滤重建，仅从源快照复制更新时间和版本标识，不能当作逐字节备份。`sdk/python/feast/infra/registry/remote.py:179-196`、`sdk/python/feast/registry_server.py:405-435`、`sdk/python/feast/registry_server.py:277-314`、`sdk/python/feast/registry_server.py:370-385`

【源码确认】显式 `Commit` 与 `Refresh` 也是 RPC。启用授权且项目非空时，提交要求对至少一个项目有创建或更新权限；刷新对指定项目走创建或更新检查。另一个接口差异是 `apply_feature_view` 虽接收 `no_promote`，请求消息没有这个字段，服务端调用后端也没有传它。`sdk/python/feast/infra/registry/remote.py:744-752`、`sdk/python/feast/registry_server.py:2348-2381`、`sdk/python/feast/infra/registry/remote.py:273-308`、`protos/feast/registry/RegistryServer.proto:253-262`、`sdk/python/feast/registry_server.py:713-720`

【源码确认】传输视图时，普通、流式、按需和标签视图共用一条 RPC，以 `oneof` 区分类别。服务端对前三类先用 `skip_udf=True` 还原元数据，完成创建或更新权限检查后，才重新解析完整对象交给注册表。排查失败时要区分元数据解析、授权和完整对象还原这三个阶段。`sdk/python/feast/infra/registry/remote.py:280-308`、`sdk/python/feast/registry_server.py:661-717`

## 离线检索

【源码确认】离线配置的 `http/https` 分别映射到 `grpc+tcp/grpc+tls`，不是 REST。启用认证后，Flight 中间件发送 Bearer 头，服务端把用户和请求令牌放入安全管理器。`OfflineServer` 从自己的配置获得真实离线实现。`sdk/python/feast/infra/offline_stores/remote.py:85-137`、`sdk/python/feast/permissions/client/arrow_flight_auth_interceptor.py:18-29`、`sdk/python/feast/permissions/server/arrow.py:64-90`、`sdk/python/feast/offline_server.py:154-188`

【源码确认】`get_historical_features` 先返回惰性 `RemoteRetrievalJob`，持有客户端、实体输入、特征引用、视图名、投影别名及连接键映射。日期转为 ISO 字符串，SQL 字符串另存 `entity_df_sql`。到 `to_arrow()` 才发起读取；转 DataFrame 也先取 Arrow。`sdk/python/feast/infra/offline_stores/remote.py:140-172`、`sdk/python/feast/infra/offline_stores/remote.py:229-272`、`sdk/python/feast/infra/offline_stores/offline_store.py:173-195`

【源码确认】当前读取用一次 `do_exchange`：描述符含 UUID、API 名和 JSON 参数，上传 pandas 转成的 Arrow 表或占位表；`done_writing()` 表示上传结束，客户端继续读响应。服务端读完整表，将仅有 `key` 列的表当作占位，必要时恢复 SQL。请求和结果在同一流上，不依赖后续请求命中同一副本。`sdk/python/feast/infra/offline_stores/remote.py:541-583`、`sdk/python/feast/infra/offline_stores/remote.py:654-664`、`sdk/python/feast/offline_server.py:380-428`

【源码确认】服务端按名称找视图、恢复投影和键映射，逐视图检查 `READ_OFFLINE`。SQL 实体输入默认关闭，开启后还检查项目 `UPDATE`；通过授权也要看后端是否支持。以 `file` 映射的 Dask 为例，非空输入要求 pandas 或 Dask 表，字符串会报错。执行检索时按服务端仓库路径解析文件源，普通 Parquet 分支调用 `dd.read_parquet`。`sdk/python/feast/offline_server.py:301-345`、`sdk/python/feast/offline_server.py:113-132`、`sdk/python/feast/repo_config.py:506-515`、`sdk/python/feast/infra/offline_stores/dask.py:194-225`、`sdk/python/feast/infra/offline_stores/dask.py:319-338`、`sdk/python/feast/infra/offline_stores/dask.py:1195-1202`、`sdk/python/feast/infra/offline_stores/dask.py:1233-1254`

【设计推断】双向流解决的是副本间共享状态问题，不保证恒定内存。服务端先 `read_all()`、执行 `to_arrow()`，再递归切分大于 15 亿字节且超过一行的批次；客户端也 `read_all()`。大实体表和大结果都应计入容量预算，单行超大值还不能靠按行二分解决。`sdk/python/feast/offline_server.py:89-110`、`sdk/python/feast/offline_server.py:402-428`、`sdk/python/feast/infra/offline_stores/remote.py:579-583`、`sdk/python/feast/infra/offline_stores/remote.py:649-651`

## 持久化和回收

【源码确认】批量写入和保存查询结果虽然同走 `do_put`，授权对象并不相同。`offline_write_batch` 上传的是待写入的特征表，命令中带视图名称和别名，没有项目字段；服务端取自身配置的项目，解析单个视图并检查该视图的 `WRITE_OFFLINE` 权限，随后把表传给真实离线存储。`sdk/python/feast/infra/offline_stores/remote.py:389-422`、`sdk/python/feast/offline_server.py:490-529`

【源码确认】`persist` 不是把客户端结果回传。它用 `do_put` 发送原查询、目标源名称、覆盖选项及输入表，写完关闭 writer。服务端重建检索任务，对目标源检查 `WRITE_OFFLINE` 后调用后端 `persist`。Dask 默认拒绝覆盖已有位置，按路径写 Parquet 文件或目录。`sdk/python/feast/infra/offline_stores/remote.py:186-214`、`sdk/python/feast/infra/offline_stores/remote.py:623-646`、`sdk/python/feast/offline_server.py:710-732`、`sdk/python/feast/infra/offline_stores/dask.py:151-180`

【源码确认】`do_put` 把上传数据挂到进程内 `flights` 字典。已处理的写操作及分派异常在 `finally` 删除对应项；兼容的旧 `do_get` 路径在成功执行后才删除，查询抛错会提前退出。当前 `do_exchange` 读取不经过该字典。`sdk/python/feast/offline_server.py:235-278`、`sdk/python/feast/offline_server.py:354-394`

【源码确认】`RemoteRegistry.close()` 关闭通道，另有弱引用终结器兜底；`teardown()` 为空。`FeatureStore.close()` 仅委派 Provider，`PassthroughProvider` 只关闭在线存储。Flight 任务保留客户端引用，所示读取路径没有显式关闭客户端；结束写入不等于销毁连接。服务端方面，阻塞启动的 Registry 在主线程收到 SIGTERM 后给出 10 秒宽限，离线服务在 `finally` 调用 `shutdown()`。`sdk/python/feast/infra/registry/remote.py:110-115`、`sdk/python/feast/infra/registry/remote.py:163-165`、`sdk/python/feast/infra/registry/remote.py:846-847`、`sdk/python/feast/feature_store.py:5357-5359`、`sdk/python/feast/infra/passthrough_provider.py:767-768`、`sdk/python/feast/infra/offline_stores/remote.py:150-172`、`sdk/python/feast/registry_server.py:50-52`、`sdk/python/feast/registry_server.py:2602-2619`、`sdk/python/feast/offline_server.py:840-860`

## 故障与超时

【源码确认】gRPC 错误拦截器保留 `RpcError` 的状态和详情，或把 `FeastError` 编成状态及结构化详情。客户端尝试还原领域异常；遇 `UNAUTHENTICATED` 会尝试使缓存令牌失效，不重放本次调用。实体桩调用没有显式传入超时。`sdk/python/feast/grpc_error_interceptor.py:6-29`、`sdk/python/feast/permissions/client/grpc_client_auth_interceptor.py:45-79`、`sdk/python/feast/infra/registry/remote.py:167-184`

【源码确认】Flight 服务端将领域错误包装为 `FlightError`；客户端仅对携带重试配置的方法遇到的 `FlightUnavailableError` 指数退避，默认额外三次，间隔 0.5、1、2 秒。独立流读写助手不重试。远程读取虽然接受 `timeout`，但未传给 `do_exchange`；持久化把它传给后端任务，并非网络截止时间。`sdk/python/feast/arrow_error_handler.py:12-67`、`sdk/python/feast/infra/offline_stores/remote.py:136-171`、`sdk/python/feast/infra/offline_stores/remote.py:196-214`、`sdk/python/feast/infra/offline_stores/remote.py:579-583`、`sdk/python/feast/offline_server.py:726-732`

## 扩展与验证

【设计推断】新增控制字段要同时校验消息、客户端组包与服务端转发；新增读取接口要覆盖服务端分派与权限。可沿用模拟测试，分别断言提交标志、单次交换与退避次数。`sdk/python/tests/unit/test_registry_server_commit_refresh.py:428-460`、`sdk/python/tests/unit/test_offline_server.py:494-530`、`sdk/python/tests/unit/test_arrow_error_decorator.py:45-75`

【待验证】长驻进程反复建立和丢弃检索任务时，底层 Flight 通道何时实际释放、取消读取后服务端查询是否继续，需结合具体 PyArrow 版本与后端测量。本文未启动服务。`sdk/python/feast/infra/offline_stores/remote.py:140-172`、`sdk/python/feast/offline_server.py:402-428`
