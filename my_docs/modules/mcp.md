# MCP：独立代理与服务内挂载

[导航](../README.md)

【源码确认】两种入口的区别在于**谁定义工具、谁持有 `FeatureStore`**。独立进程手写工具，把请求转给已有 REST 服务；服务内模式从宿主 FastAPI 的 OpenAPI 生成工具，复用进程内端点。独立代理访问的是业务路由，不要求后端也启用 MCP。见 `sdk/python/feast/mcp/server.py:69-86`、`sdk/python/feast/mcp/features.py:36-47`、`sdk/python/feast/infra/mcp_servers/mcp_server.py:123-141`、`sdk/python/feast/infra/mcp_servers/mcp_server.py:296-301`。

## 目录与关键类型：从启动到工具发现

【源码确认】`mcp/` 是独立服务。`feast mcp` 延迟加载命令，与 `feast-mcp` 共用 `mcp_cli → run_server`。`Config` 中的后端 URL 按命令行、环境变量、`feast_mcp.yaml` 的顺序选取，至少配置一个。默认走 stdio；HTTP 挂 `/mcp`，SSE 挂 `/sse`，SSE 配多个 worker 会在启动时被拒绝。

定位：`sdk/python/feast/cli/mcpServer.py:57-79`、`sdk/python/feast/mcp/server.py:352-374`、`sdk/python/feast/mcp/config.py:118-133`、`sdk/python/feast/mcp/config.py:156-186`、`sdk/python/feast/mcp/server.py:120-125`、`sdk/python/feast/mcp/server.py:207-245`。

【源码确认】`create_mcp` 按 URL 挂载子服务。客户端用 `tools/list` 发现带命名空间的工具，读 `inputSchema` 后用 `tools/call` 调用。只配 Registry 时不会挂载特征工具。`registry_list_feature_views` 是查询项目元数据的工具，不负责生成新工具；它将 `project` 和筛选条件传给 `GET /api/v1/feature_views`。REST 层调用 `ListAllFeatureViews`，按 `DESCRIBE` 过滤后分页，返回 `featureViews` 和 `pagination`。

定位：`sdk/python/feast/mcp/server.py:38-56`、`sdk/python/feast/mcp/server.py:69-86`、`sdk/python/tests/unit/mcp/test_tools.py:34-74`、`sdk/python/feast/mcp/registry.py:92-126`、`sdk/python/feast/api/registry/rest/feature_views.py:309-342`、`sdk/python/feast/registry_server.py:880-895`。

【源码确认】独立工具由 `@features_mcp.tool` 或 `@registry_mcp.tool` 显式注册，函数类型提示决定参数模式，文档字符串提供工具说明。新增视图只改变元数据查询结果，无须为每个视图注册函数。见 `sdk/python/feast/mcp/features.py:15-47`、`sdk/python/feast/mcp/registry.py:25-50`、`sdk/python/tests/unit/mcp/test_tools.py:1-9`、`sdk/python/tests/unit/mcp/test_tools.py:49-63`。

【源码确认】`infra/mcp_servers/` 是宿主适配层。`feast serve` 创建 Store，经 `FeatureStore.serve → start_server → get_app` 注册路由，最后检查 `feature_server.type: mcp` 与 `mcp_enabled: true`。`McpFeatureServerConfig` 默认关闭，启用后默认 SSE，也可选 HTTP。

定位：`sdk/python/feast/cli/serve.py:150-171`、`sdk/python/feast/feature_store.py:4999-5021`、`sdk/python/feast/feature_server.py:1586-1592`、`sdk/python/feast/feature_server.py:1407-1441`、`sdk/python/feast/infra/mcp_servers/mcp_config.py:8-23`。

【源码确认】REST Registry 另看 `registry.mcp.enabled`，在自身路由注册后挂 SSE。两处都替换 OpenAPI 引用解析器：同一递归路径再次遇到 `$ref` 时移除引用，默认退化为 `object`，避免 `Value → Struct → Value` 无限展开。见 `sdk/python/feast/api/registry/rest/rest_registry_server.py:57-95`、`sdk/python/feast/infra/mcp_servers/mcp_server.py:44-96`、`sdk/python/feast/infra/mcp_servers/mcp_server.py:99-128`。

## 一次在线读取：输入、执行与输出

```mermaid
flowchart TD
    A["独立：features_get_online_features"] --> B["FeastClient"]
    B -->|HTTP POST| D["/get-online-features"]
    C["服务内：FastApiMCP 生成的工具"] -->|进程内| D
    D --> E["身份注入与 READ_ONLINE 检查"]
    E --> F["FeatureStore → Provider → OnlineStore"]
    F --> G["OnlineResponse.proto → JSON"]
```

【源码确认】独立工具要求 `features: List[str]` 和列式 `entities: Dict[str, List[Any]]`，例如 `{"features":["driver_hourly_stats:conv_rate"],"entities":{"driver_id":[1001,1002]}}`。用 `feature_service` 时仍须传 `features`，可传 `[]`；端点优先解析服务。REST 模型本身允许省略 `features`，还支持独立工具未暴露的 `sequence_length`、`sequence_offset`、`sequence_order`。见 `sdk/python/feast/mcp/features.py:18-47`、`sdk/python/tests/unit/mcp/test_tools.py:28-31`、`sdk/python/feast/feature_server.py:160-180`、`sdk/python/feast/feature_server.py:348-380`。

