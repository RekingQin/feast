# 物化调度：一次调用到底提交了什么

[导航](../README.md)

【源码确认】物化把离线数据按视图和时间窗口送入目标存储。命令行负责解释参数，`FeatureStore` 选视图、定窗口、调度并登记进度，`PassthroughProvider` 和引擎负责读写。两个 SDK 方法返回 `None`，调用方需要分开观察目标数据、注册表里的视图状态和物化区间。这里的“全量”指显式指定窗口，不表示清空目标再重建。下文是静态源码分析；本地显式窗口的实测见[实验 A、C](../05-validation.md)。

定位：`sdk/python/feast/feature_store.py:2746-2762`、`sdk/python/feast/feature_store.py:2989-3015`、`sdk/python/feast/infra/passthrough_provider.py:605-641`。

```mermaid
flowchart TD
    CLI["CLI 解析时间和视图名"] --> SDK["FeatureStore 两种入口"]
    SDK -->|远程| HTTP["服务端鉴权、同步执行或异步预占"]
    HTTP --> S["服务端 SDK 本地分支"]
    SDK -->|本地| S
    S --> V["解析版本和视图，遍历求窗口"]
    V -->|按需视图| O["立即离线取数、变换、写在线库"]
    V -->|普通与流视图| Q["收集视图及各自起点"]
    Q -->|默认| P["逐个标记并调用 Provider"]
    Q -->|支持批量| B["批量标记并直接提交引擎"]
    P --> E["引擎读写"]
    B --> E
    E -->|成功| R["SDK 或引擎登记区间"]
    E -->|失败| F["尝试恢复状态，已写数据不撤销"]
```

## 一、从命令行到候选集合

【源码确认】`feast materialize START_TS END_TS` 用 `parser.parse` 解析时间；`feast materialize-incremental END_TS` 用 `datetime.fromisoformat`，之后都补齐时区。两者允许重复指定 `-v/--views`，没传时传入 `None`，不是空列表。全量的 `--disable-event-timestamp` 与两个时间参数互斥，由 CLI 构造从 1970 年元旦 UTC 到当前时刻的窗口，不要求把源事件时间改成写入时间。直接调用本地 SDK 仍须传起止时间，方法只检查起点不晚于终点并转交标志；服务端会重建该特殊窗口，普通窗口则拒绝起止相等。

定位：`sdk/python/feast/cli/cli.py:417-517`、`sdk/python/feast/feature_store.py:3036-3076`、`sdk/python/feast/feature_store.py:3139-3148`、`sdk/python/feast/feature_server.py:528-547`。

【源码确认】指定版本要求恰好一个视图并开启注册表在线版本功能；`latest` 回到活动定义。未点名时，普通视图和流视图要求在线且启用，按需视图（ODFV）要求启用并允许写在线库。点名时按版本或名称查找，禁用视图、标签视图会报错；`online=False` 但 `offline=True` 的普通视图可以显式入选。选择逻辑按传入顺序追加，没有为整批目标补齐上游或去重。

定位：`sdk/python/feast/feature_store.py:1290-1317`、`sdk/python/feast/feature_store.py:1342-1427`。

## 二、增量起点为什么可能越过缺口

【源码确认】普通视图分别读取 `most_recent_end_time`，即已保留区间的最大终点，并非最后写入行的事件时间。没有记录时，缺少 TTL 抛错，正 TTL 取**当前 UTC 时间减 TTL**，其余分支回退 52 周。这里没有全量入口那样的逆序检查。以今天执行去年的回填为例，首跑且 TTL 仅七天时，计算出来的起点会晚于指定终点。

定位：`sdk/python/feast/feature_view.py:987-997`、`sdk/python/feast/feature_store.py:2863-2899`。

【源码确认】文件注册表按项目和视图名找到已有定义，追加请求区间，更新状态为 `AVAILABLE_ONLINE`，再提交；SQL 注册表也读取原对象，更新区间与状态后写回。区间默认全留，可合并相接或重叠窗口，也能按数量或相对最大终点的天数裁剪。正常窗口下各策略都保留最大终点，合并并不会填平间隙。

定位：`sdk/python/feast/infra/registry/registry.py:1140-1202`、`sdk/python/feast/infra/registry/sql.py:2073-2102`、`sdk/python/feast/feature_view.py:62-121`。

