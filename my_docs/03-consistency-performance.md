# 03｜一致性、并发与性能诊断

[导航](README.md) · [工作流](02-workflows.md) · [监控、回放和血缘](modules/monitoring.md)

## 一个“过期”问题，先问哪一只钟

【源码确认】下面这些时间不能互相替换。

1. **样本时间 T、事件时间 E、创建时间 C**：Dask 历史路径按实体连接，再选满足 `E ≤ T`、正 TTL 时 `T − TTL ≤ E` 的候选，可选 `C ≤ T`，最后按 E/C 排序。创建时间既可参与同事件择优，也可做可见性截止，两者不是同一开关。`sdk/python/feast/infra/offline_stores/dask.py:391-447`、`sdk/python/feast/infra/offline_stores/dask.py:1464-1482`、`sdk/python/feast/infra/offline_stores/dask.py:1537-1560`。
2. **物化终点 W**：`most_recent_end_time` 取已记录窗口最大终点。`feast_feature_freshness_seconds` 用当前 UTC 减 W，仅对有终点的普通及流视图设置。没有遍历实体时间。`sdk/python/feast/feature_view.py:987-997`、`sdk/python/feast/metrics.py:270-278`、`sdk/python/feast/metrics.py:547-571`。
3. **在线事件年龄**：普通回填路径在 TTL 正、时间非空且按秒计算的年龄严格超过 TTL 时标 `OUTSIDE_MAX_AGE`，数据仍在。Redis `key_ttl_seconds` 则会调用 `expire`，影响键是否存在。参见 `sdk/python/feast/utils.py:1943-1968`、`sdk/python/feast/infra/online_stores/redis.py:760-773`、`protos/feast/serving/ServingService.proto:137-155`。
4. **定义缓存年龄**：Registry 的 `cache_ttl_seconds` 默认 600，文件型 0 表示不因时间过期；服务 `registry_ttl_sec` 默认 60，0 表示首次刷新后不再由这条定时链调度。设置其中一个不会重写另一个。`sdk/python/feast/repo_config.py:186-198`、`sdk/python/feast/infra/registry/registry.py:1647-1661`、`sdk/python/feast/cli/serve.py:88-95`、`sdk/python/feast/feature_server.py:653-672`。

【运行验证】[本地样例](05-validation.md)里 `W=04:00`，最后一个事件是 `03:00`；值 8 可读但过期。两个时刻之间没有新的事件。**任务推进、水位新鲜、每个实体新鲜是三个不同判断。**

## 谁能看到旧定义

```mermaid
flowchart TD
  A["读取定义"] --> B{"哪种实现"}
  B -->|文件型| F{"允许缓存、有效且未检测到变化"}
  F -->|是| H["返回缓存"]
  F -->|否| L["进入刷新锁并再次判断"]
  L -->|仍需刷新| D["读取并替换快照"]
  L -->|已有新快照且允许复用| H
  B -->|SQL 缓存层| S{"缓存模式"}
  S -->|none| Q["直接查库"]
  S -->|sync 过期| R{"取得非阻塞刷新锁"}
  R -->|否| U["跳过本轮刷新"]
  R -->|是| V["重建快照"]
  S -->|thread| T["先刷新，TTL 正时再定时"]
```

【源码确认】文件 Registry 热路径不等刷新锁；`sync` 本地文件还检查 mtime 是否变大。SQL 继承的 `CachingRegistry` 在 `sync` 抢锁失败时直接返回，`refresh` 遇异常记 debug；如果配置读副本，绕过对象缓存也不等于从写库读。`sdk/python/feast/infra/registry/registry.py:1614-1688`、`sdk/python/feast/infra/registry/caching_registry.py:525-583`、`sdk/python/feast/infra/registry/sql.py:479-488`。另见 [Registry](modules/registry.md)。

【源码确认】在线解析上下文缓存还检查 Registry 有效性与快照时间，服务名反查索引有自己的 300 秒期限；显式 `refresh_registry` 清理相关缓存。`sdk/python/feast/utils.py:1683-1706`、`sdk/python/feast/feature_store.py:308-337`、`sdk/python/feast/feature_store.py:701-724`。

【设计推断】出现多副本间歇性旧列时，固定一个 project、一组 refs 和同一实体，记录进程、定义版本、刷新时间。对照该进程强制刷新前后及另一进程读数；若定义一致但值仍旧，转查在线键、预计算和物化，不再调低定义 TTL。频繁刷新会把成本转到下载、反序列化或 SQL 快照重建。

## 成本模型：哪些量先放大

【设计推断】以下是实验可证伪的估算，非基准实测。设一个视图请求 N 行、U 个唯一键、F 列；对每个实体 k，样本行数为 Sₖ，历史行数为 Hₖ。

