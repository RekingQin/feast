# Push 与流式聚合｜一次事件会写几份数据？

[导航](../README.md) · [物化](materialize.md) · [存储契约](storage.md) · [按需转换](transform.md)

【源码确认】`PushSource` 为外部生产者提供命名入口。可选 `batch_source` 为历史查询和物化提供数据；`upstream_feature_view_names` 接受对象或字符串，规范化为名字，空名称报错。这些名字记录外部血缘，并不触发 Feast 执行上游图。`PushMode` 分在线、离线和双写。见 `sdk/python/feast/data_source.py:871-937`。

## 从名字到实际写入

【源码确认】`FeatureStore.push` 输入是源名、DataFrame 和模式，默认只写在线，正常路径没有逐行回执。`_fvs_for_push_source_or_raise` 枚举普通与流式视图的 `stream_source`、标签视图的 `source`，按类型和名字筛选进 **set**，没有消费者抛 `PushSourceNotFoundException`。直接 `write_to_online_store` 接受视图名，不做这次扇出。见 `sdk/python/feast/feature_store.py:3284-3315`、`sdk/python/feast/feature_store.py:3564-3600`。

```mermaid
sequenceDiagram
    participant P as 外部生产者
    participant F as FeatureStore
    participant R as Registry
    participant O as OnlineStore
    participant D as 批源
    P->>F: push(source, df, ONLINE_AND_OFFLINE)
    F->>R: 列出视图并筛选消费者
    loop 每个匹配视图，同步路径
        F->>O: 普通批写、追加或写聚合分片
        F->>R: get_any_feature_view
        F->>D: 检查原始列，写 Arrow 表
    end
    F->>F: 用首个在线视图名触发预计算检查
    F-->>P: 正常返回或传播异常
```

【源码确认】同步路径逐个视图先在线、后离线。只有循环完成、在线列表非空，才把 `pushed_fv_names[0]` 交给 `_precompute_for_push`。它筛选引用该视图且开启预计算的服务，抽取实体键后重算；列举服务失败直接返回，单服务重算失败记 warning。`push_async` 则先 `asyncio.gather` 各视图在线写，再在线程池内循环离线写，这个函数末尾没有上述预计算调用。两者不能只按阻塞与否来区分。见 `sdk/python/feast/feature_store.py:3530-3630`。

【设计推断】多视图共享一个源时，不要依赖集合枚举顺序；只依赖非首视图的预计算服务可能保持旧值。双写不具备共同提交点，列校验失败也可能发生在在线写成功之后。重试前分开核对源表和各视图的键、时间、值；聚合、追加和覆盖三类写入不能共用“整批直接重放”的策略。

## 两种数据布局

【源码确认】在线查找先用 `list_all_feature_views` 重建名字索引。`df` 与 `inputs` 互斥，字典/列表尝试转 DataFrame；验证向量维度后才可能执行写时 ODFV。普通路径遇空表或已找到的特征列全部为空会警告并提前返回，不代表发生物理更新。查找字典捕获的是 `FeatureViewNotFoundException`，不能据此保证不存在的键被包装。见 `sdk/python/feast/feature_store.py:3632-3672`、`sdk/python/feast/feature_store.py:3893-3986`。

【源码确认】`PassthroughProvider.ingest_df → _prep_rows_to_write_for_ingestion → _convert_arrow_to_proto`。先选字段映射；字典和 UUID 需要时复制输入，字典放空占位、UUID 转字符串。Arrow 重命名后按 `entity_columns` 构建键类型，转换为实体键、特征值字典、事件时间、创建时间的批，再填回字典值。写模式决定调用 `online_append` 或 `online_write_batch`。异步版准备行仍同步执行。见 `sdk/python/feast/infra/passthrough_provider.py:493-598`、`sdk/python/feast/infra/online_stores/sqlite.py:362-378`。

【源码确认】离线走 `write_to_offline_store → get_any_feature_view → ingest_df_to_offline_store → offline_write_batch`。缺批源报错；按源列名做集合比较，报告缺失与多余列，默认按源顺序重排，不带 pandas 索引。字段映射留到读时。Dask 拒绝 Delta 写；对 Parquet 再校验顺序，读旧表、必要时 cast 新表、按 `[新, 旧]` 拼接，创建同路径 `ParquetWriter`，成功写完后关闭。见 `sdk/python/feast/feature_store.py:4117-4172`、`sdk/python/feast/infra/passthrough_provider.py:600-603`、`sdk/python/feast/infra/offline_stores/dask.py:677-722`。

【设计推断】Dask 的这一实现不是 append-only 日志。每批都读旧文件并重写，固定大小小批多次提交的累计字节量可能随批次数平方增长。跨进程同时读改写同一路径还应检查丢更新。针对高频事件应实测批大小与延迟，或换具备明确并发写语义的批源。

## 特例：把窗口聚合拆成固定步长的 tile

【源码确认】同步 `write_to_online_store` 对启用 tiling 的非空流视图，在普通特征检查前把原始事件交给 `produce_tiles_for_feature_view` 并返回。按 `time_window` 分组，取视图步长或默认值，调用 `write_online_tiles → build_online_tiles → combine_and_write_tiles`。对应异步写函数没有此显式分支。见 `sdk/python/feast/feature_store.py:3953-3967`、`sdk/python/feast/feature_store.py:3988-4029`、`sdk/python/feast/aggregation/tiling/producer.py:38-74`、`sdk/python/feast/aggregation/tiling/tile_store.py:448-474`。

【源码确认】`FeastOnlineTileStore` 把实体键加上 hop 结束毫秒形成新的 `EntityKeyProto`。中间量按浮点特征写入，事件时间是 hop 终点。合并时按本批键读取已有中间列，同一进程按 `(project, view)` 共享写锁保护读改写。请求读按窗口枚举 `start < hop_end ≤ as_of`，逐窗口合并，再按输入键顺序返回 `(as_of, values)` 或 `(None, None)`。见 `sdk/python/feast/aggregation/tiling/tile_store.py:230-287`、`sdk/python/feast/aggregation/tiling/tile_store.py:317-387`、`sdk/python/feast/aggregation/tiling/tile_store.py:493-500`、`sdk/python/feast/aggregation/tiling/serving.py:148-209`、`sdk/python/feast/infra/online_stores/online_store.py:499-532`。

【设计推断】一小时窗口、五分钟步长、100 个实体，单窗口约 1200 个逻辑点查键，不是 1200 次网络往返。更短步长改善时间粒度，却增加读放大。锁粒度会让同视图不相关实体在本进程串行，且挡不住别的进程。应按实体划分写入所有权或实现原子合并。

【待验证】同一 hop 的多次合并使用相同事件时间，Redis 普通路径会跳过已见非零等时写（`sdk/python/feast/infra/online_stores/redis.py:741-760`）；应在真实 Redis 上做同 hop 两批累加、跨进程竞争以及同步/异步对照。扩展时优先保留 `OnlineTileStore` 的合并契约。现有 Push 场景从 `sdk/python/tests/integration/online_store/test_push_features_to_online_store.py:39-63`、`sdk/python/tests/integration/offline_store/test_push_features_to_offline_store.py:15-32` 进入。
