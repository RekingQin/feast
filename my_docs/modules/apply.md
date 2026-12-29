[导航](../README.md)

# 从仓库声明到部署：plan、apply、版本切换与 teardown

【源码确认】`feast plan` 和 `feast apply` 都把仓库视为项目的期望状态。输入是仓库目录、`feature_store.yaml`、可导入的 Python 定义及注册表现状；前者输出定义和基础设施两类差异，后者还会修改注册表和后端资源。直接调用 `FeatureStore.apply` 则默认只处理传入对象。判断一次发布会不会删表，先看调用入口，再看 Provider 和在线存储组合。

目录索引：`sdk/python/feast/cli/` 处理参数，`sdk/python/feast/repo_operations.py` 负责仓库级编排，`sdk/python/feast/diff/` 计算差异，`sdk/python/feast/infra/` 下的 Provider、在线存储和注册表分别承担资源协调、建表与定义持久化。[模型与推断](model.md) 解释对象如何补齐字段。

```mermaid
flowchart TD
    C[Click 与 RepoConfig] --> R[导入仓库生成 RepoContents]
    R --> Q{命令}
    Q -->|plan| P[FeatureStore.plan]
    P --> O[打印或记录两类差异]
    Q -->|apply| A[提取新增、同名及待删除对象]
    A --> B{local 且 sqlite?}
    B -->|是| D[重新 plan 并调用 _apply_diffs]
    D --> I[InfraDiff.update]
    I --> M[应用定义差异并提交新 Infra]
    B -->|否| L[FeatureStore.apply: partial=False]
    S[SDK 直接 apply: 默认 partial=True] --> U[按对象写注册表并处理显式删除]
    L --> U
    U --> V[Provider.update_infra]
    V --> K[Registry.commit]
    C -->|teardown| T[检查项目保护并清理资源与记录]
```

## 1. 从 CLI 到可扩展的配置

【源码确认】入口 `feast.cli.cli:cli` 把 `-c` 对应的仓库和 `-f` 指定的 YAML 分别转成绝对路径；显式相对 `-f` 在进入仓库前解析。子命令先用 `cli_check_repo` 把仓库加入 `sys.path` 并检查文件存在，再加载配置。见 `pyproject.toml:247-249`、`sdk/python/feast/cli/cli.py:102-137`、`sdk/python/feast/cli/cli.py:281-297`、`sdk/python/feast/cli/cli.py:334-366`、`sdk/python/feast/repo_operations.py:599-605`。

【源码确认】`load_repo_config` 在 YAML 解析前展开环境变量，要求顶层是字符串键的映射；构造 `RepoConfig` 后设置 `repo_path`，Pydantic 校验失败包装为带路径的 `FeastConfigError`。缺配置或字典缺 `type` 时，在线默认 `sqlite`、离线默认 `dask`；显式 `online_store: null` 与省略不同。自定义存储用以 `OnlineStore` 或 `OfflineStore` 结尾的完整类路径，配置类在同模块追加 `Config`。见 `sdk/python/feast/repo_config.py:1013-1029`、`sdk/python/feast/repo_config.py:789-842`、`sdk/python/feast/repo_config.py:965-973`、`sdk/python/feast/repo_config.py:987-1000`。

【源码确认】`FeatureStore.provider` 首次访问时加载并缓存实例。`local`、`aws`、`gcp`、`azure` 都映射到 `PassthroughProvider`；未知短名报错，带点路径按最后一个点拆分，导入器检查类继承链中是否有名为 `Provider` 的类，再以配置实例化。扩展时须区分 `update_infra`、`teardown_infra` 与默认返回空 `Infra` 的 `plan_infra`。见 `sdk/python/feast/feature_store.py:502-510`、`sdk/python/feast/infra/provider.py:42-50`、`sdk/python/feast/infra/provider.py:570-585`、`sdk/python/feast/importer.py:24-47`、`sdk/python/feast/infra/provider.py:93-145`。

## 2. parse_repo 如何决定部署范围

【源码确认】仓库操作先切换工作目录。扫描器合并 `.feastignore` 与内置忽略项，递归收集 `.py`，排除 `__init__.py` 后排序。`parse_repo` 用 `importlib.import_module` 导入模块并枚举属性，按对象身份 `is` 去重：重复导入同一实例只算一次，独立构造的等值对象仍会收集。视图内嵌的源也会补收，末尾追加占位实体。见 `sdk/python/feast/repo_operations.py:95-128`、`sdk/python/feast/repo_operations.py:141-184`、`sdk/python/feast/repo_operations.py:200-247`。