- **训练**：按键合并先于时间裁剪时，中间候选数量可达 `Σ Sₖ × Hₖ`，无键则接近笛卡尔积。测量连接前后行数、热点键占比、`compute()` 前后 RSS。仅减 TTL 未必消除展开。依据 `sdk/python/feast/infra/offline_stores/dask.py:1368-1399`、`sdk/python/feast/infra/offline_stores/dask.py:391-447`。
- **物化**：Local 取 Arrow 前有 Dask 到 pandas 的收集；输出切批能控制转换及写操作的批量，不能保证源读取有界。Ray 物化用 `map_batches` 块内去重，但标准聚合的一条分支调用整个 `dataset.to_pandas()`。测量 driver 和 worker 各自的峰值，不能只看集群总内存。依据 `sdk/python/feast/infra/offline_stores/dask.py:118-127`、`sdk/python/feast/infra/compute_engines/local/nodes.py:438-484`、`sdk/python/feast/infra/compute_engines/ray/nodes.py:488-515`、`sdk/python/feast/infra/compute_engines/ray/nodes.py:609-645`。
- **在线**：去重需要排序分组，点查规模接近 U，值和状态回填规模仍为 `N × F`。减少 U 后 P99 不动，先看序列化、转换和结果大小。窗口聚合再乘每实体的 hop 数；序列还需考虑每键事件数。依据 `sdk/python/feast/utils.py:1190-1244`、`sdk/python/feast/utils.py:1943-1968`、`sdk/python/feast/aggregation/tiling/tile_store.py:359-406`。
- **预计算**：把跨视图工作移到写侧。缺失或无效向量可让读请求报错；同步 Push 重算单服务异常却只记 warning。应把预计算覆盖率、失败和数据年龄作为上线条件。依据 `sdk/python/feast/infra/online_stores/online_store.py:322-364`、`sdk/python/feast/feature_store.py:3530-3562`。

【源码确认】HTTP 路由检查 `async_supported.online.read`，否则在线程池执行同步查询。异步在线基类依次 await 窗口、普通、序列三个阶段；阶段内可以并发，Redis 还会合并普通读。转换和结果编码仍有 CPU 成本。见 `sdk/python/feast/feature_server.py:769-788`、`sdk/python/feast/infra/online_stores/online_store.py:964-1012`、`sdk/python/feast/infra/online_stores/online_store.py:631-702`、`sdk/python/feast/infra/online_stores/redis.py:1257-1387`。

## Profiling 与故障定位

【源码确认】`--metrics` 和 YAML 指标配置决定采集类别。`track_request_latency` 用单调时钟，在 `finally` 记录带 endpoint、特征数量标签的直方图和带状态类的计数器；在线读计时在转换前记录。HTTP 路由审计时间段又在响应转换之前结束。三者不能混为客户端端到端时间。`sdk/python/feast/metrics.py:139-168`、`sdk/python/feast/metrics.py:189-249`、`sdk/python/feast/metrics.py:360-445`、`sdk/python/feast/infra/online_stores/online_store.py:399-413`、`sdk/python/feast/feature_server.py:738-788`。

【设计推断】先从下面两条 PromQL 入手，实际部署需补 job 或集群过滤。第一条按请求规模观察五分钟 p99，第二条看各视图每秒过期/缺失的**特征值数**，不是失败请求数。

```promql
histogram_quantile(0.99, sum by (le, feature_count, feature_view_count) (
  rate(feast_feature_server_request_latency_seconds_bucket{endpoint="/get-online-features"}[5m])
))
```

```promql
sum by (feature_view, status) (
  rate(feast_online_features_status_total{status=~"not_found|outside_max_age"}[5m])
)
```

【设计推断】复盘步骤：

1. 固定提交、依赖、进程数和后端；先做单进程冷读，再预热并分开记录。保持 N 不变只改变 U，再分别改变 F、视图数、序列长度、ODFV 开关。以完整响应值、顺序、状态一致作为性能比较门槛。
2. 同时记录客户端分位数、吞吐、请求错误率、后端调用次数、响应字节和 worker RSS。按同一请求追踪分段耗时，**不要用两个分布的 p99 相减**估算转换成本。线程池排队、网络往返和 Python CPU 要分开定位。
3. 在隔离样例上运行 `python -m cProfile -o /tmp/feast.prof smoke.py`，再用 `python -m pstats /tmp/feast.prof` 的 `sort cumulative`、`stats 25` 定位热点。短脚本把导入成本混在结果里，服务路径应单独循环已预热请求；主线程 profile 不能解释 Ray worker 或数据库内部时间。
4. 写入变慢时将 `feast_materialization_duration_seconds` 与读取行数、输出批数、Registry 提交分段对照。单视图路径的 tracker 在 `apply_materialization` 之前，成功计数不能替代对区间落盘的核验。依据 `sdk/python/feast/feature_store.py:3136-3175`、`sdk/python/feast/metrics.py:466-479`。

【待验证】以上 PromQL 未连接实际 Prometheus。跨进程刷新延迟、Ray 峰值、Redis 批读收益以及各指标的合理阈值都取决于部署，不能用本地正确性测试推算。
