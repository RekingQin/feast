# 计算引擎：从视图依赖到 Local 与 Ray 的实际写入

[导航](../README.md)

【源码确认】计算引擎接收目标视图、项目和时间范围，把声明式定义编译成可执行节点，最后返回作业状态。离线库决定怎样取数，引擎决定怎样组织变换和输出，在线库负责最终存储。三个选择相互独立：使用 Ray 引擎不代表从源到目标都在集群执行。本文只分析 Python 物化源码，未运行作业。

## 一、入口、目录与输入输出

【源码确认】`PassthroughProvider` 分别延迟创建并缓存离线库、在线库和批引擎。读取 `batch_engine_config` 后，它把短名映射为类路径，动态导入并注入配置与两个存储实例。单视图入口构造 `MaterializationTask`，默认 `only_latest=True`。`ComputeEngine.materialize` 将单项包装成列表，先检查追加能力，再逐个调用 `_materialize_one`，返回作业列表。Provider 要求单项只返回一个作业，对携带异常的 `ERROR` 重新抛出。

定位：`sdk/python/feast/infra/passthrough_provider.py:176-242`、`sdk/python/feast/infra/passthrough_provider.py:628-641`、`sdk/python/feast/infra/common/materialization_job.py:12-37`、`sdk/python/feast/infra/compute_engines/base.py:116-163`。

```mermaid
flowchart TD
    A["Provider 组装任务"] --> B["ComputeEngine 检查能力、构造上下文"]
    B --> C["FeatureResolver 展开视图依赖"]
    C --> D["FeatureBuilder 生成物理计划"]
    D --> L["LocalSourceReadNode"]
    L --> F["Dask 文件源：排序、时间过滤、可选取最新"]
    F --> T["compute → pandas → Arrow"]
    T --> N["变换或连接、过滤、聚合或去重、可选校验"]
    N --> O["LocalOutputNode 根视图写出"]
    D --> R["RayReadNode"]
    R --> M["Dataset 批变换或分组计算"]
    M --> W["RayWriteNode 分批写出并物化结果"]
    W -->|派生视图依赖| P["RayDerivedReadNode 取首个父结果"]
    O --> S["在线写入：覆盖或追加；可选离线写入"]
    W --> S
```

## 二、逻辑图和物理图的职责

【源码确认】引擎从注册表读取实体定义，和项目、配置、存储、可选实体表组成 `ExecutionContext`。`FeatureResolver` 递归访问 `source_views`，用当前路径识别环，按名称复用已解析视图。通用 `FeatureBuilder` 按上游优先顺序展开：有源时读源并按需变换，无源时由变换或连接消费父节点，随后过滤，聚合与去重二选一，最后按配置校验。只有根视图挂输出节点，再从输出反向遍历生成执行顺序。

定位：`sdk/python/feast/infra/compute_engines/base.py:180-200`、`sdk/python/feast/infra/compute_engines/feature_resolver.py:62-82`、`sdk/python/feast/infra/compute_engines/feature_builder.py:121-182`。

【源码确认】物理拓扑排序按对象身份去重；`ExecutionPlan.execute` 清空旧输出，顺序调用节点，按名称保存 `DAGValue` 并返回末项。普通物化走这条路径，即使 SDK 只给了一个增量窗口，也不自动使用另一个接收 `ChangeSet` 的增量算法。并行度来自节点调用的计算框架，计划循环本身没有同时启动多个分支。

定位：`sdk/python/feast/infra/compute_engines/algorithms/topo.py:29-43`、`sdk/python/feast/infra/compute_engines/dag/plan.py:49-100`、`sdk/python/feast/infra/compute_engines/local/compute.py:78-99`。

【设计推断】名称也是缓存键。Local 不同分支可有同名的 `source`、`filter`、`dedup`，连接节点却按输入名称取值。如果两个父节点同名，后执行者可能覆盖前者。扩展多源计划时，宜给物理节点加视图前缀，并用两份明显不同的数据检查连接结果。

依据：`sdk/python/feast/infra/compute_engines/local/feature_builder.py:35-92`、`sdk/python/feast/infra/compute_engines/dag/node.py:28-48`、`sdk/python/feast/infra/compute_engines/dag/plan.py:49-56`。

## 三、沿 Local 追到 Dask 文件读写

【源码确认】是否只取最新行有两道开关。构图要求任务只需最新、无聚合、无变换、无自定义过滤且非追加；读取时还要求 `pull_latest_features` 打开，默认关闭。满足条件时调用 `pull_latest_from_table_or_query` 并要求两个时间边界，否则调用 `pull_all_from_table_or_query`。例如某实体最新一行不满足过滤条件，提前只留这一行会把本可入选的旧行丢掉。

定位：`sdk/python/feast/infra/compute_engines/feature_builder.py:79-119`、`sdk/python/feast/infra/compute_engines/utils.py:60-96`、`sdk/python/feast/repo_config.py:343-347`。