【源码确认】端点把 `entities` 原样传作 `entity_rows`。Provider 支持异步读时调用 `get_online_features_async`，否则在线程池调用同步方法。SDK 将项目、Registry 和参数交给 Provider。以 `PassthroughProvider` 的普通同步读为例，在线存储按视图去重实体键，调用 `online_read`，再按索引回填结果。

定位：`sdk/python/feast/feature_server.py:733-774`、`sdk/python/feast/feature_store.py:4235-4248`、`sdk/python/feast/feature_store.py:4323-4336`、`sdk/python/feast/infra/passthrough_provider.py:376-401`、`sdk/python/feast/infra/online_stores/online_store.py:551-590`。

【源码确认】端点将 `OnlineResponse.proto` 转成 JSON。按 `metadata.feature_names` 辨认结果列，每个 `results` 向量含 `values`、`statuses`，有时间戳才输出 `event_timestamps`。空值变 `null`，字节转 Base64，非有限浮点转字符串。独立工具返回解析后的 JSON，不是 SDK 对象。见 `sdk/python/feast/feature_server.py:785-788`、`sdk/python/feast/feature_server_utils.py:36-104`、`sdk/python/feast/feature_server_utils.py:189-204`、`sdk/python/feast/mcp/client.py:98-104`。

## 状态生命周期、权限与异常

【源码确认】物化工具展示了另一种返回契约：时间范围等进入 JSON，`async_mode` 和 `force` 为真时转成查询参数 `async=true`、`force=true`。同步调用成功返回 `"ok"`；异步调用转交后端的受理结果。收到 `accepted` 只代表任务被接收，不能据此判断在线数据已更新。见 `sdk/python/feast/mcp/features.py:213-270`、`sdk/python/feast/feature_server.py:700-706`。

【源码确认】独立服务为每个后端保存 `FeastClient`，构造时加载 CA；每次调用取当前令牌，进入、退出一个新的 `httpx.AsyncClient`。默认 `passthrough` 不验证身份，尝试转发原始 Bearer，也允许无令牌；Kubernetes 或 OIDC 模式安装认证提供者。HTTP 状态码 ≥400 转 `ToolError`，错误详情最多保留 500 字符，拒绝响应不会冒充特征值。

定位：`sdk/python/feast/mcp/client.py:13-29`、`sdk/python/feast/mcp/client.py:43-104`、`sdk/python/feast/mcp/config.py:74-96`、`sdk/python/feast/mcp/server.py:89-117`、`sdk/python/feast/mcp/auth.py:254-311`。

【源码确认】Feature Server 的 lifespan 初始化 Store 并立即刷新 Registry；TTL 非零才续设定时器，刷新异常记警告。退出时取消定时器，关闭批处理器、物化线程池、审计器和 Store。启用 MCP 审计后，每次调用设置关联 ID，在 `finally` 中重置，区分工具返回 `isError` 与抛异常。见 `sdk/python/feast/feature_server.py:645-672`、`sdk/python/feast/feature_server.py:687-709`、`sdk/python/feast/infra/mcp_servers/mcp_server.py:244-293`。

【源码确认】工具可见不代表有权调用。启用安全管理器时，Feature Server 按自身项目鉴权，Registry 可按查询项目鉴权。在线读检查 FeatureService 或相关视图的 `READ_ONLINE`，直接写检查 `WRITE_ONLINE`；未配置安全管理器时，`assert_permissions` 放行。见 `sdk/python/feast/permissions/server/rest.py:40-103`、`sdk/python/feast/feature_server.py:348-380`、`sdk/python/feast/feature_server.py:1055-1068`、`sdk/python/feast/permissions/security_manager.py:207-231`。

【源码确认】服务内缺少 `fastapi_mcp` 时可只启动特征服务；指定 HTTP 却缺少 `mount_http` 则抛出传输异常。不能仅凭宿主存活判断挂载成功。见 `sdk/python/feast/infra/mcp_servers/mcp_server.py:119-154`、`sdk/python/feast/feature_server.py:1443-1455`。

## 性能取舍、扩展与测试

【设计推断】需要聚合两个后端、明确限定工具集时选独立代理，代价是额外 HTTP 往返且不跨调用复用连接池。新增工具应补类型、说明和请求矩阵。服务内模式省去代理跳转，但新增 REST 路由时要复核工具清单，尤其不能把独立 Registry 工具的只读约定套在含写路由的宿主上。依据：`sdk/python/feast/mcp/client.py:65-84`、`sdk/python/feast/mcp/registry.py:1-6`、`sdk/python/feast/api/registry/rest/feature_views.py:344-352`、`sdk/python/tests/unit/mcp/test_tool_matrix.py:604-675`。

【待验证】本文仅静态阅读。现有服务内集成用例模拟挂载，真实集成用例标记跳过。部署时应分别以 SSE、HTTP 枚举实际工具名和参数，再用不同角色核对身份传播、读写拒绝及审计关联。见 `sdk/python/tests/integration/test_mcp_feature_server.py:66-105`、`sdk/python/tests/unit/audit/test_mcp_audit_handler.py:232-309`。
