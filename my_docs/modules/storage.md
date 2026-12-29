# 在线存储：实体键、SQLite 与 Redis

[导航](../README.md) · [Python 在线检索](online.md)

## 模块定位与目录

【源码确认】`PassthroughProvider.online_store` 首次访问时按配置类所在模块、去掉 `Config` 的类名加载并缓存后端。计算引擎的 `write_rows_to_online_store` 依据追加写配置选择 `online_append` 或 `online_write_batch`，传入的每行是 `(EntityKeyProto, 特征名到 ValueProto 的映射, 事件时间, 可选创建时间)`，写方法不返回数据。`sdk/python/feast/infra/passthrough_provider.py:171-188`、`sdk/python/feast/infra/online_stores/helpers.py:16-22`、`sdk/python/feast/infra/compute_engines/utils.py:99-112`。

目录：[实体键兼容](#实体键兼容) · [SQLite 读写](#sqlite-读写) · [Redis 最新值](#redis-最新值) · [Redis 序列](#redis-序列) · [连接与删除](#连接与删除) · [扩展与测试](#扩展与测试)

【源码确认】普通读按输入键逐项返回 `(事件时间, 特征字典)`，序列读把每项换成事件列表。下图按数据实际落点区分三条路径，写入序列不会同时刷新最新值哈希。`sdk/python/feast/infra/online_stores/online_store.py:158-230`、`sdk/python/feast/infra/online_stores/sqlite.py:354-378`、`sdk/python/feast/infra/online_stores/redis.py:760-774`、`sdk/python/feast/infra/online_stores/redis.py:906-920`。

```mermaid
flowchart TD
    A[实体键与特征四元组] --> B[serialize_entity_key]
    B --> C[SQLite 视图表]
    C --> D[每特征条件 UPSERT]
    D --> E[分批 SELECT IN]
    B --> F[实体键字节拼项目名]
    F --> G[Redis 最新值 Hash]
    G --> H[按视图判时间后 HSET]
    H --> I[HMGET 取字段和时间]
    F --> J[加序列前缀的 ZSET]
    J --> K[ZADD 后按年龄和长度裁剪]
    K --> L[按分数范围分页]
    E --> M[每键一行]
    I --> M
    L --> N[每键一个事件列表]
```

## 实体键兼容

【源码确认】`RepoConfig.entity_key_serialization_version` 默认是 3。查找键不用实体 protobuf 的整包序列化；单键直接取值，复合键把键名和值配对后按键名排序。因而输入 `shop=7, city=3` 与 `city=3, shop=7` 编码相同，前提是键值对应、类型相同。`sdk/python/feast/repo_config.py:570-577`、`sdk/python/feast/infra/key_encoding_utils.py:131-172`。

【源码确认】v3 先写键数量，再写全部键名段，最后写全部值段。段头是小端 32 位类型码和字节长度，键名用 UTF-8；`serialize_entity_key_prefix` 只生成截至键名末尾的部分。值支持字符串、字节、两种整数、Unix 时间戳、UUID 和时间 UUID，未支持的类型报 `ValueError`。`sdk/python/feast/infra/key_encoding_utils.py:58-82`、`sdk/python/feast/infra/key_encoding_utils.py:174-198`、`sdk/python/feast/infra/key_encoding_utils.py:12-32`。

【源码确认】小于 3 会告警，编码仍执行，但没有键数量和键名长度；v0/v1 的 `INT64` 用四字节 `<l`，v2 起用八字节 `<q`。通用反解即使传旧版本，告警后仍按带数量和长度的格式解析，会检查段内剩余字节是否足够，但末尾没有核对键和值的数量。专用 `reserialize_entity_v2_key_to_v3` 固定一个键，按末尾 `4+4+8` 字节定位键名终点。`sdk/python/feast/infra/key_encoding_utils.py:19-26`、`sdk/python/feast/infra/key_encoding_utils.py:151-157`、`sdk/python/feast/infra/key_encoding_utils.py:201-276`、`sdk/python/feast/infra/key_encoding_utils.py:96-128`。

【设计推断】只改版本不会把旧数据搬到新键。SQLite 和 Redis 读取都只构造配置指定的一种键；迁移前应按键数与值宽度核对样本，不能把单键八字节用例推广到变长值或复合键。`sdk/python/feast/infra/online_stores/sqlite.py:417-437`、`sdk/python/feast/infra/online_stores/redis.py:1136-1146`、`sdk/python/tests/unit/infra/test_key_encoding_utils.py:174-194`。

## SQLite 读写

【源码确认】`SqliteOnlineStore` 默认使用 `data/online.db`，相对路径结合 `repo_path`。首次访问缓存连接，开启类型转换、注册 `iso_text_to_epoch`，设置 `check_same_thread=False`。`update` 创建 `项目_视图` 表和实体键索引；开启版本化时优先取投影版本，否则取当前版本，正版本追加 `_vN`。主键是 `(entity_key, feature_name)`。`sdk/python/feast/infra/online_stores/sqlite.py:224-272`、`sdk/python/feast/infra/online_stores/sqlite.py:963-972`、`sdk/python/feast/infra/online_stores/sqlite.py:477-497`、`sdk/python/feast/infra/online_stores/sqlite.py:1015-1016`、`sdk/python/feast/infra/online_stores/helpers.py:101-115`。

【源码确认】`online_write_batch` 在 `with conn` 中按实体编码一次，再按特征逐条执行参数化 UPSERT。保存原始值字节、文本、事件和创建时间，可选数值或向量列。冲突时仅当旧事件时间为空或新时间不早于旧时间才替换，不比较创建时间。旧版 ISO 文本经函数转秒，无法解析时返回空，可被新值替代。进度按输入实体行增加，不代表实际覆盖数。`sdk/python/feast/infra/online_stores/sqlite.py:330-403`、`sdk/python/feast/infra/online_stores/sqlite.py:105-126`。

【源码确认】写入先转无时区 UTC，最后注册的适配器取 `int(timestamp())`，丢弃亚秒。读取整数使用 `datetime.fromtimestamp`，旧文本走 ISO 解析；返回时有时区则转 UTC，否则直接附 UTC。相同存储秒允许覆盖，不能按微秒判断谁更新。`sdk/python/feast/utils.py:300-304`、`sdk/python/feast/infra/online_stores/sqlite.py:85-113`、`sdk/python/feast/infra/online_stores/sqlite.py:354-370`、`sdk/python/feast/infra/online_stores/sqlite.py:450-454`。

【源码确认】`online_read` 对键字节去重，按连接变量上限切批，执行 `WHERE entity_key IN (...) ORDER BY entity_key`，分组缓存后按原输入顺序反序列化，保留重复键，空命中返回 `(None, None)`。SQL 未使用 `requested_features`，而且每个字段都会重写 `res_ts`。`sdk/python/feast/infra/online_stores/sqlite.py:405-460`。

【设计推断】宽表只取一列也要解码其余字段。若同一实体分次更新不同字段，最终时间来自遍历的最后一项，查询没有按时间排序，不能视为最大时间；上层按此时间统一判定该行过期状态。`sdk/python/feast/infra/online_stores/sqlite.py:434-459`、`sdk/python/feast/utils.py:1950-1968`。

## Redis 最新值

【源码确认】Hash 键是实体键字节直接拼项目名 UTF-8；视图名不在键中。特征字段是 `视图:特征` 的四字节 Murmur3，时间字段是明文 `_ts:视图`。同项目、同实体键可共享 Hash，但各视图独立记录事件时间。`sdk/python/feast/infra/online_stores/helpers.py:25-35`、`sdk/python/feast/infra/online_stores/helpers.py:47-54`、`sdk/python/feast/infra/online_stores/redis.py:678-699`。

【源码确认】默认 `skip_dedup=False`。先批量 `HMGET` 旧时间，再比较旧时间与同批该键已入队的最新时间，取较大者；基准非零时跳过更早或相等的输入。通过后把时间和本行字段一起 `HSET`，配置了 `key_ttl_seconds` 再发整键 `EXPIRE`。异步实现也维护同批时间字典。开启跳过去重可省一次往返，但不再检查迟到写。`sdk/python/feast/infra/online_stores/redis.py:204-213`、`sdk/python/feast/infra/online_stores/redis.py:681-776`、`sdk/python/feast/infra/online_stores/redis.py:823-877`。

【设计推断】同批防乱序不等于并发原子更新。两个写者都读到时间 10，分别接受 12 和 11，若 11 最后写入就可能回退。只写部分字段还可能让未改字段共用新时间；刷新整键寿命也会影响同键其他视图。`sdk/python/feast/infra/online_stores/redis.py:710-735`、`sdk/python/feast/infra/online_stores/redis.py:751-774`。

【源码确认】同步普通读取默认用非事务 pipeline 执行 `HMGET`，可选 GLIDE 非原子批次；异步仍用 redis-py。解码先取出时间，未返回的特征也会生成空 `ValueProto`。若请求了特征而整个 Hash 缺失，结果字典仍可非空，默认时间为 Unix 纪元；这与 SQLite 缺行占位不同。`sdk/python/feast/infra/online_stores/redis.py:1179-1255`、`sdk/python/feast/infra/online_stores/redis.py:1389-1416`、`sdk/python/feast/infra/online_stores/sqlite.py:456-459`。

## Redis 序列

【源码确认】先看视图配置而非读请求的长度。`OnlineConfig` 默认最新值加覆盖写；序列模式必须配追加写，最新值模式不接受保留上限。长度上限须为正的有符号 32 位整数，时间上限须为正的整秒时长。二者都可省略，省略表示没有该维度的限制。`sdk/python/feast/online_config.py:23-45`、`sdk/python/feast/online_config.py:50-94`。

【源码确认】`online_append` 以 `seq:项目:版本化视图:` 加完整 Hash 键定位有序集合。分数是事件距纪元的微秒数，成员是大端有符号八字节微秒值加确定性序列化的 `MapProto`。每键按成员字节聚合，相同时间、相同值重放不增加成员；同一时间不同值可共存，创建时间不参与。`sdk/python/feast/infra/online_stores/redis.py:63-76`、`sdk/python/feast/infra/online_stores/redis.py:135-142`、`sdk/python/feast/infra/online_stores/redis.py:957-993`。

【源码确认】每键一次 `ZADD`，再按 `当前 UTC 时间 − max_age` 删除严格早于阈值的成员，按排名保留最新 `max_length` 个，最后可设整键寿命。同步和异步均非事务。年龄和长度限制控制集合内容，整键寿命控制物理删除，视图 TTL 只影响上层通用回填的状态。`sdk/python/feast/infra/online_stores/redis.py:906-955`、`sdk/python/feast/infra/online_stores/redis.py:977-983`、`sdk/python/feast/utils.py:1950-1968`。

【源码确认】`online_read_sequence` 校验模式、正数上限、非负偏移及方向。重新计算年龄下界，有长度限制时最多读 `min(limit, max_length-offset)`，非正即逐键返回空列表。降序用 `ZREVRANGEBYSCORE`，升序用 `ZRANGEBYSCORE`；解码从成员恢复微秒时间和指定字段。新增事件会移动偏移页，分页不是快照。`sdk/python/feast/infra/online_stores/redis.py:995-1036`、`sdk/python/feast/infra/online_stores/redis.py:1071-1134`。

## 连接与删除

【源码确认】redis-py 的同步和异步客户端各自按单机、集群或哨兵模式初始化。静态配置中，GLIDE 默认读主节点，其他读策略要求集群，按可用区选择还需声明客户端所在区；创建 GLIDE 配置时会拒绝哨兵。同步哈希读取可以切换客户端，但追加、序列分页和异步读仍经 redis-py。`sdk/python/feast/infra/online_stores/redis.py:178-195`、`sdk/python/feast/infra/online_stores/redis.py:215-235`、`sdk/python/feast/infra/online_stores/redis.py:285-290`、`sdk/python/feast/infra/online_stores/redis.py:597-647`、`sdk/python/feast/infra/online_stores/redis.py:906-912`、`sdk/python/feast/infra/online_stores/redis.py:1023-1036`。

【源码确认】`await FeatureStore.close()` 经 Provider 到 `OnlineStore.close()`。基类实现为空，本处两个后端未覆盖该钩子。SQLite 缓存连接，Redis 分别缓存同步、异步及可选 GLIDE 客户端；退出一次 pipeline 和关闭缓存客户端不是同一件事。`sdk/python/feast/feature_store.py:5353-5359`、`sdk/python/feast/infra/passthrough_provider.py:764-768`、`sdk/python/feast/infra/online_stores/online_store.py:1476-1480`、`sdk/python/feast/infra/online_stores/sqlite.py:264-272`、`sdk/python/feast/infra/online_stores/redis.py:597-661`。

【源码确认】`teardown` 是破坏性清理：SQLite 关闭并清空连接引用，然后删除整个库文件；Redis 按连接键组合扫描、校验项目归属后删除实体 Hash，另删各视图序列键，并显式关闭 GLIDE，未见此处关闭两个 redis-py 客户端。单视图 `delete_table` 则根据时间字段判断删整个 Hash 还是只删该视图字段。`sdk/python/feast/infra/online_stores/sqlite.py:552-574`、`sdk/python/feast/infra/online_stores/redis.py:398-437`、`sdk/python/feast/infra/online_stores/redis.py:477-512`、`sdk/python/feast/infra/online_stores/redis.py:544-567`。

## 扩展与测试

【源码确认】删除路径也值得单独验证。实体键扫描先转义模式特殊字符，再逐项跳过值段并核对剩余字节恰为当前项目名，避免只凭后缀判定。视图删除会收集匹配键，分批次取字段名和执行删除；`update` 只有开启 `full_scan_for_deletion` 才触发这条路径。`sdk/python/feast/infra/online_stores/redis.py:90-132`、`sdk/python/feast/infra/online_stores/redis.py:457-495`、`sdk/python/feast/infra/online_stores/redis.py:536-542`。

【设计推断】批量获取字段名省去每个实体单独等待一次响应的开销，但匹配键列表和字段名结果都会留在内存中。评估大项目下线视图的成本时，除了扫描时间，还要考虑匹配实体数及每个共享哈希的字段数。`sdk/python/feast/infra/online_stores/redis.py:461-495`。

【待验证】新后端应分开实现覆盖写和追加写，基类追加方法默认报错。可从 SQLite 等时覆盖、超变量上限分批、Redis 同批乱序与真实序列翻页用例入手，再补多写者竞争、跨时区重开库及客户端释放检查；本文仅静态核对。`sdk/python/feast/infra/online_stores/online_store.py:106-156`、`sdk/python/tests/unit/infra/online_store/test_sqlite_online_write.py:60-102`、`sdk/python/tests/unit/infra/online_store/test_sqlite_online_read.py:38-67`、`sdk/python/tests/unit/infra/online_store/test_redis.py:585-669`、`sdk/python/tests/integration/online_store/test_redis_sequence_cleanup.py:184-230`。