【源码确认】无 `Project` 时从配置补建；单个项目必须与配置同名，不接受多个项目。仓库级 `apply_total` 还检查项目名，再进入 `apply_total_with_repo_instance`。机器可读输出另有前置限制：必须是 `local + sqlite` 且未开启自动基线，限制在导入仓库定义前检查。见 `sdk/python/feast/repo_operations.py:286-326`、`sdk/python/feast/repo_operations.py:543-582`。

【设计推断】导入会执行模块顶层代码，因此 `plan` 也可能触发仓库自定义的外部操作。把定义移入忽略目录后，若没有被其他可见模块重新导出，就可能从期望集合消失；发布前应检查删除项，尤其是重构文件布局时。

## 3. 读懂两份 diff

【源码确认】普通 `plan` 直接调用 `store.plan`，不经发布分支判断。`--skip-source-validation` 跳过外层对普通批视图批源的 Provider 校验；`--skip-feature-view-validation` 控制内部视图检查。两者都不会取消数据源重名检查和推断。视图跨类型按小写名查重，Push 源指向仓库外上游时发出警告。见 `sdk/python/feast/repo_operations.py:257-283`、`sdk/python/feast/feature_store.py:1479-1506`、`sdk/python/feast/feature_store.py:5380-5436`。

【源码确认】`RegistryDiff` 按对象类型和非空名称分组，仅出现在一侧的对象为新增或删除。同名只表示候选更新：先比较 Python 对象，再检查 proto 字段。通常比较 `spec`，数据源等直接比较消息；忽略 `project`，对 `online_config` 还检查字段是否存在。因此同名候选也可得到 `UNCHANGED`。见 `sdk/python/feast/diff/registry_diff.py:91-105`、`sdk/python/feast/diff/registry_diff.py:123-166`、`sdk/python/feast/diff/registry_diff.py:285-328`。

【源码确认】`FeatureStore.plan` 刷新注册表、清服务缓存，用**注册表记录的 Infra** 与 `provider.plan_infra` 根据期望 proto 生成的资源比较，返回两份 diff 和新 `Infra`。资源按类型与项目名前缀过滤。SQLite 规划时构造 `SqliteTable` 就会打开连接，可能创建数据库文件；这与执行建表 SQL 是两步。见 `sdk/python/feast/feature_store.py:1510-1527`、`sdk/python/feast/diff/infra_diff.py:112-151`、`sdk/python/feast/infra/online_stores/sqlite.py:499-524`、`sdk/python/feast/infra/online_stores/sqlite.py:1033-1037`、`sdk/python/feast/infra/online_stores/sqlite.py:963-971`。

## 4. apply 双路径与提交顺序

【源码确认】仓库级先提取增删改集合。只有配置字面满足 `provider == "local"` 且在线类型是 `sqlite` 才走差异路径，即使其他短名加载同一 Provider 也不例外。见 `sdk/python/feast/repo_operations.py:390-449`、`sdk/python/feast/feature_store.py:1159-1164`。

- **差异路径。** 现场重新规划，`_apply_diffs` 先执行资源变更。资源级 `UPDATE` 先拆旧再建新；SQLite 对应 `DROP TABLE`、建表及索引。然后以 `commit=False` 分发注册表差异，最后 `update_infra(..., commit=True)`。文件后端把整个缓存 proto 序列化写盘并 `fsync`。见 `sdk/python/feast/feature_store.py:1545-1577`、`sdk/python/feast/diff/infra_diff.py:39-66`、`sdk/python/feast/infra/online_stores/sqlite.py:1075-1101`、`sdk/python/feast/infra/registry/registry.py:370-376`、`sdk/python/feast/infra/registry/registry.py:1549-1558`、`sdk/python/feast/infra/registry/file.py:41-49`。
- **对象路径。** 仓库级传 `partial=False` 和删除清单；SDK 直接调用默认 `partial=True`，省略对象不等于删除。补齐源、校验和推断后，依次写项目、源、视图、实体、服务等，仅全量模式处理删除。随后 Provider 更新在线存储与批引擎，调用注册表提交；同步缓存模式再刷新。见 `sdk/python/feast/feature_store.py:1641-1645`、`sdk/python/feast/feature_store.py:1767-1835`、`sdk/python/feast/feature_store.py:1910-1944`、`sdk/python/feast/infra/passthrough_provider.py:255-287`。