【源码确认】`DaskRetrievalJob` 先保存求值函数。真正取数时，普通文件走 `dd.read_parquet`，Delta 按快照列举片段再交给 Dask。两条拉取路径共用 `evaluate_offline_job`：先检查连接键，再规范时间，按事件时间和可选创建时间一起升序排序，用双闭区间过滤并 `persist`。最新路径按键保留末行，全行路径不折叠；无键时补虚拟实体。特征列列表为空时不裁列，便于变换使用原始输入。

定位：`sdk/python/feast/infra/offline_stores/dask.py:1195-1254`、`sdk/python/feast/infra/offline_stores/dask.py:479-515`、`sdk/python/feast/infra/offline_stores/dask.py:527-588`、`sdk/python/feast/infra/offline_stores/dask.py:604-637`、`sdk/python/feast/infra/compute_engines/feature_builder.py:197-212`。

【源码确认】`LocalSourceReadNode` 调用 `to_arrow()`，内部 `compute()` 先得到完整 pandas 表，再转 Arrow 并恢复字段名。无实体表且未指定后端时选 pandas，也可指定 Polars。连接默认按映射后的键做内连接。过滤节点只在存在实体时间别名时施加时点上界与 TTL 下界；用户过滤独立执行。变换节点实际只取一个输入表，调用函数后转回 Arrow，不能仅凭构图函数接受列表就认定支持多表变换。

定位：`sdk/python/feast/infra/offline_stores/dask.py:118-127`、`sdk/python/feast/infra/compute_engines/backends/factory.py:16-35`、`sdk/python/feast/infra/compute_engines/local/nodes.py:50-102`、`sdk/python/feast/infra/compute_engines/local/nodes.py:192-220`、`sdk/python/feast/infra/compute_engines/local/nodes.py:299-306`。

【源码确认】Local 去重按映射后的实体键分组，事件时间降序，事件时间相同时优先选创建时间较晚的行。普通模式取首行。序列要求 `write_mode="append"`；无限长跳过去重，有限长且上限大于一时，两种后端按事件时间做稠密排名。比如时间为 3、3、2、1，限长二仍会交出 3、3、2 三行；上限为一则走单行分支。候选行裁剪不等于在线库已做跨窗口去重。

定位：`sdk/python/feast/online_config.py:81-94`、`sdk/python/feast/infra/compute_engines/feature_builder.py:79-119`、`sdk/python/feast/infra/compute_engines/local/nodes.py:260-288`、`sdk/python/feast/infra/compute_engines/backends/pandas_backend.py:55-66`、`sdk/python/feast/infra/compute_engines/backends/polars_backend.py:40-56`。

【源码确认】如果配置了聚合，Local 构图时将聚合声明转换为后端操作，分组键来自视图实体，执行节点把 Arrow 转成数据帧，再调用后端的分组聚合并转回 Arrow。下游校验拿到的是聚合结果，不再是源表。因此排查输出缺列时，应先确认分组键和聚合别名，再检查协议转换所需的时间列是否仍然存在。

定位：`sdk/python/feast/infra/compute_engines/local/feature_builder.py:67-80`、`sdk/python/feast/infra/compute_engines/local/nodes.py:237-243`、`sdk/python/feast/utils.py:610-649`。

【源码确认】空表直接返回。非空且开启在线写时，`online_write_batch_size` 控制切批，随后转换出实体键、特征值字典、事件时间和可选创建时间，分别交给 `online_write_batch` 或 `online_append`。基类会提前拒绝引擎或在线库不支持的追加任务。若还开启离线写，Local 最后提交整表；Dask 拒绝 Delta 写入，普通文件要求列顺序匹配，读取旧表、拼接再重写 Parquet。

定位：`sdk/python/feast/infra/compute_engines/local/nodes.py:438-484`、`sdk/python/feast/utils.py:590-651`、`sdk/python/feast/infra/compute_engines/utils.py:99-112`、`sdk/python/feast/infra/compute_engines/base.py:116-138`、`sdk/python/feast/infra/offline_stores/dask.py:677-722`。

## 四、Ray 的分布式边界

【源码确认】`RayComputeEngine` 默认构建专用物化计划。它为每个视图创建写节点，派生读取依赖父写节点，但实现只取 `parent_values[0]` 中的 Dataset，不是从磁盘重读所有父表。派生读取可自行执行变换，后续 `_build` 也可再挂变换节点。旧入口 `from_offline_store=True` 独立走拉取最新行逻辑，明确拒绝追加，不能据此解释默认计划。

定位：`sdk/python/feast/infra/compute_engines/ray/compute.py:97-150`、`sdk/python/feast/infra/compute_engines/ray/compute.py:177-187`、`sdk/python/feast/infra/compute_engines/ray/feature_builder.py:223-248`、`sdk/python/feast/infra/compute_engines/ray/feature_builder.py:282-333`、`sdk/python/feast/infra/compute_engines/ray/nodes.py:820-860`。

【源码确认】读节点优先取 `to_ray_dataset()`；没有该接口就把 Arrow 表送入 Ray，转换异常再尝试 pandas。搭配 Dask 仍会先在调用端汇集结果。原生 Ray 变换直接接收 Dataset；普通函数序列化后通过 `map_batches` 执行，并发取 `max_workers` 或 12，可传入 CPU、GPU 等调度资源。标准分组聚合实际调用 `to_pandas()` 汇集全表；启用时间分片、有窗口且有分组键时才沿分片路径按实体 `map_groups`，共享全局时间网格。