【设计推断】若已登记 08:00–09:00、11:00–12:00，下一次增量从 12:00 开始；补跑 09:00–11:00 也不会把水位降到 11:00。迟到事件同理。尤其是 Local 输出节点遇空表直接返回，计划正常结束仍可登记请求终点。要修复缺口，应按源数据实际可见时间选择显式窗口，不能只看任务成功标志。

依据：`sdk/python/feast/infra/compute_engines/local/nodes.py:438-444`、`sdk/python/feast/infra/compute_engines/local/compute.py:85-99`、`sdk/python/feast/feature_store.py:2955-2960`。

【源码确认】水位还要和读取端的区间约定一起看。以 Dask 文件源为例，同时给定两端时，源码用 `inclusive="both"`，单端过滤也包含等号。相邻两次增量都可能读到恰好位于交界的同一事件。对于 SQLite 普通写，冲突键是实体键与特征名，只有旧事件时间为空或新时间不早于旧时间才更新。较老的回填通常不能替换更新的值，但时间相同而内容不同的两行仍可能互相覆盖。这个判定不比较创建时间，也不能外推到追加接口。

定位：`sdk/python/feast/infra/offline_stores/dask.py:573-588`、`sdk/python/feast/infra/online_stores/sqlite.py:345-359`、`sdk/python/feast/infra/compute_engines/utils.py:99-112`。

## 三、两种依赖，两条数据路径

【源码确认】遍历候选集合时，普通任务先暂存，ODFV 当场执行，并不等待本次普通任务写完。增量 ODFV 用指定终点减来源视图中最大的正 TTL，没有正值则减 52 周。它逐源拉取最新行，恢复字段映射，拼接后按实体键和时间去重，构造实体表，再调用历史检索补齐投影、执行变换、写入在线库。无来源、无连接键、时间列名不唯一或没有数据时可告警跳过，不走普通任务的区间提交。

定位：`sdk/python/feast/feature_store.py:2832-2863`、`sdk/python/feast/feature_store.py:3081-3107`、`sdk/python/feast/feature_store.py:2513-2568`、`sdk/python/feast/feature_store.py:2572-2642`。

【源码确认】普通任务的依赖在单个目标内部展开。`FeatureResolver` 沿 `source_views` 递归，按名称复用节点并检测环；通用 `FeatureBuilder` 先排序逻辑视图，再为根目标挂输出节点。Local 输出先分批写在线库，再按配置写离线库。所有普通任务正常返回后，SDK 才尝试预计算受影响且开启预计算的服务；单个服务预计算失败仅记警告。

定位：`sdk/python/feast/infra/compute_engines/feature_resolver.py:62-82`、`sdk/python/feast/infra/compute_engines/feature_builder.py:156-182`、`sdk/python/feast/infra/compute_engines/local/nodes.py:446-484`、`sdk/python/feast/feature_store.py:3177-3188`、`sdk/python/feast/feature_store.py:3509-3528`。

## 四、状态、并发与失败传播

【源码确认】默认逐视图执行。`GENERATED` 或 `AVAILABLE_ONLINE` 可进入 `MATERIALIZING`，`CREATED` 不可直接进入；未指定状态跳过预写，已经在物化中的视图按已预占处理，失败回退目标设为 `GENERATED`。Provider 将单个任务交给引擎，要求仅返回一个作业，状态为 `ERROR` 且持有异常才重抛。调用异常会尝试恢复当前视图状态并中断循环；成功后的区间提交位于该捕获块之外，提交失败不会走同一恢复分支。读侧默认不放行物化中状态，可通过 `serve_features_while_materializing` 放行。

定位：`sdk/python/feast/feature_view.py:153-163`、`sdk/python/feast/feature_store.py:2902-2960`、`sdk/python/feast/feature_store.py:3116-3175`、`sdk/python/feast/infra/passthrough_provider.py:628-641`、`sdk/python/feast/utils.py:1526-1549`。

【源码确认】`supports_batch` 为真时，SDK 先逐个标记，再一次提交。非法迁移会恢复先前标记的视图；引擎抛错或作业数量不符会尝试整批恢复。正常返回按位置配对，仅 `ERROR` 归为失败，恢复失败项，成功项由 SDK 登记，除非引擎声明自己已登记。最后仅在取得异常对象时抛出首个错误。因此自定义引擎不能把仍在运行的作业当作完成结果交回。

