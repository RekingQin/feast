# Python 特征服务：从 HTTP 请求到在线特征列

[导航](../README.md)

## 设计目的与模块目录

【源码确认】应用工厂 `get_app(store, registry_ttl_sec)` 接收已有的 `FeatureStore`。`feature_server.py` 管理 HTTP 契约和进程资源，`permissions/server/` 处理身份，`feature_store.py` 选择提供者，`infra/online_stores/` 组织查询，`feature_server_utils.py` 负责返回值编码。理解这条分界很重要：路由知道用户请求了什么，却不需要知道实体键怎样落到数据库里。定位：`sdk/python/feast/feature_server.py:550-589`、`sdk/python/feast/permissions/server/rest.py:60-103`、`sdk/python/feast/feature_store.py:4235-4248`、`sdk/python/feast/infra/online_stores/online_store.py:568-590`、`sdk/python/feast/feature_server_utils.py:36-79`。

## 启动、刷新与关闭

【源码确认】`start_server` 要求 TLS 私钥与证书成对出现，合并命令行和配置里的指标开关，按认证类型初始化安全管理器和 REST 认证管理器。非 Windows 平台用 Gunicorn 管理 Uvicorn 工作进程，可设最大请求数、抖动和长连接超时；Windows 直接调用 Uvicorn。因此嵌入式调用应用工厂时还需检查宿主是否完成了这些初始化。定位：`sdk/python/feast/feature_server.py:1461-1488`、`sdk/python/feast/feature_server.py:1531-1602`。

【源码确认】FastAPI 的 `lifespan` 先尝试加载仓库中的静态资源，挂接审计与追踪，再等待存储初始化。第一次刷新在交出控制权前直接调用；注册表刷新抛错只记警告，随后刷新向量目录，非零 TTL 才安排下一轮定时器。关闭时先停止刷新，再关闭离线批写器、以不等待方式关闭物化线程池，最后释放审计和存储。`GET /health` 只检查存储对象是否存在，返回 200 或 503。定位：`sdk/python/feast/feature_server.py:403-426`、`sdk/python/feast/feature_server.py:645-672`、`sdk/python/feast/feature_server.py:687-721`、`sdk/python/feast/feature_server.py:1182-1189`。

【设计推断】定时器在本轮刷新之后重新创建，刷新耗时也计入两次开始时间的间隔。存活探针成功不能证明注册表最新，尤其不能据此判断新发布的视图已经可读。依据：`sdk/python/feast/feature_server.py:653-672`、`sdk/python/feast/feature_server.py:1182-1189`。

## 一次在线读：身份、权限与数据

【源码确认】`POST /get-online-features` 接受列式实体字典、服务名或特征引用、全名与版本开关，以及非负序列长度、偏移和排序方向。若两种选择方式同时出现，非空服务名优先。下图对应 `sdk/python/feast/feature_server.py:160-180`、`sdk/python/feast/feature_server.py:348-380`、`sdk/python/feast/feature_server.py:734-788`。

```mermaid
flowchart TD
  A[在线请求] --> B[注入请求身份]
  B --> C{指定特征服务}
  C -->|是| D[解析服务并检查服务权限]
  C -->|否| E[需要授权时检查各视图]
  D --> F{提供者支持异步读}
  E --> F
  F -->|是| G[等待异步查询]
  F -->|否| H[线程池调用同步查询]
  G --> I[线程池转换 Protobuf 响应]
  H --> I
  I --> J[返回 JSON]
```

【源码确认】有安全管理器时，依赖 `inject_user_details` 提取令牌并异步解析，缺失或一般解析失败返回 401。用户和令牌写入上下文变量；特征服务不采用查询串中的项目切换授权范围。未配置安全管理器时权限助手直接放行。定位：`sdk/python/feast/permissions/server/rest.py:60-103`、`sdk/python/feast/permissions/security_manager.py:24-54`、`sdk/python/feast/permissions/security_manager.py:226-231`、`sdk/python/feast/permissions/security_manager.py:304-320`。

【源码确认】服务请求对服务对象检查 `READ_ONLINE`；显式引用在需要授权时解析普通和按需视图，逐一检查。有效权限为空时，安全管理器还会判断整个注册表是否已启用权限；其他项目有规则或探测失败时按拒绝处理，完全未配置规则才允许已认证用户访问。定位：`sdk/python/feast/feature_server.py:352-379`、`sdk/python/feast/permissions/security_manager.py:91-111`、`sdk/python/feast/permissions/security_manager.py:136-153`、`sdk/python/feast/permissions/enforcer.py:54-75`。

【源码确认】并发策略取决于提供者声明的在线读能力。支持异步读取时路由直接等待协程，否则把同步查询放入线程池；两个分支都在工作线程里转换查询结果，再回到路由构造响应。以一次请求三条历史事件为例，序列视图会返回值列表及对应时间戳列，普通视图仍取最新值。若没有任何序列视图，不能将增加长度理解成通用历史查询。定位：`sdk/python/feast/feature_server.py:754-788`、`sdk/python/feast/feature_store.py:4309-4316`、`sdk/python/feast/infra/online_stores/online_store.py:377-397`、`sdk/python/feast/infra/online_stores/online_store.py:422-430`。