定位：`sdk/python/feast/infra/compute_engines/ray/nodes.py:65-106`、`sdk/python/feast/infra/compute_engines/ray/nodes.py:696-783`、`sdk/python/feast/infra/compute_engines/ray/nodes.py:348-408`、`sdk/python/feast/infra/compute_engines/ray/nodes.py:487-515`。

【源码确认】Ray 离线库的最新读取可按键全局分组，再用事件时间、创建时间选首行。相比之下，物化图的 `RayDedupNode` 只在批内按事件时间排序，取一行或按时间稠密排名，不比较创建时间；同一实体分散在两块时可输出两份候选。过滤也有差别：没有实体时间别名时，Ray 对有 TTL 的时间列按当前时刻回看，旧窗口可能被再次截断。自定义过滤表达式失败只告警，批处理包装器遇其他异常还可能返回原批。

定位：`sdk/python/feast/infra/offline_stores/contrib/ray_offline_store/ray.py:1996-2029`、`sdk/python/feast/infra/compute_engines/ray/nodes.py:606-645`、`sdk/python/feast/infra/compute_engines/ray/nodes.py:244-310`、`sdk/python/feast/infra/compute_engines/ray/utils.py:209-219`。

【源码确认】启用校验也不代表两边检查的行数一致。两种引擎在缺少预期列时都会抛错，遇到不兼容的列类型则记录警告。对于声明为 JSON 的列，Local 逐行检查字符串，Ray 只尝试读取首批一千行；抽样本身失败时仅记调试日志。因此不能用 Ray 校验通过来证明整列没有非法内容。

定位：`sdk/python/feast/infra/compute_engines/local/nodes.py:343-425`、`sdk/python/feast/infra/compute_engines/ray/nodes.py:985-1072`。

## 五、资源生命周期、失败与验证

【源码确认】Ray 初始化在引擎构造时发生。初始化器使用进程级标记，可复用外部会话或选择本地、远端、KubeRay；引擎的 `teardown_infra` 为空，独立的 `shutdown_ray` 才调用关闭函数并清空标记和包装器。写节点传递视图协议字节和序列化配置，工作端每个非空批重建 Provider 和存储实例，先尝试在线写，再按需写离线库。写并发依次取 `write_concurrency`、`max_workers`、1；批函数返回原批，写节点调用 `materialize()`，结果随作业保留。

定位：`sdk/python/feast/infra/compute_engines/ray/compute.py:48-95`、`sdk/python/feast/infra/ray_initializer.py:917-970`、`sdk/python/feast/infra/ray_initializer.py:994-1004`、`sdk/python/feast/infra/common/serde.py:17-42`、`sdk/python/feast/infra/compute_engines/ray/nodes.py:880-952`、`sdk/python/feast/infra/compute_engines/ray/job.py:276-307`。

【源码确认】Local 的上下文与后端选择在异常捕获块外，构图或执行错误则封装为错误作业。Ray 默认路径把上下文构造也包在捕获块内。普通变换和写批不使用吞异常的包装器；写库错误重抛，若传回计划调用方，就转成错误作业。Ray 作业默认不请求重试。另须区分远端代理：`RemoteDatasetProxy.materialize` 提交远端调用就返回新代理，没有像 `count` 那样立即 `ray.get`。

定位：`sdk/python/feast/infra/compute_engines/local/compute.py:78-99`、`sdk/python/feast/infra/compute_engines/ray/compute.py:126-150`、`sdk/python/feast/infra/compute_engines/ray/utils.py:42-86`、`sdk/python/feast/infra/compute_engines/ray/job.py:292-300`、`sdk/python/feast/infra/ray_shared_utils.py:309-327`。

【设计推断】Local 切批能缩小单次协议转换的内存占用，不能消除读取整表的峰值。Ray 批内去重省去全局重分区，但目标库必须处理乱序、重复和累计长度；并发写同一个需要整表重写的文件还有丢更新风险。两种引擎都不能靠错误作业撤销已成功的批次。

依据：`sdk/python/feast/infra/offline_stores/dask.py:124-127`、`sdk/python/feast/infra/offline_stores/dask.py:712-722`、`sdk/python/feast/infra/compute_engines/ray/nodes.py:905-938`、`sdk/python/feast/infra/compute_engines/local/nodes.py:463-484`。

【待验证】二次开发宜先用记录型在线库检查追加候选，再对真实后端做跨块乱序和重复回放；用非幂等派生变换检查是否执行两次。针对 KubeRay 代理注入延迟写失败，比较作业成功、登记水位与远端异常的先后。现有用例可参考 `sdk/python/tests/unit/infra/compute_engines/local/test_sequence_materialization.py:181-239`、`sdk/python/tests/component/ray/test_nodes.py:658-707`、`sdk/python/tests/component/ray/test_nodes.py:743-772`。
