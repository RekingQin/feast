# Python 在线检索：从实体行到 OnlineResponse

[导航](../README.md) · [在线存储实现](storage.md)

## 模块定位与目录

【源码确认】一次请求有两种顺序：调用方关心原始实体行序，存储层只需按本次收到的唯一键顺序返回。两者由 `OnlineStore` 和 `utils` 衔接。`FeatureStore` 是 SDK 入口，`PassthroughProvider` 转交整次请求；这个路径不是 SDK 逐行调用 `Provider.online_read`。`sdk/python/feast/feature_store.py:4235-4248`、`sdk/python/feast/infra/passthrough_provider.py:362-428`、`sdk/python/feast/infra/online_stores/online_store.py:551-590`。

目录：[请求与列化](#请求与列化) · [去重和回填](#去重和回填) · [分支与并发](#分支与并发) · [预计算](#预计算) · [序列](#序列) · [响应与释放](#响应与释放) · [扩展与测试](#扩展与测试)

【源码确认】下图按处理路径分支，不表示三个读取阶段并行。普通视图允许后端合批；预计算成功直接进入响应收尾，不满足启用条件才去读各类视图。`sdk/python/feast/infra/online_stores/online_store.py:322-430`。

```mermaid
flowchart TD
    A[FeatureStore] --> B[PassthroughProvider]
    B --> C[OnlineStore 列化和解析引用]
    C --> D{符合预计算条件且有视图}
    D -->|是| E[首视图去重后读向量]
    E -->|校验失败| X[RuntimeError]
    E -->|通过| H[按原行号填列]
    D -->|否| F[按视图选键去重]
    F --> G1[窗口分片合并或普通键补读]
    F --> G2[普通键读取或后端合批]
    F --> G3[序列分页]
    G1 --> H
    G2 --> H
    G3 --> H
    H --> I[按需变换和删列]
    I --> J[OnlineResponse]
```

## 请求与列化

【源码确认】`get_online_features` 和异步版接收 `视图:特征` 列表或 `FeatureService`；实体可以是字典行列表，也可以是列映射。默认返回短列名。长度为 0 或 1、偏移为 0 且降序时，转发助手省略三个序列参数，兼容旧扩展签名；任一条件改变就传全套。`sdk/python/feast/feature_store.py:4174-4215`、`sdk/python/feast/feature_store.py:4324-4336`、`sdk/python/feast/infra/provider.py:53-71`。

【源码确认】基类以首行键建空列，后续逐项追加。多出键立即报 `ValueError`；少键导致列长不等，稍后才报错。空行列表在访问首项时就会失败。列映射跳过转置，普通序列和 `RepeatedValue.val` 都会被复制为列表，再按实体类型转为 `ValueProto`。`sdk/python/feast/infra/online_stores/online_store.py:274-302`、`sdk/python/feast/utils.py:1787-1805`、`sdk/python/feast/utils.py:730-734`。

【源码确认】`_get_features` 拒绝空特征列表。服务引用未命中缓存时，按项目和服务名从注册表取定义，展开注册表版本的投影。调用方已解析的服务对象若与该版本不符会收到警告；仅有待解析字符串引用的对象跳过一致性检查。`sdk/python/feast/utils.py:1356-1405`。

【源码确认】`_get_online_request_context` 解析投影、版本、实体映射和按需视图（ODFV）依赖。短名模式拒绝同名特征，全名模式仍拒绝重复引用。已写入在线库的 ODFV 作为普通视图分组；现场计算的则把源特征加入读集。`sdk/python/feast/utils.py:1588-1648`、`sdk/python/feast/utils.py:737-843`。

【源码确认】解析缓存按服务名或引用元组、项目、全名开关索引；命中还要求注册表缓存有效且创建时间未变。每次复制特征列表和结果名集合，避免 Redis 追加的内部时间字段污染下次请求。`sdk/python/feast/utils.py:1683-1706`、`sdk/python/feast/utils.py:1742-1748`、`sdk/python/feast/utils.py:1777-1785`、`sdk/python/feast/infra/online_stores/redis.py:1154-1166`。

【源码确认】准备函数先识别请求数据，再识别连接键；旧实体名映射为连接键并告警，未知列跳过。缺必需请求数据会抛异常。连接键与请求数据先写入响应，状态为 `PRESENT`、时间戳为空；无实体视图随后补虚拟键，仅供查询。`sdk/python/feast/utils.py:1807-1853`、`sdk/python/feast/utils.py:1301-1337`。

## 去重和回填

【源码确认】`_get_table_entity_values` 通过当前投影的 `join_key_map` 选输入列，恢复存储端原键名。`_get_unique_entities` 检查缺键、空列，但只有没有任何可用值时才在该检查中抛 `KeyError`，不能当作完整复合键校验。它将列拉成带行号的元组，按值排序、分组，返回唯一实体、各组目标行号、原行数。`sdk/python/feast/utils.py:1169-1244`。

【源码确认】例如输入 `[3,1,3,2]`，排序后键为 `[1,2,3]`，目标位置分别是 `[1]、[3]、[0,2]`。每个唯一实体构造一个 `EntityKeyProto`。`online_read` 必须等长同序返回 `(事件时间, 特征字典)`；回填只按位置取结果，不再按实体键核对。若分数是键的十倍，输出就是 `[30,10,30,20]`。`sdk/python/feast/utils.py:1856-1896`、`sdk/python/feast/utils.py:1937-1968`、`sdk/python/tests/unit/test_precomputed_feature_vectors.py:623-659`。

【设计推断】单视图固定键宽时，排序最坏约需 `O(N log N)`，底层只查 `U` 个唯一键，但 `F` 个特征仍要为 `N` 行分配值和状态。重复率高能省后端查询，不能按 `U×F` 估算最终内存。`sdk/python/feast/utils.py:1220-1244`、`sdk/python/feast/utils.py:1937-1968`。

## 分支与并发

【源码确认】先检查后端是否支持版本标签，再分最新与序列。最新视图中，窗口分片视图先合并各时间片；有缺失时对整组唯一键普通补读，只替换缺失位置。其余同步路径逐视图调用 `online_read`，SQLite 最终发参数化 `IN` 查询。`sdk/python/feast/infra/online_stores/online_store.py:434-446`、`sdk/python/feast/infra/online_stores/online_store.py:520-590`、`sdk/python/feast/infra/online_stores/sqlite.py:427-459`。

【源码确认】异步入口依次等待分片、普通、序列三个阶段。通用实现各自在阶段内用 `asyncio.gather` 并发查视图，收齐后按分组顺序修改同一响应。普通异步接口默认抛 `NotImplementedError`；预计算异步读取默认交给执行器。Redis 覆盖普通读，将多个视图的 `HMGET` 合在一个批次里，按各自键数切回结果。`sdk/python/feast/infra/online_stores/online_store.py:964-997`、`sdk/python/feast/infra/online_stores/online_store.py:631-702`、`sdk/python/feast/infra/online_stores/online_store.py:813-855`、`sdk/python/feast/infra/online_stores/online_store.py:233-256`、`sdk/python/feast/infra/online_stores/redis.py:1257-1387`。

## 预计算

【源码确认】预计算向量也走存储接口。默认写法临时构造只有一个字节字段的合成视图，把整条向量的序列化结果放进 `bytes_val`，写入时间取当前时间。读端按预期列名组装响应，忽略 Redis 内部字段。由此要区分存储行写入时间、各源视图事件时间和向量的生成时间。`sdk/python/feast/infra/online_stores/online_store.py:1255-1286`、`sdk/python/feast/infra/online_stores/online_store.py:1052-1063`、`sdk/python/feast/infra/online_stores/online_store.py:1204-1226`。

【源码确认】传入开启 `precompute_online` 的服务、无请求的 ODFV、无序列视图且分组非空时，用首个视图的去重键读取合成视图 `__precomputed__服务名` 的 `vector` 字节列。默认读取捕获底层 `online_read` 异常并返回整批 `None`。`sdk/python/feast/infra/online_stores/online_store.py:322-355`、`sdk/python/feast/infra/online_stores/online_store.py:1288-1334`。

【源码确认】缺向量、无名向量指纹不符、列集合不符或后续实体列序不一致都会返回失败；首份列序与请求不同可重排。尽管辅助函数注释提到回退，同步和异步调用方实际都抛 `RuntimeError`。成功时按各视图事件时间判过期，缺对应时间不标过期；响应时间列填的是向量生成时间 `precomputed_at`。`sdk/python/feast/infra/online_stores/online_store.py:1078-1099`、`sdk/python/feast/infra/online_stores/online_store.py:1137-1191`、`sdk/python/feast/infra/online_stores/online_store.py:1204-1253`、`sdk/python/feast/infra/online_stores/online_store.py:356-364`、`sdk/python/feast/infra/online_stores/online_store.py:956-964`。

## 序列

【源码确认】负长度、负偏移或非 `asc/desc` 顺序均非法。有普通视图却无序列视图且长度大于 1 时抛 `SequenceReadNotSupported`；混查时普通列仍是标量。序列视图始终调用 `online_read_sequence`，长度 0 或 1 取偏移处一个事件，Redis 按分数范围分页。`sdk/python/feast/infra/online_stores/online_store.py:706-778`、`sdk/python/feast/infra/online_stores/redis.py:1071-1106`。

【源码确认】长度大于 1 时，每个特征生成 `list_val` 和相邻的 `__timestamps` 列，逐事件时间截到整秒。单个事件缺字段在列表内占空值；整页无事件才按缺行处理。回填沿用通用逻辑，用页内首事件时间判整列状态，并非逐事件判定，升降序会改变用于判断的时间。`sdk/python/feast/utils.py:2016-2068`、`sdk/python/feast/utils.py:1950-1968`。

## 响应与释放

【源码确认】响应是按列组织的：元数据第 `i` 个名字对应第 `i` 个特征向量，向量中的值、状态和事件时间再按实体行号对齐。打开版本元数据开关时，普通回填按别名或原视图名去重，写的是视图的当前版本号，取不到用零。不要把它和全名列里的请求版本标签混为一谈。`sdk/python/feast/utils.py:1625-1638`、`sdk/python/feast/utils.py:1900-1917`、`sdk/python/feast/utils.py:1984-1991`。

【源码确认】`_populate_response_from_feature_data` 先填空值和 `NOT_FOUND`。后端字典中出现的特征才写值；若正的整秒 TTL 被严格超过，状态为 `OUTSIDE_MAX_AGE`，否则为 `PRESENT`。过期值仍返回。Redis 对缺字段也可能构造空 `ValueProto`，所以 `None` 不等价于 `NOT_FOUND`。`sdk/python/feast/utils.py:1918-1968`、`sdk/python/feast/infra/online_stores/redis.py:1395-1416`、`sdk/python/feast/type_map.py:173-176`。

【源码确认】按需变换可走字典或 Arrow，选出的输出列写入 `PRESENT` 和空时间戳。收尾逆序删除临时列与对应结果，`OnlineResponse` 持有剩余 proto 并剔除虚拟键。按 `proto.metadata.feature_names.val` 定位 `proto.results[i].statuses`；`to_dict()` 只解码值，可选 `__ts` 整秒列，重名时报错。`sdk/python/feast/utils.py:1025-1050`、`sdk/python/feast/utils.py:1109-1119`、`sdk/python/feast/utils.py:1289-1298`、`sdk/python/feast/infra/online_stores/online_store.py:404-430`、`sdk/python/feast/online_response.py:79-125`。

【源码确认】导出时，`to_df()` 从字典建表。`to_arrow()` 对全空且类型已知的列构造对应类型的空值数组，避免批次之间列类型漂移。按需变换内部调用的 `_to_arrow()` 默认不做这一步，以免经过 pandas 时把空值改成浮点或时间类型的缺失标记。`sdk/python/feast/online_response.py:128-165`、`sdk/python/feast/utils.py:1036-1049`。

【设计推断】请求结束后，去重索引、临时读结果在无引用后可回收；调用方保留响应就仍持有 proto。解析缓存和后端客户端的寿命另算，`await store.close()` 委托给后端，基类钩子为空。`sdk/python/feast/infra/online_stores/online_store.py:568-590`、`sdk/python/feast/online_response.py:79-86`、`sdk/python/feast/feature_store.py:5353-5359`、`sdk/python/feast/infra/passthrough_provider.py:764-768`、`sdk/python/feast/infra/online_stores/online_store.py:1476-1480`。

## 扩展与测试

【源码确认】排查“有值却过期”时，可对照单测的三行输入：有效期一小时，十分钟前的值正常，两小时前的值保留但标过期，缺时间且有值的行仍标正常。另有缓存测试分别改变注册表创建时间和有效期，验证两种情况都重新解析；这里的缓存有效期不参与特征过期判定。`sdk/python/tests/unit/test_utils.py:288-315`、`sdk/python/tests/unit/test_feature_resolution_cache.py:74-101`、`sdk/python/feast/utils.py:1924-1928`。

【待验证】新后端先验证普通读等长同序和序列空页，再覆盖重复键、同步异步一致性、缺向量及混查。可沿用预计算测试和模拟序列读的用例；后者替换了 SQLite 方法，不能证明 SQLite 原生支持序列。本文仅静态核对。`sdk/python/feast/infra/online_stores/online_store.py:158-230`、`sdk/python/tests/unit/test_precomputed_feature_vectors.py:584-659`、`sdk/python/tests/unit/test_online_config_apply.py:183-227`。