【源码确认】同步和异步入口都向提供者传入项目、注册表和查询参数。以透传提供者的普通同步读为例，在线存储按视图去重实体、生成键原型、调用 `online_read`，再利用索引回填原顺序。因此同一实体出现两次，底层可只读一次而输出仍有两行。分片聚合和序列读走单独分支，之后执行按需变换并删除多余列。定位：`sdk/python/feast/feature_store.py:4235-4248`、`sdk/python/feast/feature_store.py:4323-4336`、`sdk/python/feast/infra/passthrough_provider.py:386-425`、`sdk/python/feast/infra/online_stores/online_store.py:364-430`、`sdk/python/feast/infra/online_stores/online_store.py:551-590`。

【源码确认】结果从 `OnlineResponse.proto` 转为字典，各列携带值、状态以及可选事件时间，元数据按存在性输出；非有限浮点数转成字符串。`/search` 与旧文档检索路径共用处理函数，第二版才转交文本查询、距离和过滤条件。通用异常处理器按 `FeastError` 的状态和详情响应，其他落入该处理器的异常返回 500。定位：`sdk/python/feast/feature_server.py:785-850`、`sdk/python/feast/feature_server_utils.py:36-79`、`sdk/python/feast/feature_server.py:1322-1336`。

## 写入并发与完成语义

【源码确认】`/push` 将字典转为数据帧，按目标选择写权限，检查关联推送源的视图。启用离线批写时，双写先等待在线部分，再将离线部分入队并返回 202。批次按源名、缓存标志和写时变换标志隔离；定时线程可触发刷写，但达到行数阈值会由入队调用者直接刷写。锁内取走缓冲，锁外合并并同步写库，写库失败将原批次放回队首。定位：`sdk/python/feast/feature_server.py:948-985`、`sdk/python/feast/feature_server.py:1023-1043`、`sdk/python/feast/feature_server.py:1661-1679`、`sdk/python/feast/feature_server.py:1720-1742`、`sdk/python/feast/feature_server.py:1746-1788`。

【设计推断】批写可以减少小请求的写库次数，但触发行数阈值的请求仍可能阻塞事件循环。队列只存在于进程内，关闭时也只是尽力刷写，不能把 202 当作离线持久化凭证。依据：`sdk/python/feast/feature_server.py:1622-1640`、`sdk/python/feast/feature_server.py:1690-1705`、`sdk/python/feast/feature_server.py:1761-1788`。

【源码确认】全量和增量物化均先检查视图写权限。异步模式默认检查冲突并可返回 409，强制模式会先重置状态；提交专用线程池前标记物化中，提交后返回 202，任务失败再尝试复位。线程池默认两个工作线程。检查和状态写入是分开的注册表操作，不能据此证明跨进程互斥。定位：`sdk/python/feast/feature_server.py:429-501`、`sdk/python/feast/feature_server.py:629-643`、`sdk/python/feast/feature_server.py:1206-1264`、`sdk/python/feast/feature_server.py:1266-1320`。

【源码确认】物化时间窗口也有两套语义。全量接口默认要求起止时间成对提供，解析时补全时区，并拒绝起点不早于终点的区间；关闭事件时间后直接取纪元零点到当前时间。增量接口只解析截止时间。异步提交也要先通过这些检查，时间解析失败不能按后台任务失败处理。定位：`sdk/python/feast/feature_server.py:528-547`、`sdk/python/feast/feature_server.py:1206-1219`、`sdk/python/feast/feature_server.py:1266-1280`。

## 观测、扩展与验证

【源码确认】Prometheus 服务默认使用独立子进程监听 8000，Gunicorn 钩子启动工作进程监测并标记已退出进程。在线路由按特征数分桶，记录视图数及首个实体列长度；计时上下文在退出时记录延迟与按状态类别划分的请求数。审计计时只包围查询，不包括后面的结果转换，因此两个耗时口径不同。定位：`sdk/python/feast/metrics.py:756-773`、`sdk/python/feast/metrics.py:807-817`、`sdk/python/feast/feature_server.py:1490-1497`、`sdk/python/feast/feature_server.py:739-788`、`sdk/python/feast/metrics.py:378-408`。

【运行验证】[实验 C](../05-validation.md) 已覆盖进程内 ASGI 生命周期、健康检查和含重复键的 SQLite 在线查询。

【待验证】新增后端可覆盖普通视图批读。已有用例以异步模拟对象断言查询只等待一次；建议再对混合序列、离线刷写阻塞和刷新失败分别断言行序、尾延迟及探针行为。参考：`sdk/python/feast/infra/online_stores/online_store.py:551-590`、`sdk/python/tests/unit/test_feature_server_async.py:10-28`。
