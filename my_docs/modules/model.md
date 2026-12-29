[导航](../README.md)

# 从物理列到服务契约：Feast 的定义模型

【源码确认】模型层解决三个问题：按什么键找数据、哪些列是特征、调用方能选哪些列。输入是仓库里的 Python 对象、数据源列元信息和已有注册定义；输出是补齐字段的视图、可序列化的服务投影及其 protobuf。以 `driver_stats` 为例，表里的 `id`、实体名 `driver`、关联键 `driver_id` 和服务请求中的 `driver_stats:score` 各有用途。这里处理定义，不搬运司机的特征值。

目录索引：`sdk/python/feast/` 下的 `entity.py`、`field.py` 和 `data_source.py` 描述键、类型及外部表；`feature_view.py` 组合定义，`inference.py` 补齐缺口；`feature_view_projection.py` 与 `feature_service.py` 管理消费端选择。下图以普通批视图和文件注册表为例；发布流程见 [apply](apply.md)。

```mermaid
flowchart TD
    E[Entity 与 Field] --> V[FeatureView 构造与分列]
    D[DataSource] --> V
    V --> I[FeatureStore._make_inferences]
    I --> T{缺事件时间列名?}
    T -->|是| S[直接读取源的列类型]
    T -->|否| K{缺实体列或特征为空?}
    S --> K
    K -->|是| P[Provider 经 OfflineStore 取列并映射]
    K -->|否| F[FeatureService 解析引用并补齐投影]
    P --> F
    F --> R[Registry 写入服务 proto]
    R --> G[from_proto 恢复已选字段]
```

## 1. 构造时已经决定了什么

【源码确认】`Entity(name="driver", join_keys=["driver_id"])` 把业务名与列名分开。空列表或省略键时用实体名；同一实体给两个键会抛 `ValueError`。省略 `value_type` 会告警并置为 `UNKNOWN`。实体 proto 的 `spec` 保存单个 `join_key`、枚举值、描述等，`meta` 保存创建与更新时间，读回时再用单元素列表调用构造器。见 `sdk/python/feast/entity.py:82-108`、`sdk/python/feast/entity.py:163-213`。

【源码确认】视图保存的是实体**名称**列表。构造器按关联键把 schema 拆成 `entity_columns` 和 `features`；两个实体共用关联键、键字段类型与已知实体类型冲突，都会失败。源若声明 `{"id": "driver_id"}`，显式 schema 应写 `driver_id`，写 `id` 会触发映射冲突。`fv.join_keys` 取自已形成的实体列，`fv.schema` 则经集合合并，不能当作原始列顺序。见 `sdk/python/feast/feature_view.py:302-308`、`sdk/python/feast/feature_view.py:356-407`、`sdk/python/feast/feature_view.py:542-549`。

【源码确认】普通数据源直接成为 `batch_source`。Push、Kafka、Kinesis 另存为 `stream_source`，缺少配套批源就拒绝构造；若输入是上游视图或非空视图列表，则保留 `source_views`，要求 `sink_source` 作为本视图的批源。由此可区分计算依赖与结果读取位置。见 `sdk/python/feast/feature_view.py:311-354`。

## 2. 推断不是“把表里剩余的列都加上”

【源码确认】`FeatureStore._make_inferences` 先处理独立源及视图批源的时间列，再拼接注册表实体与本批实体，最后解析服务引用、补齐选择。推断函数原地修改对象，按实体名建字典时后出现的同名定义生效。即使只做 `plan`，传入对象也可能已变化。见 `sdk/python/feast/feature_store.py:1202-1243`、`sdk/python/feast/feature_store.py:1271-1288`、`sdk/python/feast/feature_store.py:1493-1510`、`sdk/python/feast/inference.py:138-158`。

1. **时间列。** `timestamp_field` 为空时按源类型选正则，直接调用源的 `get_table_column_names_and_types`。文件源匹配以 `timestamp` 开头的类型；若 `event_at` 和 `created_at` 均符合，不会按名字猜测。零个、多个候选或不支持的源均抛 `RegistryInferenceFailure`。请求源跳过，Push 源转向批源。见 `sdk/python/feast/inference.py:37-113`。
2. **实体列。** 先保留显式字段，再用已知实体类型补键；无实体视图用占位实体和字符串键。检查的是实体列数量是否少于关联键数量，补的是视图的 `Field`，并未把类型回写给 `Entity`。见 `sdk/python/feast/inference.py:149-204`。
3. **特征列。** 仅当 `features` 为空才推断普通特征。即便缺键触发读表，显式声明了 `score` 就不会顺便加入 `city`。实现先把需要排除的时间列反向映射回物理名，再用映射后的名字识别键；余下候选还会过滤以 `__` 开头的列。类型转换抛出的 `ValueError` 被包装为带列名的推断异常；普通视图推断后仍无特征也会失败。见 `sdk/python/feast/inference.py:24-34`、`sdk/python/feast/inference.py:190-213`、`sdk/python/feast/inference.py:237-287`。

【源码确认】特征推断经 `PassthroughProvider` 转给离线存储，基类实现再回到数据源。文件源解析仓库相对路径，Parquet 取 `ParquetDataset.schema`，Delta 取表 schema，返回列名与类型字符串的配对。见 `sdk/python/feast/infra/passthrough_provider.py:757-762`、`sdk/python/feast/infra/offline_stores/offline_store.py:662-674`、`sdk/python/feast/infra/offline_stores/file_source.py:207-266`。

