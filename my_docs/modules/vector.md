# 文档检索｜以 Milvus 区分按键、相似度、文本查询

[导航](../README.md) · [普通在线读取](online.md) · [写入](push.md)

【源码确认】同一个在线库暴露两种不同的查询协议。`online_read` 输入有序实体键，必须按输入位置补缺；`retrieve_online_documents_v2` 输入查询条件、特征列及 `top_k`，先由后端选出实体，再返回时间、键和特征。不要把普通在线读的列选择规则套到文档搜索。见 `sdk/python/feast/infra/online_stores/milvus_online_store/milvus.py:645-692`、`sdk/python/feast/infra/online_stores/milvus_online_store/milvus.py:840-896`。

```mermaid
flowchart TD
  A["openai_search"] -->|aembed + 线程池| B["retrieve_online_documents_v2"]
  H["HTTP 搜索 v2"] --> B
  B --> C["解析单一视图与距离度量"]
  C --> D["PassthroughProvider"]
  D --> E{"Milvus 请求类型"}
  E -->|向量| S["search"]
  E -->|文本加向量| T["LIKE 与元数据过滤"] --> S
  E -->|仅文本| Q["query"]
  S --> R["时间、实体键、特征与距离"]
  Q --> R
  R --> F["列式 OnlineResponse"]
  K["普通实体键查询"] --> L["online_read → query → 按键还原"]
```

## 入口、列与距离

【源码确认】旧 `retrieve_online_documents` 直接拒绝字符串形式的 `query`。v2 至少需要向量、图像或文本条件之一；启用图文合并要求两种输入且权重和接近 1。图像分支构造提取器，按指定策略合并；未开启合并时图像向量优先。解析 `view:feature` 后若涉及多个视图即拒绝。HTTP 对 v2 传 `query_string`、过滤器和版本选项。定位：`sdk/python/feast/feature_store.py:4385-4404`、`sdk/python/feast/feature_store.py:4555-4661`、`sdk/python/feast/feature_server.py:790-820`。

【源码确认】`openai_search` 默认选非向量索引字段，将多个字符串以空格连接，调用 `embedding_provider.aembed`，取首个向量，字典过滤器转为类型化对象，再在线程池调用 v2。这里不是简单将原始文本放进 `query_string`。`_retrieve_from_online_store_v2` 先以字段元数据中的 `vector_search_metric` 覆盖传入度量，随后 `PassthroughProvider.retrieve_online_documents_v2` 下发；没有在线库时该 Provider 返回空列表。见 `sdk/python/feast/feature_store.py:4731-4776`、`sdk/python/feast/feature_store.py:4888-4917`、`sdk/python/feast/infra/passthrough_provider.py:465-490`。

## Milvus 的物理契约

【源码确认】`_connect` 复用客户端，`local + path + 无 uri` 用文件，否则取 URI 或 host/port。`_get_or_create_collection` 按项目、表和版本策略派生名字，以 VARCHAR 复合键为主键，另有两个 INT64 时间。缺集合时用 schema 和索引参数创建，已有集合先确认加载、检查 schema，再缓存描述。`plan` 返回空列表，不表示 `update/teardown` 不管理资源。清理还会遍历并删除匹配的数字版本后缀集合和本地缓存项。见 `sdk/python/feast/infra/online_stores/milvus_online_store/milvus.py:345-404`、`sdk/python/feast/infra/online_stores/milvus_online_store/milvus.py:509-541`、`sdk/python/feast/infra/online_stores/milvus_online_store/milvus.py:817-838`、`sdk/python/feast/infra/online_stores/milvus_online_store/milvus.py:1090-1108`。

【源码确认】写入前，SDK 对声明索引的向量列检查长度，跳过空值，未声明长度时用首个可用行推断；这不检查向量是否来自同一模型。Milvus 批写把序列化键转 hex，时间转微秒，排除由 Milvus 函数生成的字段，补占位或默认值。批内每键按 `(event_ts, created_ts)` 选最大，完全相等保留最后一行，再调用 `client.upsert`。这里的字典仅覆盖当前批。见 `sdk/python/feast/feature_store.py:3828-3891`、`sdk/python/feast/infra/online_stores/milvus_online_store/milvus.py:557-643`。

【源码确认】当前提交的普通读在 `requested_features is None` 时展开 `table.features`；显式 `[]` 不展开。组合键用 `in` 查询，每键处理首个 hit，再按原键列表还原，缺失或没有特征返回 `(None, None)`。定位：`sdk/python/feast/infra/online_stores/milvus_online_store/milvus.py:661-741`。

【运行验证】在本机 Milvus Lite 运行 `sdk/python/tests/unit/infra/online_store/test_milvus_online_store.py:1915-1956` 的参数化测试，3 个用例通过。实体 1 分别得到两列、仅 `city`、无值；实体 2 均缺失。只验证了按键读，**不是 ANN 召回验证**。

## 搜索与响应的特殊情况

【源码确认】Milvus v2 在分支前检查 `vector_enabled`。向量搜索找请求中的向量字段，只有一个向量字段时即使没投影也可指定它。混合路径用**参与输出的字符串列**构造 `LIKE` 的 OR 条件，与元数据过滤器合并后 `client.search`；只有文本时调用 `client.query`，未请求文本列报错，距离填 `-1.0`。纯向量走不带文本谓词的 `search`。这是过滤加排序，不能把它描述成 BM25 与稠密向量的双路融合。见 `sdk/python/feast/infra/online_stores/milvus_online_store/milvus.py:874-944`、`sdk/python/feast/infra/online_stores/milvus_online_store/milvus.py:945-1047`。

【源码确认】命中项解码实体键，距离转 `ValueProto`；若输出列恰为搜索向量字段且传了向量，该分支序列化的是传入的 `embedding`。SDK 组装结果时追加 `distance`，文本查询还请求 `text_rank`；空命中也生成空列。非空结果按实体合并，用每组首个位置回填。见 `sdk/python/feast/infra/online_stores/milvus_online_store/milvus.py:1049-1088`、`sdk/python/feast/feature_store.py:4919-4975`。

【设计推断】若前端改变返回列，混合过滤条件也可能变化；若文档切块共享同一实体键，可能失去块级差异。建议把块标识纳入键，固定检索列集合，分别记录嵌入、首次加载、过滤、ANN、序列化耗时。新增后端需测试空命中、重复键、非原生数值类型、方向不同的距离以及不支持过滤时的行为。

【待验证】远端集合的一致性、跨批乱序覆盖、查询向量与库内向量不同的回显、无文本投影时混合检索及召回率，需独立部署和带真值的语料。当前没有把客户端缓存清除等同于底层连接已关闭。
