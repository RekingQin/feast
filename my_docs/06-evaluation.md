# 06｜架构评价与二次开发路线

[导航](README.md) · [工程实践](04-engineering.md) · [实验记录](05-validation.md) · [待验证清单](TODO.md)

## 抽象真正统一了什么

【设计推断】Feast 最有价值的边界是**统一特征引用与交付接口，将执行选择留给后端**。一个消费方可以使用投影组织特征；离线交给时间点连接，在线交给实体键批读。两者可以独立换执行技术，代价是业务语义横跨协议、投影、后端和响应组装，单测一个类远远不够。

【源码确认】同一 `PassthroughProvider` 的读取路径并不对称：历史入口返回 `RetrievalJob`，在线将解析工作交给 OnlineStore，物化构造 `MaterializationTask`；在同一个类里看见三种方法并不意味着共享查询计划。见 `sdk/python/feast/infra/passthrough_provider.py:376-401`、`sdk/python/feast/infra/passthrough_provider.py:605-667`。Go 还自行决议视图与实体，无法仅靠 Python 端更改获得新能力：`go/internal/feast/featurestore.go:90-130`。

【设计推断】在评估是否采用时，先取一个真实模型的特征集合，检查三个条件：是否有可靠事件时间及可用时间、服务是否需要超出最新值的历史、生产存储能否兑现对应的读取与重试契约。若历史源会原地覆盖旧值，单靠 PIT 查询无法恢复不存在的旧版本；若在线端需要任意历史回溯，受限序列也不自动成为历史仓库。

## 优先级一：先把正确性差异变成可执行契约

### 暂存发布和活动版本

【运行验证】[实验 B](05-validation.md) 显示 SQLAlchemy SQLite 的活动字段会在 `no_promote=True` 时改变，文件后端没有改变。版本数与活动版本号都不能单独揭示差异。这是已复现行为，尚不能直接外推至所有生产数据库。

【源码确认】SQL `_apply_object` 在 `no_promote` 判断前，文件分支则显式放回旧定义。RemoteRegistry 方法虽收参数，请求协议当前没有对应字段。见 `sdk/python/feast/infra/registry/sql.py:1450-1467`、`sdk/python/feast/infra/registry/sql.py:1528-1544`、`sdk/python/feast/infra/registry/registry.py:1002-1020`、`sdk/python/feast/infra/registry/remote.py:273-308`、`protos/feast/registry/RegistryServer.proto:253-262`。

【设计推断】优先补一个跨后端的契约测试：初始 v0 → 新增字段暂存 → 无版本读取维持旧 schema → 按版本读取新 schema → 显式提升 → 另一个进程读取。分别观察活动行、历史记录和在线物理表。SQL 可考虑在更新活动行前判断版本变化，把快照分配和必要的活动更新纳入同一事务；RPC 则需要能力协商或显式拒绝，避免默默丢弃选项。不能简单跳过 `_apply_object`，还需保留首次创建、非结构变更、时间戳及并发冲突行为。

### 双写与重算

【运行验证】[实验 A](05-validation.md) 中在线值 11 在离线列校验失败后仍然存在。该调用没有提供跨存储原子性。同步 Push 还只按首个匹配视图触发检查，异步路径没有同一收尾步骤，见 `sdk/python/feast/feature_store.py:3530-3630`。

【设计推断】短期先将可预先判断的列校验放在产生副作用之前，并报告每视图每目标的结果。这样只能减少可预知的失败，不解决网络中断。业务需要可恢复双写时，选择一个持久事件源，按稳定事件 ID、视图版本、目标记录进度，独立重试并对账。在测试里让第二目标失败，验证同一事件重复输入后覆盖、追加和窗口累加分别满足约定。在定义语义前不要承诺 exactly-once。

## 优先级二：选择最小扩展边界

### 只换在线存储

【源码确认】`RepoConfig` 将在线短名映射或点分名解析为同模块的 `…OnlineStoreConfig`；`get_online_store_from_config` 从配置类反推在线类并无参实例化。`PassthroughProvider` 延迟缓存实例。`sdk/python/feast/repo_config.py:965-973`、`sdk/python/feast/infra/online_stores/helpers.py:16-22`、`sdk/python/feast/infra/passthrough_provider.py:176-196`。