定位：`sdk/python/feast/feature_store.py:512-558`、`sdk/python/feast/feature_store.py:592-643`、`sdk/python/feast/feature_store.py:660-690`。

【源码确认】批量不等于并发。基类逐项调用，Operator 则把多个任务打进同一集群资源，容器内按 `concurrency` 串行或用线程池执行。每个任务单建 `FeatureStore`，成功即提交自己的区间；其他任务失败仍继续收集结果，最后以非零状态退出。多任务时控制端再按注册表状态区分成败。

定位：`sdk/python/feast/infra/compute_engines/base.py:92-105`、`sdk/python/feast/infra/compute_engines/base.py:158-163`、`sdk/python/feast/infra/compute_engines/operator/compute.py:203-229`、`sdk/python/feast/infra/compute_engines/operator/compute.py:319-343`、`sdk/python/feast/infra/compute_engines/operator/launcher.py:77-103`、`sdk/python/feast/infra/compute_engines/operator/launcher.py:133-178`。

【待验证】版本参数经过服务端转发，不等于集群容器最终使用同一版本。Operator 在配置中只为每个任务保存视图名、起点和终点，容器内再按名称查视图。若活动版本与指定历史版本不同，建议用两个字段集合不同的定义检查实际读列、目标表和区间归属。扩展任务协议时，应同时检查提交端序列化和执行端查找逻辑。

依据：`sdk/python/feast/infra/compute_engines/operator/compute.py:345-362`、`sdk/python/feast/infra/compute_engines/operator/launcher.py:74-100`、`sdk/python/feast/feature_server.py:1231-1239`。

【源码确认】在线库类型为 `remote` 时，SDK 改发 HTTP 请求。服务端先校验写权限；同步等待，异步先查冲突、预写状态、提交专用线程池再返回 202。默认两个工作线程，冲突返回 409；异步失败记日志并尝试重置仍在物化的视图。远程 SDK 只允许异步搭配 `force`，它重置状态，并不取消旧任务。

定位：`sdk/python/feast/feature_store.py:2669-2672`、`sdk/python/feast/feature_store.py:2714-2744`、`sdk/python/feast/feature_server.py:429-524`、`sdk/python/feast/feature_server.py:629-643`、`sdk/python/feast/feature_server.py:1212-1264`、`sdk/python/feast/feature_server.py:1275-1320`。

## 五、重跑与二次开发

【设计推断】假设三个普通视图按甲、乙、丙的顺序执行，乙在提交区间时断连。甲已经推进；乙的目标库可能全部写完，注册表是否收到请求则要重新读取；丙还没启动。逐视图耗时指标在登记前就上报，可能显示乙成功，而外层调用报告失败。此时应重新拉取各视图的区间，单独补乙、丙，还要检查因外层提前退出而未刷新的服务向量。若改用批量引擎，丙也可能早已成功，不能按列表截取“失败项及其后全部视图”重跑。

依据：`sdk/python/feast/feature_store.py:3136-3188`、`sdk/python/feast/feature_store.py:3199-3202`、`sdk/python/feast/feature_store.py:610-643`。

【设计推断】冲突检查和状态写入是两个操作，写状态失败还可能仅记警告，不能当作跨进程互斥锁。提高并发可减少独立任务排队，但会增加注册表竞争和写库压力。恢复前先确认旧作业已停，逐视图比对水位、源行和目标行。在线写到一半失败、在线成功而离线失败、数据成功而登记失败，都可能留下可见数据。恢复状态不等于撤回这些写入；追加模式重放前尤须核实后端去重语义。

依据：`sdk/python/feast/feature_server.py:451-501`、`sdk/python/feast/infra/compute_engines/local/nodes.py:463-484`、`sdk/python/feast/feature_store.py:3149-3175`。

【待验证】扩展批量引擎时，约定同序、等长、终态和唯一水位写入方。建议注入第二批写失败、登记失败、作业错序与双请求竞争，分别断言状态、区间和实际行；另测首跑历史终点、空窗及迟到补写。可参考异步线程池与多源 ODFV 用例：`sdk/python/tests/unit/test_materialize_version_forwarding.py:124-150`、`sdk/python/tests/integration/materialization/test_universal_materialization.py:171-215`。