【设计推断】缺时间列又缺特征时，两条调用链可能重复访问远端元数据。明确时间列、实体类型和目标特征可减少探测，也能防止新物理列自动进入服务；代价是表结构变更后要主动维护 schema。跳过推断不等于校验过真实表结构。

## 3. 投影与服务：什么时候确定列集合

【源码确认】`fv[["score"]]` 返回视图副本，修改的是副本的投影。已有字段时按请求顺序查找，缺列立即抛错；无字段时暂存 `desired_features`。`with_name` 改投影别名，`with_join_key_map` 将特征侧键映射到请求侧键，因此同一地点视图可以分别关联出发地和目的地。见 `sdk/python/feast/base_feature_view.py:141-160`、`sdk/python/feast/base_feature_view.py:215-226`、`sdk/python/feast/feature_view.py:570-603`。

【源码确认】服务构造器浅拷贝对象投影，把明确版本记入 `version_tag`；字符串先排队。解析 `driver_stats@v2:score` 必查注册表快照，无版本引用优先取本批视图，找不到才读注册表。列不存在会报错；仍有待解析字符串时禁止 `to_proto`。对象形式的延迟选列则先做子集断言，再按推断出的视图字段顺序筛选；缺依赖会抛 `FeatureViewMissingDuringFeatureServiceInference`。见 `sdk/python/feast/feature_service.py:115-190`、`sdk/python/feast/feature_service.py:210-264`、`sdk/python/feast/feature_service.py:491-498`。

## 4. 一次 proto 往返后还剩什么

【源码确认】`Field` 的枚举不足以表示完整结构。写入时复制标签，用内部键补存结构体 schema 或嵌套集合类型；读回时重建类型并移除内部键。向量距离度量的空串统一为 `None`，避免同一字段往返后比较不等。见 `sdk/python/feast/field.py:80-101`、`sdk/python/feast/field.py:126-197`。

【源码确认】以文件源为例，视图调用 `serialize_data_source`，先让源生成消息，再补上实现类的模块名与类名。文件源写入的是路径、格式选项、字段映射与时间列，读回时用这些参数重新构造 `FileSource`；Parquet 内容没有封进快照。因而即便能从注册表恢复视图，读取数据仍依赖外部文件和可用的存储连接。见 `sdk/python/feast/feature_view.py:664-676`、`sdk/python/feast/proto_utils.py:38-53`、`sdk/python/feast/infra/offline_stores/file_source.py:130-161`。

【源码确认】视图按名称记录递归访问状态，遇到尚未完成的同名节点即报环。上游只嵌入 `spec`，本视图的物化区间、当前版本号和状态放在 `meta`。读回分别恢复实体列和特征；实体数量不符会告警，默认投影重新生成。版本号为零时还要结合 `spec.version` 区分显式版本与未设置。见 `sdk/python/feast/feature_view.py:644-676`、`sdk/python/feast/feature_view.py:691-736`、`sdk/python/feast/feature_view.py:768-793`、`sdk/python/feast/feature_view.py:915-965`。

【源码确认】文件注册表写服务前调用 `prepare_for_apply`，按项目和名称替换旧记录，保留创建时间，按 `commit` 参数提交。服务读回从空 `features` 构造，再填充投影。持久化的是已选字段、别名、键映射和版本等，`desired_features` 读回为空，无法还原用户最初的选择表达式。见 `sdk/python/feast/infra/registry/registry.py:496-525`、`sdk/python/feast/feature_service.py:447-482`、`sdk/python/feast/feature_service.py:505-520`、`sdk/python/feast/feature_view_projection.py:59-110`。

【源码确认】回读服务和再次提交服务是两条不同的路径。`get_feature_service` 按项目和服务名查找记录，命中就反序列化，未命中抛 `FeatureServiceNotFoundException`。再次提交时，若反序列化的投影已有字段且类型均有效，可以直接复用；若仅有列名或空投影，就要回查视图。已指定的列按名字重新选择，空投影则使用完整视图，随后重新推断。排查“为什么某次提交多查了注册表”，应同时看投影字段是否为空、类型是否为 `Invalid`。见 `sdk/python/feast/infra/registry/registry.py:538-544`、`sdk/python/feast/infra/registry/proto_registry_utils.py:130-139`、`sdk/python/feast/feature_service.py:290-318`、`sdk/python/feast/feature_service.py:324-375`。

## 5. 扩展与回归入口

【源码确认】自定义源需实现专属 proto 转换、列枚举和类型映射；`CUSTOM_SOURCE` 依赖 `data_source_class_type` 定位类。公共包装层另处理时间戳和连接引用标签，直接调用子类内部序列化方法会绕过它。新增源若未接入时间类型判定，应显式提供时间列。见 `sdk/python/feast/data_source.py:336-412`、`sdk/python/feast/inference.py:51-76`。

【待验证】可从 `sdk/python/tests/unit/local_feast_tests/test_feature_service.py:45-88` 的临时 Parquet 仓库扩展：同时放入两个时间列、映射键 `id` 和额外列 `city`，分别检查歧义报错、显式选列和注册表回读。还有一个值得单测的细节：两个默认投影工厂都用 `created_timestamp_column` 填 `timestamp_field`，其对具体查询路径的影响需另查，见 `sdk/python/feast/feature_view_projection.py:113-149`。
