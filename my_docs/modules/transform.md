# 按需转换｜同一份 ODFV 在哪里执行？

[导航](../README.md) · [历史检索与 PIT](offline.md)

【源码确认】`OnDemandFeatureView`（ODFV）把输入依赖、输出字段和转换逻辑注册成可引用的视图。以 Python SDK 的用户函数（UDF）路径为例，`write_to_online_store` 决定在线读是现场计算还是取已写结果；它**不让历史检索改读在线表**。`transform_on_write` 则是一次同步写入的参数，两个开关作用不同。`sdk/python/feast/utils.py:789-832`、`sdk/python/feast/feature_store.py:2166-2195`、`sdk/python/feast/feature_store.py:3894-3951`

目录：[定义与依赖](#定义与依赖) · [注册与还原](#注册与还原) · [离线读](#离线读) · [在线读](#在线读) · [写入与物化](#写入与物化) · [扩展和测试](#扩展和测试)

```mermaid
flowchart TD
  A["装饰器 → OnDemandFeatureView"] --> B["apply：推断、校验、注册"]
  B --> H["历史检索：展开源投影"]
  H --> P["PIT 源列 + 样本请求列"]
  P --> T["RetrievalJob.to_arrow → transform_arrow"]
  B --> O{"在线读：write_to_online_store?"}
  O -->|否| R["读源值 + 请求列 → transform_dict 或 transform_arrow"]
  O -->|是| S["按键读已写结果"]
  B --> W["写模式：物化或显式写入"]
  W --> X["写入转换 → ingest_df → 在线表"]
  X --> S
```

## 定义与依赖

【源码确认】`on_demand_feature_view.py` 中的装饰器默认 `mode="pandas"`，取函数源码、调整 `__module__`，用函数名或指定名称构造视图。构造器将 `FeatureView` 转为投影，也直接接受 `FeatureViewProjection` 和 `RequestSource`。`input_schema` 会生成内部请求源，`get_request_data_schema()` 将请求字段汇总为名称到类型的映射。未给输入、实体键重复或非 Python 模式启用 `singleton` 会报错。`sdk/python/feast/on_demand_feature_view.py:1391-1417`、`sdk/python/feast/on_demand_feature_view.py:1449-1482`、`sdk/python/feast/on_demand_feature_view.py:233-320`、`sdk/python/feast/on_demand_feature_view.py:341-383`、`sdk/python/feast/on_demand_feature_view.py:921-942`

【源码确认】下例改写自单测，假设已有 `driver_stats`，并已导入 pandas 和 Feast 类型。司机 1、2 的基础转化率为 0.1、0.2，请求增量为 1、2，预期输出 1.1、2.2。`val_to_add` 由调用方提供；历史检索把它放进样本表，在线读取放进每行 `entity_rows`。`sdk/python/tests/unit/infra/offline_stores/test_odfv_input_columns.py:23-59`、`sdk/python/tests/unit/infra/offline_stores/test_odfv_input_columns.py:74-101`、`sdk/python/feast/utils.py:1807-1836`

```python
extra = RequestSource(name="request_source",
                      schema=[Field(name="val_to_add", dtype=Int64)])

@on_demand_feature_view(
    sources=[driver_stats, extra],
    schema=[Field(name="conv_rate_plus_val", dtype=Float64)],
)
def conv_rate_plus_val(inputs: pd.DataFrame) -> pd.DataFrame:
    return pd.DataFrame({
        "conv_rate_plus_val": inputs["conv_rate"] + inputs["val_to_add"]
    })
```

【源码确认】解析引用时，`_get_feature_views_to_use` 取出源视图并合并投影。`_group_feature_refs` 对读时 ODFV 遍历投影内**所有声明字段**，不是分析函数实际访问了哪些列。例中即使只用 `conv_rate`，完整视图里的 `acc_rate` 也可成为隐式输入。ODFV 对象本身不在构造器支持的源类型中；这里的分组代码只展开一层投影。`sdk/python/feast/utils.py:1551-1570`、`sdk/python/feast/utils.py:822-843`、`sdk/python/feast/on_demand_feature_view.py:351-366`、`sdk/python/tests/unit/infra/offline_stores/test_odfv_input_columns.py:104-125`

## 注册与还原

【源码确认】`FeatureStore.apply` 先做推断，再逐视图调 `registry.apply_feature_view`。普通 UDF 即使声明了输出，也会用合成输入做 `infer_features`，缺声明字段可抛 `SpecifiedFeaturesNotPresentError`。文件注册表先 `ensure_valid`，再将 ODFV proto 放入专属集合；只有写模式 ODFV 进入 `tables_to_keep`，更新基础设施后提交注册表。`sdk/python/feast/feature_store.py:1244-1261`、`sdk/python/feast/on_demand_feature_view.py:1196-1228`、`sdk/python/feast/feature_store.py:1790-1810`、`sdk/python/feast/infra/registry/registry.py:847-859`、`sdk/python/feast/infra/registry/registry.py:928-949`、`sdk/python/feast/feature_store.py:1915-1933`

【源码确认】`to_proto` 把时间、状态放在 meta，投影、请求源、字段、模式、写开关、singleton 和转换放在 spec。`transformation/` 下的 Python、pandas 实现沿用基类：同时保存 `dill.dumps(..., recurse=True)` 的 `body` 和源码 `body_text`；Substrait 单独保存执行计划与 Ibis 函数。`sdk/python/feast/on_demand_feature_view.py:595-658`、`sdk/python/feast/proto_utils.py:56-83`、`sdk/python/feast/transformation/base.py:92-101`、`sdk/python/feast/transformation/substrait_transformation.py:148-162`

【源码确认】`from_proto` 从特殊请求源恢复 `input_schema`，按转换分支和模式重建对象。现代 Python、pandas 分支经 `resolve_udf` 优先尝试源码，未成功再用可用的回退函数或 dill；空源码另走旧字段兼容分支。`skip_udf=True` 跳过转换对象加载，保留原始转换 proto 供再次序列化，不能拿这个对象直接算值。`sdk/python/feast/on_demand_feature_view.py:676-726`、`sdk/python/feast/on_demand_feature_view.py:757-762`、`sdk/python/feast/on_demand_feature_view.py:804-860`、`sdk/python/feast/transformation/pandas_transformation.py:148-160`、`sdk/python/feast/transformation/python_transformation.py:179-191`、`sdk/python/feast/transformation/udf_rehydrate.py:221-242`

## 离线读

【源码确认】`get_historical_features` 在深拷贝上关闭写开关以展开依赖，补齐给 Provider 的源引用。pandas 样本缺请求列会抛 `RequestDataNotFoundInEntityDfException`。Dask 建作业时另从注册表解析请求的 ODFV，支持按名称和版本去重；取值阶段 `RetrievalJob.to_arrow` 遍历作业中的视图，直接调用 `transform_arrow`，不再检查写开关。`sdk/python/feast/feature_store.py:2166-2226`、`sdk/python/feast/infra/offline_stores/dask.py:449-463`、`sdk/python/feast/utils.py:187-244`、`sdk/python/feast/infra/offline_stores/offline_store.py:233-260`

【源码确认】转换前补源字段的短名或 `源名__字段`。pandas 将 Arrow 转 DataFrame 后执行函数再转回，Python 批模式传列列表字典，Python singleton 逐行执行，空批按声明构造类型化空列。转换后删临时别名，按 `full_feature_names` 调整输出名；作业按请求元数据筛列、跳过索引列、追加结果，再移除未请求的依赖列。样本自带列在入口受保护。`sdk/python/feast/on_demand_feature_view.py:1018-1120`、`sdk/python/feast/transformation/pandas_transformation.py:92-99`、`sdk/python/feast/transformation/python_transformation.py:78-88`、`sdk/python/feast/infra/offline_stores/offline_store.py:241-268`、`sdk/python/feast/feature_store.py:2197-2213`

【设计推断】离线结果按位置追加，不按实体键重新连接。读时 UDF 应保持输入行数及顺序；即使行数不变，在函数里排序也可能使结果错配。多个源有同名列时宜缩窄投影，不能只依靠输出全名解决输入歧义。`sdk/python/feast/infra/offline_stores/offline_store.py:250-260`、`sdk/python/feast/on_demand_feature_view.py:1071-1089`

## 在线读

【源码确认】沿用上例，注册后若基础特征已经在线可读，可用下面的请求。前半段是视图名，冒号之后是输出字段名。启用全名后，结果键为 `conv_rate_plus_val__conv_rate_plus_val`，请求参数仍叫 `val_to_add`。`sdk/python/feast/utils.py:928-944`、`sdk/python/feast/utils.py:1807-1836`、`sdk/python/feast/on_demand_feature_view.py:1100-1120`

```python
result = store.get_online_features(
    features=["conv_rate_plus_val:conv_rate_plus_val"],
    entity_rows=[{"driver_id": 1, "val_to_add": 1}],
    full_feature_names=True,
).to_dict()
```

【源码确认】`FeatureStore.get_online_features` 经 `PassthroughProvider` 进入 `OnlineStore`。准备阶段把行转列，区分连接键与请求字段，缺请求值抛 `RequestDataNotFoundInEntityRowsException`。写模式视图作为直接读取目标，读模式才要求源特征和请求字段。`sdk/python/feast/feature_store.py:4235-4248`、`sdk/python/feast/infra/passthrough_provider.py:376-401`、`sdk/python/feast/infra/online_stores/online_store.py:274-302`、`sdk/python/feast/utils.py:789-832`、`sdk/python/feast/utils.py:1615-1642`、`sdk/python/feast/utils.py:1329-1337`

【源码确认】读回基础值后，`_augment_response_with_on_demand_transforms` 跳过写模式。Python、pandas 路径过滤其他视图的未声明输入，分别调用 `transform_dict`、`transform_arrow`；Substrait 自行按计划选列。Python singleton 对多实体逐行算再组列。命中的输出按 schema 编成 `FeatureVector`，状态填 `PRESENT`、时间填空 `Timestamp()`，不是源事件时间。最后从响应中删除多余列，返回 `OnlineResponse`。`sdk/python/feast/infra/online_stores/online_store.py:377-430`、`sdk/python/feast/utils.py:963-1054`、`sdk/python/feast/transformation/python_transformation.py:90-109`、`sdk/python/feast/transformation/substrait_transformation.py:90-103`、`sdk/python/feast/utils.py:1073-1121`、`sdk/python/feast/utils.py:1276-1298`

## 写入与物化

【源码确认】**显式写入。** `write_to_online_store` 接收互斥的 `df` 或 `inputs`。只有目标为 ODFV、定义启用写入且本次 `transform_on_write=True`，才调用 `_transform_on_demand_feature_view_df`。已有成品可显式传 `False`。异步写复用该准备函数，但接口未暴露同一开关。普通 `push` 按 PushSource 找普通、流式或标签视图，并不遍历下游 ODFV；推送后刷新的是 FeatureService 的预计算向量。`sdk/python/feast/feature_store.py:3651-3672`、`sdk/python/feast/feature_store.py:3894-3951`、`sdk/python/feast/feature_store.py:3988-4010`、`sdk/python/feast/feature_store.py:3284-3315`、`sdk/python/feast/feature_store.py:3530-3600`

【源码确认】**写入对齐。** 这里直接调 UDF，不走读时别名处理。pandas 把原输入列按索引赋回，可能覆盖同名输出。Python 批模式等行时补缺失输入列；变行时虽按键合并到 `transformed_df`，最后返回的却是 `pd.DataFrame(transformed_data)`。Python singleton 把等长列表展开为多行、标量重复；多行只补键和 schema 字段，列表长度不一抛错。该写助手不支持 Substrait。`sdk/python/feast/feature_store.py:3705-3756`、`sdk/python/feast/feature_store.py:3781-3812`、`sdk/python/feast/feature_store.py:5444-5458`

【源码确认】**物化。** 本地全量和增量入口对写模式单独调用 `_materialize_odfv`；增量按最大源 TTL 回推，没有正 TTL 则取 52 周。助手逐源拉最新值，拼接去重得到键和时间，按投影发起历史检索，再显式转换、调用同步写入。没有源投影、没有键、源时间列名不唯一或无数据都可能告警并跳过。`sdk/python/feast/feature_store.py:3083-3095`、`sdk/python/feast/feature_store.py:2835-2861`、`sdk/python/feast/feature_store.py:2513-2566`、`sdk/python/feast/feature_store.py:2572-2642`

【设计推断】物化末尾没有传 `transform_on_write=False`。若重新查得的目标仍为写模式，**同一批可能执行两次 UDF**。只依赖原列的纯函数可能得到相同结果，但副作用、随机值和额外计算不会自动消失。`sdk/python/feast/feature_store.py:2633-2642`、`sdk/python/feast/feature_store.py:3916-3951`

【源码确认】**落库与释放。** 空表或已选特征全空时同步写告警返回。正常路径经 `ingest_df` 转 Arrow，再按实体列组装键、特征 proto；ODFV 转换器为每个记录批用当前 UTC 同时填事件和创建时间。SQLite 按键和特征名更新，拒绝更早的事件；返回响应不删除持久值，整库 `teardown` 才会关闭连接并尝试删除数据库文件。`sdk/python/feast/feature_store.py:3969-3986`、`sdk/python/feast/infra/passthrough_provider.py:519-528`、`sdk/python/feast/infra/passthrough_provider.py:560-578`、`sdk/python/feast/utils.py:654-727`、`sdk/python/feast/infra/online_stores/sqlite.py:343-400`、`sdk/python/feast/infra/online_stores/sqlite.py:552-574`

## 扩展和测试

【源码确认】要观察转换耗时，视图上的 `track_metrics` 和全局在线特征指标都要打开。在线读在 UDF 完成后记录，写助手则放在 `finally` 中。聚合配置在在线读中走独立分支并 `continue`，不会接着运行普通 UDF，不能把两者理解为自动串联的两个步骤。`sdk/python/feast/utils.py:952-997`、`sdk/python/feast/utils.py:1056-1061`、`sdk/python/feast/feature_store.py:3690-3705`、`sdk/python/feast/feature_store.py:3757-3765`

【设计推断】随请求变化的参数适合读时算；可复用的稳定输入可预写，以刷新成本换取较少的在线转换。扩展模式需同步核对构造、proto 恢复、读写分派，不能只增加一个转换子类。`sdk/python/feast/on_demand_feature_view.py:368-383`、`sdk/python/feast/on_demand_feature_view.py:804-842`、`sdk/python/feast/utils.py:1025-1054`、`sdk/python/feast/feature_store.py:3705-3756`

【待验证】已有测试检查多实体 singleton、历史隐式列清理及读写混合结果。建议另用调用计数检查物化，用逆序输出检查错位，用变行批次检查键是否保留；本文未运行测试。`sdk/python/tests/unit/test_on_demand_python_transformation.py:281-338`、`sdk/python/tests/unit/infra/offline_stores/test_odfv_input_columns.py:85-136`、`sdk/python/tests/integration/materialization/test_universal_materialization.py:219-301`