【设计推断】先用 `my_package.store.AcmeOnlineStore` 及 `AcmeOnlineStoreConfig` 做独立验证；如需内建别名再改映射。按以下次序实现和验收：

1. 配置导入和资源管理：建表可重复、部分发布不误删、项目与版本命名不冲突，关闭客户端与删除资源分开。
2. 批写和普通读：行契约为键、值字典、事件时间、可选创建时间。按 `[3,1,3,2]` 测重复乱序和缺失；验证 `None`、空投影与指定子集。参考 `sdk/python/feast/infra/online_stores/online_store.py:93-103`、`sdk/python/feast/infra/online_stores/online_store.py:209-233`、`sdk/python/tests/unit/infra/online_store/test_milvus_online_store.py:1915-1956`。
3. 仅声明已实现的异步、版本、向量及序列能力。`online_append` 与 `online_read_sequence` 默认拒绝；`ComputeEngine` 在读取前同时检查引擎与在线库。见 `sdk/python/feast/infra/online_stores/online_store.py:106-188`、`sdk/python/feast/infra/compute_engines/base.py:116-163`。
4. 如需 Go 读同一份数据，补工厂、编码兼容和同一组二进制样本；验证跨语言 INT64、时间精度、复合键顺序，不能只看接口名。`go/internal/feast/onlinestore/onlinestore.go:44-98`。

### 只换历史仓库或计算框架

【源码确认】离线配置也按同模块约定寻找实现。后端区分历史检索、按键取最新、拉全量等接口，支持创建时间截止需要声明能力；引擎由 `batch_engine` 另行注入。`sdk/python/feast/repo_config.py:987-1000`、`sdk/python/feast/infra/offline_stores/offline_utils.py:251-257`、`sdk/python/feast/infra/offline_stores/offline_store.py:490-580`、`sdk/python/feast/infra/passthrough_provider.py:205-242`。

【设计推断】要把 PIT 推下数仓，先实现 DataSource 的 schema、时间列和列映射，再做 `RetrievalJob` 的取值、取消、清理和错误映射。用重复标签、未来值、精确 TTL 边界、迟到更正、空键及无匹配实体做金标。只改物化拓扑则优先替换引擎或 builder，保持 task/job、写入和水位归属不变。引入分布式批处理之前，先检查[执行节点](modules/engine.md)是否重新汇集到单机。

### 扩展元数据与协议

【源码确认】Registry 类型受映射限制，不能照搬存储插件的点分路径规则。SQL 二进制列使用 `ProtoBytes` 以适配 MySQL、MariaDB 的 `LONGBLOB`。`sdk/python/feast/repo_config.py:944-951`、`sdk/python/feast/infra/registry/sql.py:109-130`。协议生成命令见[工程实践](04-engineering.md)。

【设计推断】新增一个可选字段至少核对：协议编号和缺省语义 → Python 构造与双向转换 → 等价判断和差异比较 → 历史版本判定 → Registry 直查及全量缓存 → Remote 请求/响应 → Go、Java、UI 使用者。用旧快照读入再写出、旧客户端读新服务，以及“仅改该字段时 diff 是否如预期”三组样例验收。已有表扩列另做迁移，不依赖 `create_all`。

## 优先级三：在正确性基线之上优化

【设计推断】先测[成本模型](03-consistency-performance.md)再决定优化顺序：

- Dask 热键展开：在不改变空样本保留及创建时间语义的前提下比较源端裁剪或按时间有序的连接；逐行对齐结果，再看中间行数与 RSS。不可把仅按 E 的 as-of 直接替换双时间逻辑。
- Ray：用多分区且同键跨分区的数据对照本地实现；按聚合函数可分解性决定是否做分层聚合，均值必须传递和与计数，不能平均各分区均值。比较 driver 峰值、shuffle 字节、失败重跑后的键数。
- 服务：先区分 Registry 冷加载、按键读取、ODFV、响应编码，分别测预计算和批读；将缺失率、过期率、缓存年龄与尾延迟同时作为上线约束。

【待验证】上述建议没有修改生产逻辑，也没有实测收益。优先评审能改变用户可见结果的契约，再处理吞吐与内存；具体后续实验见 [TODO](TODO.md)。