【源码确认】以 `driver_stats` 改名为 `driver_daily` 为例，名称匹配会得到一个删除和一个新增，注册表执行器分别走 `delete_feature_view` 与 `apply_feature_view`。若只给原视图加一个特征，定义可以是更新，而对应 SQLite 资源的 proto 只有路径和表名；两者不变时不会因为特征列增加而触发表重建。底层表以实体键、特征名为联合主键，特征名是行里的值。见 `sdk/python/feast/diff/registry_diff.py:364-377`、`sdk/python/feast/diff/registry_diff.py:422-433`、`sdk/python/feast/infra/online_stores/sqlite.py:1046-1050`、`sdk/python/feast/infra/online_stores/sqlite.py:1075-1092`。

【设计推断】批量提交减少文件整包重写，但物理资源与定义没有共同回滚点。手工删表后，即使计划显示无变化，也应对照实际表与注册记录；资源操作成功而提交失败时，不能仅凭 CLI 退出状态判断两者一致。另一个成本在规划阶段：同名候选逐个扫描保留集合查旧对象，同类型对象大量重合时，匹配工作量可能随数量平方增长。定位慢计划时可将这一阶段与外部数据源探测分别计时。见 `sdk/python/feast/diff/registry_diff.py:322-328`。

## 5. 快照与 promote 的边界

【源码确认】文件注册表中，`latest` 新视图写入 `v0`；已有定义若不涉及版本变更就原地更新。普通视图比较字段、实体、实体列和上游视图，单改 TTL 不递增。结构变化时取历史最大号加一，`--no-promote` 保存新快照后放回旧活动定义。此分支不覆盖首次创建，也不阻止资源变更。见 `sdk/python/feast/feature_view.py:490-510`、`sdk/python/feast/infra/registry/registry.py:589-596`、`sdk/python/feast/infra/registry/registry.py:960-970`、`sdk/python/feast/infra/registry/registry.py:991-1041`。

【源码确认】用 `feast feature-views list-versions NAME` 查历史。要把暂存的 `v1` 切为活动版本，保持声明与当前活动定义一致，仅指定 `version="v1"` 再应用。已有快照会先检查冲突，再恢复目标定义；同时改结构可能抛 `FeatureViewPinConflict`。不存在的版本号会创建快照，不能当作存在性检查。见 `sdk/python/feast/cli/feature_views.py:207-227`、`sdk/python/feast/infra/registry/registry.py:861-926`、`sdk/python/tests/integration/registration/test_versioning.py:1290-1334`。

【源码确认】SQL 后端在判断 `no_promote` 前已经调用 `_apply_object`，变更对象可在独立事务更新主表；后续提前返回只跳过再次写入。现有示例使用文件注册表。见 `sdk/python/feast/infra/registry/sql.py:1437-1466`、`sdk/python/feast/infra/registry/sql.py:2495-2511`、`sdk/python/feast/infra/registry/sql.py:1528-1543`、`sdk/python/tests/integration/registration/test_versioning.py:25-31`。

【运行验证】直接调用 `apply_feature_view` 新增 `y` 并设置 `no_promote=True`，禁用读缓存后，文件 Registry 的活动定义没有 `y`，SQLite 支撑的 SqlRegistry 已有 `y`；各有两条版本记录。详见[对照实验](../05-validation.md)。不要把文件后端的暂存保证直接用于 SQL 发布。

## 6. teardown 与重建测试

【源码确认】`teardown` 从配置进入 `FeatureStore.teardown`。保护标签为字符串 `"true"` 时拒绝；检查中的 `ValueError` 外抛，其他异常被忽略。先算出应保留的资源，再拆除后端、写回剩余记录、删除项目，避免下次规划误以为表仍存在。SQLite 的整库清理会删除数据库文件，不能把注册表保留其他项目记录理解为共享数据库文件安全。见 `sdk/python/feast/cli/cli.py:389-400`、`sdk/python/feast/feature_store.py:1986-2058`、`sdk/python/feast/infra/online_stores/sqlite.py:552-574`。

【待验证】仓库收集从 `sdk/python/tests/unit/infra/scaffolding/test_repo_operations.py:180-198` 入手；重建从 `sdk/python/tests/unit/local_feast_tests/test_local_feature_store.py:1138-1155` 入手，分别核对解析出的对象集合、销毁后文件消失和再次应用后物理表恢复。
