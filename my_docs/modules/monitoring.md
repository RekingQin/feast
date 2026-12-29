# 数据质量监控｜从基线到分布比较与逐行回放

[导航](../README.md) · [离线检索](offline.md) · [存储契约](storage.md)

## 模块定位与目录

【源码确认】要回答“最近一周的转化率分布变了吗”，从 `sdk/python/feast/monitoring/` 的 `MonitoringService` 入手：它从 Registry 解析视图，按批源和事件时间取数，把统计交给 Provider 的 OfflineStore。要回答“某次请求的值离线还能算出来吗”，则看同目录的 `ConsistencyService`。前者保存窗口摘要，后者返回逐行比较结果。见 `sdk/python/feast/monitoring/monitoring_service.py:93-118`、`sdk/python/feast/monitoring/monitoring_service.py:825-846`、`sdk/python/feast/monitoring/monitoring_service.py:973-991`、`sdk/python/feast/monitoring/consistency_service.py:647-686`。

目录：[触发与调度](#触发与调度) · [基线与窗口](#基线与窗口) · [统计与落表](#统计与落表) · [两种比较](#两种比较) · [外部对接](#外部对接) · [扩展与测试](#扩展与测试)

## 触发与调度

【源码确认】`data_quality_monitoring` 默认未配置；配置后 `auto_baseline` 默认开启。仓库 apply 收尾时按视图提交缺基线的字段，另起一个线程串行执行；提交或执行异常只记调试信息。这个触发点在仓库操作层，不能据此认为每次直接调用 `FeatureStore.apply()` 都会补基线。见 `sdk/python/feast/repo_config.py:354-358`、`sdk/python/feast/repo_config.py:590-599`、`sdk/python/feast/repo_operations.py:440-497`、`sdk/python/feast/monitoring/monitoring_service.py:782-819`。

```mermaid
flowchart TD
    A[仓库 apply] --> B[逐视图提交 baseline]
    B --> C[后台线程执行]
    C --> J[DQMJobManager.execute_job]
    R[REST 常规计算] -->|提交后同步执行| J
    J --> S[MonitoringService]
    K[feast monitor run] --> S
    S --> N[OfflineStore.compute_monitoring_metrics]
    N -->|未实现| P[拉取 Arrow 表并调用 MetricsCalculator]
    N -->|原生结果| W[保存特征和视图摘要]
    P --> W
    W -->|普通窗口| F[回读视图摘要并保存服务摘要]
```

【源码确认】`feast monitor run` 接收项目、视图、字段、日期和粒度。批模式下，日期和粒度都缺省才进入自动分支：加 `--set-baseline` 就只补基线，否则按视图自动算五档，不传字段过滤器。显式分支直接调用 `compute_metrics`。这里的“自动”指推算窗口，不是按日唤醒。见 `sdk/python/feast/cli/monitor.py:94-117`、`sdk/python/feast/cli/monitor.py:131-185`。

【源码确认】REST 未启用监控时取服务报 503；批计算要求 `UPDATE`，不点名时限定授权视图。`/monitoring/compute` 若设基线且没给日期，直接返回摘要；否则校验粒度，非法返回 400。常规计算和 `/monitoring/auto_compute` 都在请求内执行完才返回作业 ID 和摘要。见 `sdk/python/feast/api/registry/rest/monitoring.py:78-95`、`sdk/python/feast/api/registry/rest/monitoring.py:109-128`、`sdk/python/feast/api/registry/rest/monitoring.py:199-287`。

【源码确认】`DQMJobManager.submit` 把 UUID、参数和 `pending` 写入作业表；`execute_job` 转 `running`，分派后写 `completed` 和摘要，分派异常则记 `failed` 并重抛。但服务逐视图捕获异常后仍可返回完成，排查时要核对实际计算的视图数、特征数和日期。见 `sdk/python/feast/monitoring/dqm_job_manager.py:25-48`、`sdk/python/feast/monitoring/dqm_job_manager.py:112-165`、`sdk/python/feast/monitoring/monitoring_service.py:522-560`。

## 基线与窗口

【源码确认】`compute_baseline` 按已有基线的特征名做差集，未限定来源。它以 1970 年初至 2099 年末近似全量，按计算当天写 `granularity=baseline` 和 `is_baseline=True`。带日期的普通计算也能置标，所以查基线看布尔值，不能只查粒度。见 `sdk/python/feast/monitoring/monitoring_service.py:24-33`、`sdk/python/feast/monitoring/monitoring_service.py:435-473`、`sdk/python/feast/monitoring/monitoring_service.py:741-754`、`sdk/python/feast/monitoring/monitoring_service.py:993-1048`。

【设计推断】假设 A 已有基线，新加 B。筛选只算 B，但 `_save_computed_metrics` 在结果非空时按项目和整个视图清标，没传特征名或来源。Dask 会把 A 的旧行也改为非基线，再只写 B；下次 A 又可能被判缺失。这里应区分“跳过已有字段”和“保留已有标记”。见 `sdk/python/feast/monitoring/monitoring_service.py:911-934`、`sdk/python/feast/infra/offline_stores/dask.py:861-885`。

【源码确认】`auto_compute` 以各视图最大事件时间为右端，缺时间就跳过；补基线后分别回看 1、7、14、30、90 天，按窗口起始日记账。显式日期则从起日 UTC 零点算到止日 23:59:59，整段只聚合一次。例如指定七天并标 `daily`，不会产出七个日点。见 `sdk/python/feast/monitoring/monitoring_service.py:151-219`、`sdk/python/feast/monitoring/monitoring_service.py:852-867`、`sdk/python/feast/monitoring/monitoring_service.py:1023-1048`。

【源码确认】还要区分三个时间。`metric_date` 用来检索窗口，`computed_at` 是计算时间，`max_event_timestamp` 在显式计算中来自全源最大时间与窗口终点的较小值；全源最大时间早于起点则为空。若源中只有周一和周五的事件，查询周二到周三，写出的时间上界仍可能是周三末，不能凭此断言窗口有数据。见 `sdk/python/feast/monitoring/monitoring_service.py:50-63`、`sdk/python/feast/monitoring/monitoring_service.py:524-534`、`sdk/python/feast/monitoring/monitoring_service.py:1030-1046`。

## 统计与落表

【源码确认】`_classify_fields` 把整数、浮点和十进制数归为数值，字符串和布尔归为类别，其余跳过。`_compute_from_source` 优先调用后端；只有 `NotImplementedError` 触发 `pull_all_from_table_or_query → to_arrow → MetricsCalculator.compute_all`。临时计算复用此链，直接返回逐列字典。见 `sdk/python/feast/monitoring/metrics_calculator.py:24-54`、`sdk/python/feast/monitoring/monitoring_service.py:882-898`、`sdk/python/feast/monitoring/monitoring_service.py:1164-1203`、`sdk/python/feast/monitoring/monitoring_service.py:566-614`。

【源码确认】Arrow 路径先以总行数算空值率，再去空。数值转双精度，计算均值、样本标准差、极值、P50/P75/P90/P95/P99 和默认 20 桶直方图；类别按频次排序，保留前十、其余总数及不同值数。零行空值率也是零，不能当作数据完整。见 `sdk/python/feast/monitoring/metrics_calculator.py:73-123`、`sdk/python/feast/monitoring/metrics_calculator.py:125-187`。

【源码确认】原生计算不等于 SQL。Dask 先读文件为 Arrow 表，再按闭区间过滤并逐列统计；PostgreSQL 用一条聚合查询批算数值列，随后按列查询直方图，普通范围用 `width_bucket` 分桶。见 `sdk/python/feast/infra/offline_stores/dask.py:725-763`、`sdk/python/feast/infra/offline_stores/dask.py:907-960`、`sdk/python/feast/infra/offline_stores/contrib/postgres_offline_store/postgres.py:1097-1179`、`sdk/python/feast/infra/offline_stores/contrib/postgres_offline_store/postgres.py:1193-1215`。

【源码确认】先写特征行，再写视图行。视图行数取各列最大值，空值率取列均值。普通批窗口还按日期和粒度回读批视图行，以服务投影中的视图名筛选，按特征数加权平均；没有再按投影列裁剪。见 `sdk/python/feast/monitoring/monitoring_service.py:924-947`、`sdk/python/feast/monitoring/monitoring_service.py:1323-1378`、`sdk/python/feast/monitoring/monitoring_utils.py:291-347`。

【源码确认】`monitoring_utils` 定义特征、视图、服务、作业四套表。特征键是项目、视图、特征、起算日期、粒度和来源，不含结束日期或基线标记。Dask 在 `feast_monitoring/` 下拼接新旧数据，按键保留末行，重写 Parquet；PostgreSQL 用 `ON CONFLICT` 更新非键列。见 `sdk/python/feast/monitoring/monitoring_utils.py:17-29`、`sdk/python/feast/monitoring/monitoring_utils.py:42-75`、`sdk/python/feast/infra/offline_stores/dask.py:814-841`、`sdk/python/feast/infra/offline_stores/dask.py:1062-1091`、`sdk/python/feast/infra/offline_stores/contrib/postgres_offline_store/postgres.py:1301-1333`。

【源码确认】回读时，`get_timeseries` 直接委托 `get_feature_metrics`，不会把日统计重新聚成周统计。Dask 按项目、非空过滤项及包含两端的日期范围筛行，按日期升序返回；规范化函数把直方图从 JSON 还原、日期转为字符串，并将非有限浮点数置空。要复查某次计算，应显式传入粒度和来源。见 `sdk/python/feast/monitoring/monitoring_service.py:665-695`、`sdk/python/feast/monitoring/monitoring_service.py:756-776`、`sdk/python/feast/infra/offline_stores/dask.py:1102-1136`、`sdk/python/feast/monitoring/monitoring_utils.py:246-283`。

## 两种比较

【源码确认】比较批源和线上样本时，先对齐列名。服务投影把“视图别名双下划线特征名”映射回原视图和特征，保存时用 `data_source_type=log` 区分批源的 `batch`。未命中映射时退回服务名和原始列名，按视图查不到同名行时应先核对这一步。见 `sdk/python/feast/monitoring/monitoring_service.py:1092-1118`、`sdk/python/feast/monitoring/monitoring_service.py:1230-1245`。

【源码确认】特征页把基线与最新窗口分开选，优先有数据的窗口。数值图按区间重叠比例把基线频数分配到当前桶，再各自归一化；类别图只画当前窗口。这里比较的是分布形状，不是逐行匹配率。见 `ui/src/pages/features/FeatureMonitoringTab.tsx:52-110`、`ui/src/pages/monitoring/components/histogramUtils.ts:27-86`、`ui/src/pages/monitoring/components/HistogramChart.tsx:115-127`。

【设计推断】重分桶假设基线桶内近似均匀。比如基线桶覆盖 0 到 10，共有一百条；当前范围只覆盖 0 到 5，就只分到五十条，之后又按保留下来的总数归一化。超出当前范围的尾部可能在图上消失，判断漂移还应核对两侧极值和样本数。见 `ui/src/pages/monitoring/components/histogramUtils.ts:51-86`。

【源码确认】`/monitoring/consistency` 不要求开启质量监控，但要求服务的在线和离线读取权限，不落表。`ConsistencyService` 对请求记录采样，以记录时间为事件时间回放 `get_historical_features`，跳过窗口聚合，按临时行号一对一内连接。数值按容差比较，总分是匹配数除以双方都有值的单元格数；无可比值返回空，单边缺失另计。见 `sdk/python/feast/api/registry/rest/monitoring.py:412-459`、`sdk/python/feast/monitoring/consistency_service.py:542-603`、`sdk/python/feast/monitoring/consistency_service.py:624-635`、`sdk/python/feast/monitoring/consistency_service.py:151-166`、`sdk/python/feast/monitoring/consistency_service.py:228-264`。

【源码确认】例如测试中第一列两次匹配、一次不匹配；第二列一次匹配、一次在线过期而离线有值。总分是 3/4，另报一次单边缺失。只盯总分会漏掉过期问题。若服务没有配置记录来源，或指定时间段没有记录，返回 `skipped` 和原因，不能解释成零分。见 `sdk/python/tests/unit/monitoring/test_consistency_service.py:144-164`、`sdk/python/feast/monitoring/consistency_service.py:470-491`、`sdk/python/feast/monitoring/consistency_service.py:525-540`。

## 外部对接

【源码确认】OpenLineage 回答“哪次运行连接了哪些数据集”。apply 可发对象血缘，远程 Registry 跳过客户端重复发送。物化仅在 START 成功后保留运行 ID，供 COMPLETE 或 FAIL 使用。消费端把输入、作业、输出连成有向边。见 `sdk/python/feast/feature_store.py:1968-1984`、`sdk/python/feast/feature_store.py:3227-3282`、`sdk/python/feast/openlineage/processor.py:192-243`。

【源码确认】MLflow 回答“哪次实验用了哪些特征”。开启 `auto_log` 后，历史检索在返回作业前向活跃运行记录特征引用和提交耗时，并非取数完成耗时。开启 `log_operations` 时物化另建操作运行，记录视图、日期与耗时。这两条对接路径都不负责写质量基线。见 `sdk/python/feast/feature_store.py:2255-2289`、`sdk/python/feast/mlflow_integration/logger.py:62-109`、`sdk/python/feast/feature_store.py:3204-3225`、`sdk/python/feast/mlflow_integration/logger.py:264-301`。

【源码确认】还有一个数据流向相反的入口：`MlflowDatasetSource.to_arrow` 将评估数据集转成 Arrow 表，或下载运行中的 Parquet、CSV 制品再读取，回写另需批源。它解决的是数据从哪里来，与把检索上下文写入实验运行是两件事。见 `sdk/python/feast/infra/data_sources/mlflow/mlflow_dataset_source.py:75-100`、`sdk/python/feast/infra/data_sources/mlflow/mlflow_dataset_source.py:340-369`、`sdk/python/feast/infra/data_sources/mlflow/mlflow_dataset_source.py:385-431`。

## 扩展与测试

【设计推断】周期任务可由外部调度 `feast monitor run`。新后端先实现建表、更新、查询和清标，再优化最大时间和统计下推。文件后端五档重复读源、整表改写，适合先验证口径；大表应衡量扫描量和并发覆盖风险。见 `sdk/python/feast/infra/offline_stores/offline_store.py:677-732`、`sdk/python/feast/infra/offline_stores/offline_store.py:747-808`、`sdk/python/feast/infra/offline_stores/dask.py:1081-1091`。

【待验证】现有测试断言新增字段只算一列，未回读旧标记。建议用真实 Parquet 连续补两次基线，再检查 A、B 标记和同键重算结果。下推与回退、全空列和单值标准差可对照现有断言；本文仅静态阅读，未运行测试。见 `sdk/python/tests/integration/monitoring/test_monitoring_integration.py:260-282`、`sdk/python/tests/integration/monitoring/test_monitoring_integration.py:699-740`、`sdk/python/tests/unit/monitoring/test_compute_correctness.py:448-477`。
