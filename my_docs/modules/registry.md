# Registry：从定义变更到可见快照

[导航](../README.md) · [远程访问](remote.md)

目录：[职责与入口](#职责与入口) · [写入和提交](#写入和提交) · [缓存和失效](#缓存和失效) · [版本与物化](#版本与物化) · [SQL 建表与迁移](#sql-建表与迁移) · [扩展与验证](#扩展与验证)

## 职责与入口

【源码确认】Registry 管理项目下的定义、版本及运行元数据。输入可以是一个 `Entity` 和项目名，读出是还原的 Python 对象或列表；物化的特征值由 Provider 搬运，Registry 在其成功返回后才登记时间区间。判断“写成功”时应分开看定义、基础设施与数据。`sdk/python/feast/infra/registry/registry.py:384-425`、`sdk/python/feast/feature_store.py:2922-2960`

【源码确认】`FeatureStore._create_registry()` 返回 `BaseRegistry` 的具体实现。`registry_type` 默认 `file`，SQL 选 `SqlRegistry`，远程选 `RemoteRegistry`。文件型 `Registry` 再按显式 `registry_store_type` 或 URI 选择存储；普通本地路径落到 `FileRegistryStore`，相对路径拼在仓库路径下。即使文件名以 `.db` 结尾，内容仍是整份 `RegistryProto`，不能据此当成 SQLite。`sdk/python/feast/feature_store.py:467-488`、`sdk/python/feast/repo_config.py:175-186`、`sdk/python/feast/infra/registry/registry.py:73-87`、`sdk/python/feast/infra/registry/registry.py:159-174`、`sdk/python/feast/infra/registry/registry.py:295-329`、`sdk/python/feast/infra/registry/file.py:13-28`

## 写入和提交

【源码确认】以 `FeatureStore.apply` 注册实体为例，调用顺序如下。图中 SQL 写入发生在 Provider 更新之前。`sdk/python/feast/feature_store.py:1773-1825`、`sdk/python/feast/feature_store.py:1924-1944`、`sdk/python/feast/infra/registry/sql.py:1073-1092`

```mermaid
sequenceDiagram
    participant F as FeatureStore
    participant R as Registry 接口
    participant D as 持久层
    participant P as Provider
    F->>R: apply_entity(entity, project, commit=False)
    alt 本地文件，项目已存在
        R->>R: 替换缓存中的实体
    else SQL
        R->>D: 按项目和名称查行并按需写入
    end
    F->>P: update_infra
    F->>R: commit()
    opt 文件型
        R->>D: 序列化整份 RegistryProto 并同步
    end
    opt sync 模式
        F->>R: refresh_registry()
    end
```

【源码确认】文件型初始化先造带 schema 版本的空快照，再读存储；文件不存在就提交初始快照。准备修改时若项目不存在，会重新读取，仍找不到就建项目并单独提交。随后按项目和名称替换实体，保留创建时间。`commit=False` 延迟的是本次实体落盘，并不保证之前没有写。`sdk/python/feast/infra/registry/registry.py:251-257`、`sdk/python/feast/infra/registry/registry.py:319-329`、`sdk/python/feast/infra/registry/registry.py:1582-1612`、`sdk/python/feast/infra/registry/registry.py:384-414`

【源码确认】本地提交给整份快照生成新 UUID、更新时间，直接以 `wb` 打开目标文件并写入、flush、fsync，随后记录文件修改时间。`teardown()` 则删除文件，已不存在时忽略错误。`sdk/python/feast/infra/registry/file.py:30-49`、`sdk/python/feast/infra/registry/registry.py:1549-1558`、`sdk/python/feast/infra/registry/registry.py:1575-1580`

【源码确认】SQL 的实体表以名称和项目为联合主键，完整定义存在二进制列。`_apply_object` 在写引擎事务内先查，未变化且冗余列一致可提前返回，否则更新或在保存点内插入；插入遇 `IntegrityError` 按并发已创建记录日志并跳过。普通点查经读引擎反序列化，不存在则抛相应领域异常。`commit()` 本身为空。`sdk/python/feast/infra/registry/sql.py:144-153`、`sdk/python/feast/infra/registry/sql.py:2393-2395`、`sdk/python/feast/infra/registry/sql.py:2426-2472`、`sdk/python/feast/infra/registry/sql.py:2495-2554`、`sdk/python/feast/infra/registry/sql.py:2611-2633`

【设计推断】因此批量 apply 不是跨后端事务。Provider 失败时，SQL 可能已写入部分对象；文件型可能还有未提交的内存修改。重试前应分别核对持久层和基础设施。直接覆盖文件也不具备临时文件原子替换的保证。`sdk/python/feast/feature_store.py:1924-1933`、`sdk/python/feast/infra/registry/file.py:41-49`、`sdk/python/feast/infra/registry/sql.py:2393-2395`

【源码确认】删除单个实体时，两种实现都以项目和名称为条件，找不到会抛 `EntityNotFoundException`。不要把 `teardown()` 当成释放连接：SQL 版本遍历对象表和版本历史表，对存在的表执行不带项目条件的删除，清理范围横跨项目；它既不删表，也没有把 `projects` 和 `feast_metadata` 列在清理集合里。`sdk/python/feast/infra/registry/registry.py:1356-1373`、`sdk/python/feast/infra/registry/sql.py:1269-1272`、`sdk/python/feast/infra/registry/sql.py:2592-2598`、`sdk/python/feast/infra/registry/sql.py:1025-1046`

## 缓存和失效

【源码确认】默认 `sync`、TTL 为 **600 秒**；零只关闭时间过期。文件型允许缓存时，有效且未检测到变化就无锁返回。仅本地 `sync` 比较文件修改时间是否**增大**；慢路径进入 `RLock` 再判断，禁用缓存的读取会重新加载并替换快照。装饰过的修改与提交复用同一把锁，防止刷新在单次修改中途换掉对象。它不是进程间锁，也不覆盖多次独立调用之间的空隙。`sdk/python/feast/repo_config.py:186-198`、`sdk/python/feast/infra/registry/registry.py:177-193`、`sdk/python/feast/infra/registry/registry.py:251-257`、`sdk/python/feast/infra/registry/registry.py:1614-1688`、`sdk/python/feast/infra/registry/registry.py:864-869`

【源码确认】SQL 继承 `CachingRegistry`。`none` 跳过初始全量加载，即使允许缓存仍直查；其他模式默认先构建整份快照。`sync` 过期时尝试非阻塞加锁，竞争失败者继续使用旧值；刷新异常只记调试日志。`thread` 先刷新，再以正 TTL 安排守护定时器。不要把这套定时器套用到直接继承 `BaseRegistry` 的文件型实现。`sdk/python/feast/infra/registry/caching_registry.py:31-55`、`sdk/python/feast/infra/registry/caching_registry.py:94-100`、`sdk/python/feast/infra/registry/caching_registry.py:525-583`、`sdk/python/feast/infra/registry/registry.py:196-203`

【源码确认】SQL 普通写和删除在事务结束后按 `sync` 刷新；全量重建逐项目、逐类取原始 proto，避免加载跨项目 UDF。读端若配置 `read_path` 则另建引擎。`FeatureStore.refresh_registry()` 还清理服务和名称索引缓存。更内层的查询装饰器用 proto **对象身份及版本号**判断失效，带标签的列表查询还区分项目、标签和附加参数。`sdk/python/feast/infra/registry/sql.py:479-488`、`sdk/python/feast/infra/registry/sql.py:2337-2391`、`sdk/python/feast/infra/registry/sql.py:2546-2554`、`sdk/python/feast/infra/registry/sql.py:2592-2609`、`sdk/python/feast/feature_store.py:701-724`、`sdk/python/feast/infra/registry/proto_registry_utils.py:32-115`

【设计推断】排查“刚写完仍是旧值”时，先用相同项目禁用缓存点查，再比较写库与读副本，最后检查服务缓存。绕过内存不等于绕过副本；大量项目下，逐对象同步刷新也可能放大查询成本。`sdk/python/feast/infra/registry/sql.py:2621-2629`、`sdk/python/feast/infra/registry/sql.py:2349-2389`

## 版本与物化

【源码确认】文件 UUID 不等于视图版本。文件型将视图类型、项目、编号和序列化定义写进历史；`latest` 新建从 v0 开始，已有视图未发生 schema/UDF 变化时只更新元数据。发生变化且 `no_promote` 时保存新快照并放回原活动定义。显式版本存在时可恢复，若同时改定义则可能抛 `FeatureViewPinConflict`；不存在则按指定编号创建。`sdk/python/feast/infra/registry/registry.py:794-845`、`sdk/python/feast/infra/registry/registry.py:861-926`、`sdk/python/feast/infra/registry/registry.py:952-1041`

【源码确认】SQL 历史另表，以视图名、项目和版本号为主键。已有视图发生版本变化时按最大编号加一，插入冲突最多尝试三次。**注意顺序**：`latest` 路径先调用 `_apply_object` 写活动行，再比较新旧定义；`no_promote` 的返回点在保存快照之后，仅跳过后续回写。`sdk/python/feast/infra/registry/sql.py:327-338`、`sdk/python/feast/infra/registry/sql.py:1437-1480`、`sdk/python/feast/infra/registry/sql.py:1497-1545`、`sdk/python/feast/infra/registry/sql.py:2231-2265`

【源码确认】两种后端都向视图追加物化区间并将相应状态置为 `AVAILABLE_ONLINE`；SQL 这一入口拒绝按需视图和标签视图。`keep_all` 保留全部，`coalesce` 合并相接或重叠区间，`max_count` 按结束时间取最近若干条，`max_age_days` 从**最大结束时间**倒推而非从今天倒推。各策略都保留增量游标。`sdk/python/feast/infra/registry/registry.py:1126-1201`、`sdk/python/feast/infra/registry/sql.py:2065-2102`、`sdk/python/feast/feature_view.py:615-635`、`sdk/python/feast/feature_view.py:62-121`

## SQL 建表与迁移

【源码确认】启动还可能改业务元数据。旧注册表中仅有项目元数据而缺少项目定义时，文件型把缺项补进内存快照，SQL 则从读端查出差集并调用 `apply_project`。开启 `purge_feast_metadata` 后，SQL 还会按这些项目删除旧元数据。因此，跳过建表不代表整个构造过程只读。`sdk/python/feast/infra/registry/registry.py:319-355`、`sdk/python/feast/infra/registry/sql.py:527-534`、`sdk/python/feast/infra/registry/sql.py:978-1023`

【源码确认】默认 `auto` 只在写端建缺表；PostgreSQL 用 advisory lock，MySQL/MariaDB 用最多等待 60 秒的命名锁，其他方言直接执行。`saved_datasets` 是专门迁移的例外：另加锁补目录列、索引并用标记控制回填。`verify` 对分离的读写端都检查表及目录列、索引，缺失报错；`skip` 不建表，但仍探测目录能力。已有表缺目录结构时，非严格模式可退回 proto 过滤。`sdk/python/feast/infra/registry/sql.py:389-394`、`sdk/python/feast/infra/registry/sql.py:489-516`、`sdk/python/feast/infra/registry/sql.py:537-600`、`sdk/python/feast/infra/registry/sql.py:719-759`、`sdk/python/feast/infra/registry/sql.py:808-888`

【源码确认】新增二进制定义列要用共享 `ProtoBytes`：MySQL/MariaDB 映射 `LONGBLOB`，其他方言沿用 `LargeBinary`。旧表的 64 KB `BLOB` 不会自动扩宽；启动检查发现后记 ERROR 而不拒绝启动，过大定义存在截断后无法解码的风险。`sdk/python/feast/infra/registry/sql.py:110-130`、`sdk/python/feast/infra/registry/sql.py:891-939`、`sdk/python/feast/infra/registry/sql.py:960-976`

## 扩展与验证

【设计推断】增加对象类型时同时覆盖直查、全量 `proto()` 和缓存查询，否则切换 `allow_cache` 可能改变结果。可参照已有测试，用临时文件模拟持锁、TTL 过期和外部改写，用 SQLite 验证删除后缓存不再返回实体。`sdk/python/feast/infra/registry/sql.py:2353-2372`、`sdk/python/tests/unit/infra/registry/test_file_registry.py:458-519`、`sdk/python/tests/unit/infra/registry/test_sql_registry.py:380-388`

【运行验证】同进程禁用缓存回读时，设置 `no_promote=True` 后文件活动定义未变，使用 SQLite 的 SQL 活动定义已包含新增字段。见[对照实验 B](../05-validation.md)与 `sdk/python/feast/infra/registry/sql.py:1450-1467`、`sdk/python/feast/infra/registry/sql.py:1528-1545`。

【待验证】另起进程检查历史版本内容、读副本滞后和多写者竞争；将同一契约测试扩展到 MySQL、PostgreSQL 及远程代理。
