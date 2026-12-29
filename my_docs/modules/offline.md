# 离线检索｜一行训练样本能看到哪个版本？

[导航](../README.md) · [按需转换](transform.md)

【源码确认】历史检索回答的是“给定实体键和样本时间，当时能匹配哪行特征”。入口返回 `RetrievalJob`，不是训练表。Python 配置未指定离线类型时默认 `dask`，`file` 也指向 `DaskOfflineStore`。本文对照它和 BigQuery，不把某个后端的细节当作接口保证。`sdk/python/feast/feature_store.py:2069-2115`、`sdk/python/feast/repo_config.py:98-103`、`sdk/python/feast/repo_config.py:818-838`

目录：[三种时间](#三种时间) · [入口与作业](#入口与作业) · [Dask 的实际连接](#dask-的实际连接) · [BigQuery 生成的 SQL](#bigquery-生成的-sql) · [边界与成本](#边界与成本) · [扩展和测试](#扩展和测试)

## 三种时间

【源码确认】样本表的 `event_timestamp` 记为 **T**，是每行的查询时刻；批源 `timestamp_field` 指向事实发生时刻 **E**；可选的 `created_timestamp_column` 指向该版本的创建时刻 **C**。默认用 E 控制可见范围，同一 E 再比较 C。**配置了 C 并不等于排除事后回填**：还要显式传 `filter_by_created_timestamp=True`，没有创建列则无从过滤。`sdk/python/feast/feature_store.py:2071-2077`、`sdk/python/feast/infra/offline_stores/dask.py:310-315`、`sdk/python/feast/infra/offline_stores/dask.py:402-438`、`sdk/python/feast/infra/offline_stores/dask.py:1598-1625`

【源码确认】以仓库测试为例：司机 1 在 1 月 1 日 10:00 的转化率，12:00 写入 0.4，1 月 3 日 00:00 更正为 0.6；样本取 1 月 2 日零点，均为 UTC，TTL 七天。默认选 0.6，开启截止条件才选 0.4。下例用已注册同名视图的 `store` 复述测试，`pd` 为 pandas。`sdk/python/tests/unit/infra/offline_stores/test_filter_by_created_timestamp.py:124-169`、`sdk/python/tests/unit/infra/offline_stores/test_filter_by_created_timestamp.py:177-205`

```python
samples = pd.DataFrame({
    "driver_id": [1],
    "event_timestamp": pd.to_datetime(["2025-01-02T00:00:00Z"]),
})
job = store.get_historical_features(
    entity_df=samples, features=["driver_stats:conv_rate"],
    filter_by_created_timestamp=True,
)
training = job.to_df()
```

【设计推断】只有当 C 代表“这版数据真正可用的时间”，这个开关才近似还原当时所知。若回填时沿用原记录的创建时间，查询无法从这两个字段推断真实上线时刻。判定依据仅是时间比较。`sdk/python/feast/infra/offline_stores/dask.py:1544-1559`

## 入口与作业

【源码确认】从目录分工看，`feature_store.py` 组织请求，`utils.py` 校验引用，`infra/passthrough_provider.py` 转发，`infra/offline_stores/` 下的后端决定怎样连接。图中虚线表示保存到作业、取值时才调用的逻辑。`sdk/python/feast/feature_store.py:2146-2182`、`sdk/python/feast/feature_store.py:2228-2253`、`sdk/python/feast/infra/passthrough_provider.py:643-667`

```mermaid
flowchart TD
  A["FeatureStore.get_historical_features"] --> B["解析引用、补齐依赖、检查请求列"]
  B --> C["PassthroughProvider → OfflineStore"]
  C --> D["DaskRetrievalJob"]
  C --> Q["BigQueryRetrievalJob"]
  D -.-> E["求值闭包 → compute → Arrow"]
  Q -.-> F["上传样本 → 渲染并执行 SQL → Arrow"]
  E --> G["RetrievalJob.to_arrow：转换、裁列、验证"]
  F --> G
  G --> H["to_df：转 pandas、重置索引"]
```

【源码确认】`entity_df` 与日期参数互斥。入口解析引用列表或 FeatureService，把按需视图（ODFV）深拷贝后关闭预计算读取，补进依赖特征，并标记最终可移除的列。pandas 输入会检查请求字段；同名特征冲突抛 `FeatureNameCollisionError`，可用 `full_feature_names=True` 区分不同视图。开启创建时间截止时，Provider 先检查支持能力；默认不支持的后端抛 `NotImplementedError`。`sdk/python/feast/feature_store.py:2146-2253`、`sdk/python/feast/utils.py:737-770`、`sdk/python/feast/infra/passthrough_provider.py:654-665`、`sdk/python/feast/infra/offline_stores/offline_store.py:490-498`

【源码确认】公共 `to_df()` 走 `to_arrow()`，不是直接调 `_to_df_internal()`。后端先交出 Arrow 表，再顺序执行 ODFV、追加所需列、移除隐式输入，最后可选验证；验证失败抛 `ValidationFailed`。Dask 的 `_to_arrow_internal()` 每次调用闭包并 `compute()` 成 pandas，再转 Arrow；它接收 `timeout` 但未传给 `compute()`。`sdk/python/feast/infra/offline_stores/offline_store.py:109-128`、`sdk/python/feast/infra/offline_stores/offline_store.py:188-196`、`sdk/python/feast/infra/offline_stores/offline_store.py:233-285`、`sdk/python/feast/infra/offline_stores/dask.py:118-127`

## Dask 的实际连接

【源码确认】建作业时就检查 `FileSource`、确定样本时间列、计算最小和最大时间，写入 `RetrievalMetadata`。无 `event_timestamp` 时只接受唯一的日期时间列。入口虽允许 Dask DataFrame 通过初检，后续范围函数却只接受 pandas；SQL 字符串更早被拒绝。`sdk/python/feast/infra/offline_stores/dask.py:205-258`、`sdk/python/feast/infra/offline_stores/dask.py:449-463`、`sdk/python/feast/infra/offline_stores/dask.py:1139-1157`

【源码确认】`evaluate_historical_retrieval` 先复制样本表，把无时区的样本时间按 UTC 解释，再转为 UTC 并排序。这一步在视图循环外。之后逐个视图更新左表，每轮都经历以下步骤。`sdk/python/feast/infra/offline_stores/dask.py:260-310`

1. 沿 `entity_columns` 和投影的 `join_key_map` 收集键；读 Parquet，或按 Delta 快照读取分片。映射字段、投影特征，并为与左表冲突的源时间列另取临时名。`sdk/python/feast/infra/offline_stores/dask.py:310-375`、`sdk/python/feast/infra/offline_stores/dask.py:1195-1254`、`sdk/python/feast/infra/offline_stores/dask.py:1281-1349`
2. `_merge` 是按键 `dd.merge(how="left")`，无键则双方添加常量 `__tmp` 做交叉连接。这里没有使用 `merge_asof`；先展开候选，再规范源时间。`sdk/python/feast/infra/offline_stores/dask.py:1368-1451`
3. `_filter_ttl` 要求 E ≤ T；非零 TTL 再要求 E ≥ T − TTL，两个端点都包含。实体模式保留左连接未匹配的空时间行；若有候选却全过期或都在未来，按本轮键和 T 找回缺失请求，把新增列置空，保留已有样本列。`sdk/python/feast/infra/offline_stores/dask.py:402-418`、`sdk/python/feast/infra/offline_stores/dask.py:1464-1534`
4. 开启截止且有 C 时，对 E 非空而 C ≤ T 不成立的候选把源列置空，不直接删行。随后按 E、可选 C 一起升序排，空值在前；以**已累积的所有连接键和 T** 去重，保留最后一行。移除不需要的时间列，删除中间变量，循环结束后返回持久化的 Dask 结果。`sdk/python/feast/infra/offline_stores/dask.py:420-447`、`sdk/python/feast/infra/offline_stores/dask.py:1537-1560`、`sdk/python/feast/infra/offline_stores/dask.py:1585-1645`

【源码确认】这里的 `persist()` 表示保留计算结果，和用户调用 `DaskRetrievalJob.persist(storage)` 保存数据集是两件事。后者检查目标是否存在，通过 `to_arrow()` 取得处理后的结果，再按目标后缀写单个 Parquet 文件或分目录数据集。默认拒绝覆盖，声明 Delta 格式也会被拒绝。文件在作业对象释放后仍是独立的持久数据。`sdk/python/feast/infra/offline_stores/dask.py:129-180`、`sdk/python/feast/infra/offline_stores/dask.py:444-451`

## BigQuery 生成的 SQL

【源码确认】建作业时已获取实体结构和时间范围。`get_feature_view_query_context` 反转字段映射、把 TTL 转为整数秒、算出扫描边界；`build_point_in_time_query` 用 Jinja 渲染。模板先创建 `entity_dataframe`，按每个键的字符串长度、键值及 T 拼接视图专属 ID，再对键、T、ID 分组。源子查询先按全局最大时间、可选的最早时间减 TTL 和分区列裁剪。`sdk/python/feast/infra/offline_stores/bigquery.py:356-379`、`sdk/python/feast/infra/offline_stores/offline_utils.py:129-198`、`sdk/python/feast/infra/offline_stores/offline_utils.py:202-243`、`sdk/python/feast/infra/offline_stores/bigquery.py:1735-1765`、`sdk/python/feast/infra/offline_stores/bigquery.py:1784-1813`

【源码确认】按上述司机示例代入模板，以下是 `__base` 的连接片段，整理了空白，非实跑日志。关闭开关时不生成创建时间条件；TTL 为零则不生成逐行下界。`sdk/python/feast/infra/offline_stores/bigquery.py:1815-1836`

```sql
FROM driver_stats__subquery AS subquery
INNER JOIN driver_stats__entity_dataframe AS entity_dataframe
ON TRUE
  AND subquery.event_timestamp <= entity_dataframe.entity_timestamp
  AND subquery.event_timestamp >= Timestamp_sub(entity_dataframe.entity_timestamp, interval 604800 second)
  AND subquery.created_timestamp <= entity_dataframe.entity_timestamp
  AND subquery.driver_id = entity_dataframe.driver_id
```

【源码确认】有 C 时，`__dedup` 按 ID、E 取 `MAX(created_timestamp)` 并回连。`__latest` 用 `ROW_NUMBER() OVER (PARTITION BY driver_stats__entity_row_unique_id ORDER BY event_timestamp DESC, created_timestamp DESC)` 取第 1 行。每个视图的 `__cleaned` 再左连到**原样本表**，无候选的样本仍在。`sdk/python/feast/infra/offline_stores/bigquery.py:1844-1904`

【源码确认】`to_sql()` 也会进入查询上下文：上传 pandas 或由 SQL 建实体表，设置约 30 分钟过期时间；生成器在 `yield` 后的 `finally` 删除该表。返回的 SQL 因此可能引用已删表。取 Arrow 时则在退出上下文前提交、等待并下载结果。上传和校验位于 `try` 之前，不能把删除保证扩大到所有异常。`sdk/python/feast/infra/offline_stores/bigquery.py:381-424`、`sdk/python/feast/infra/offline_stores/bigquery.py:1316-1319`、`sdk/python/feast/infra/offline_stores/bigquery.py:1378-1396`、`sdk/python/feast/infra/offline_stores/bigquery.py:1533-1584`

## 边界与成本

【源码确认】空时间要分列看。示例中若更正版本的 C 为空，开启截止会把它排除；若所有版本都晚于 T，仍保留样本行。E 为空则有另一层区别：Delta 在连接前主动清理源端空 E，普通文件路径的 `_filter_ttl` 却将空 E 当作有效左连接结果，创建截止也跳过它。不能把源表中的空 E 等同于业务上的“从未发生”。`sdk/python/tests/unit/infra/offline_stores/test_filter_by_created_timestamp.py:207-241`、`sdk/python/feast/infra/offline_stores/dask.py:376-379`、`sdk/python/feast/infra/offline_stores/dask.py:1472-1480`、`sdk/python/feast/infra/offline_stores/dask.py:1544-1549`

【设计推断】同键同 T、不同标签的两条样本在 Dask 可能合并，BigQuery 则可复用同一候选而保留两行。若 E、C 都相同但值不同，两者均没有业务第三排序键。训练集应检查样本数量和唯一性，必要时先在源端确定唯一版本。`sdk/python/feast/infra/offline_stores/dask.py:1598-1623`、`sdk/python/feast/infra/offline_stores/bigquery.py:1863-1904`

【源码确认】无样本时，默认起点按最大正 TTL 回推，没有则回推 30 天。Dask 用终点造一行、清空本轮连接键做快照，起点进入元数据，未作为独立行过滤条件；BigQuery 则先以 `BETWEEN` 和 `UNION DISTINCT` 选窗口内出现的键，再按终点取值。两者都不能理解为返回窗口内所有原始事件。`sdk/python/feast/utils.py:260-288`、`sdk/python/feast/infra/offline_stores/dask.py:209-219`、`sdk/python/feast/infra/offline_stores/dask.py:381-417`、`sdk/python/feast/infra/offline_stores/dask.py:449-461`、`sdk/python/feast/infra/offline_stores/bigquery.py:650-692`

【设计推断】Dask 热键的中间行数可能接近样本数乘历史版本数，缩短 TTL 不会阻止连接前展开。多处 `persist()` 加上最终本地收集会影响峰值内存；`del` 只解除一个引用。BigQuery 能把时间裁剪和排序移到仓库端，但仍有临时表、扫描和结果下载成本。`sdk/python/feast/infra/offline_stores/dask.py:391-447`、`sdk/python/feast/infra/offline_stores/dask.py:1380-1395`、`sdk/python/feast/infra/offline_stores/bigquery.py:1795-1813`、`sdk/python/feast/infra/offline_stores/bigquery.py:1378-1382`

## 扩展和测试

【源码确认】扩展时区分逐样本检索 `get_historical_features`、按键拉最新和拉全量三个入口；要支持创建时间截止，应实现并声明能力。已有测试覆盖模板条件、空 C 和全部版本过晚。`sdk/python/feast/infra/offline_stores/offline_store.py:490-580`、`sdk/python/tests/unit/infra/offline_stores/test_filter_by_created_timestamp.py:65-120`、`sdk/python/tests/unit/infra/offline_stores/test_filter_by_created_timestamp.py:197-241`

【运行验证】[实验 A](../05-validation.md) 通过真实 Parquet 与 Dask 查询验证了创建时间开关，未对真实 BigQuery 执行查询。

【待验证】建议用相同输入跨后端核对：恰在 TTL 下界、重复样本、某一事件的 C 全空、亚秒 TTL。尤其注意 SQL 的整数秒截断和 `MAX(C)` 后按 C 等值回连；不要从正常样本推断空值行为。`sdk/python/feast/infra/offline_stores/offline_utils.py:150-153`、`sdk/python/feast/infra/offline_stores/bigquery.py:1844-1874`
