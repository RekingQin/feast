# 05｜可复现实验与证据边界

[导航](README.md) · [构建环境](04-engineering.md) · [流程与源码](02-workflows.md)

## 运行基线

【运行验证】Linux，Python 3.11.6，独立临时 venv，工作树 `9fecb8b0a`。用 `PYTHONPATH="$PWD/sdk/python"` 从当前源码加载，`feast.__file__` 指向本仓库 `sdk/python/feast/__init__.py`。设置 `FEAST_USAGE=False`、`IS_TEST=True`、禁写字节码，测试数据和数据库放临时目录。按 `pyproject.toml:18-50` 基础依赖另加测试所需 extras，不是锁定的 CI 环境。

【运行验证】主要包：pandas 2.3.3、pyarrow 27.0.0、Dask 2026.11.0、Pydantic 2.14.4、protobuf 7.37.1、SQLAlchemy 2.1.10、FastAPI 0.170.1、Starlette 1.11.2、httpx 0.29.0、pytest 9.2.0、Ibis 12.0.0、DuckDB 1.5.6、pymilvus 3.0.7、milvus-lite 3.2.2。使用本地 SDK 的 `FeatureStore(repo_path="sdk/python/feast/templates/local/feature_repo")` 还验证了[默认依赖组合](01-architecture.md)。

## A. 一个真实文件、一个实体、两次查询和一次失败

【运行验证】下面脚本可保存到仓库外的 `smoke.py`。在从根目录设置好 `PYTHONPATH` 的环境中执行。它只写临时目录，不调用 `teardown`。为可复现过期状态，要求运行时钟已晚于 2025-01-08 03:00 UTC。省略 Entity 的 `value_type` 在本版本有弃用警告，这里保留实测写法。

```python
from pathlib import Path
from tempfile import TemporaryDirectory
from datetime import datetime, timezone, timedelta
import asyncio
import pandas as pd
from feast import Entity, FeatureStore, FeatureView, Field, FileSource, PushSource
from feast.data_source import PushMode
from feast.types import Int64
from feast.protos.feast.serving.ServingService_pb2 import FieldStatus

with TemporaryDirectory() as tmp:
    root = Path(tmp)
    (root / "feature_store.yaml").write_text(
        "project: demo\nprovider: local\nregistry: registry.db\n"
        "online_store: {type: sqlite, path: online.db}\n"
        "entity_key_serialization_version: 3\n"
    )
    t = datetime(2025, 1, 1, tzinfo=timezone.utc)
    h = timedelta(hours=1)
    df = pd.DataFrame({"id": [1, 1, 1], "ts": [t, t, t+3*h],
                       "created": [t, t+2*h, t+3*h], "x": [4, 6, 8]})
    src = root / "events.parquet"
    df.to_parquet(src, index=False)
    e = Entity(name="account", join_keys=["id"])
    batch = FileSource(path=str(src), timestamp_field="ts", created_timestamp_column="created")
    push = PushSource(name="incoming", batch_source=batch)
    view = FeatureView(name="stats", entities=[e], ttl=7*24*h,
                       schema=[Field(name="x", dtype=Int64)], source=push)
    s = FeatureStore(repo_path=tmp)
    s.apply([e, view])
    sample = pd.DataFrame({"id": [1], "event_timestamp": [t+h]})
    hist = [s.get_historical_features(entity_df=sample.copy(), features=["stats:x"],
            filter_by_created_timestamp=cut).to_df().x.item() for cut in (False, True)]
    print("history", hist)
    assert hist == [6, 4]
    s.materialize(t-h, t+4*h)
    r = s.get_online_features(features=["stats:x"], entity_rows={"id":[1, 2, 1]})
    col = list(r.proto.metadata.feature_names.val).index("x")
    statuses = [FieldStatus.Name(x) for x in r.proto.results[col].statuses]
    print("online", r.to_dict(), statuses)
    assert r.to_dict()["x"] == [8, None, 8]
    assert statuses == ["OUTSIDE_MAX_AGE", "NOT_FOUND", "OUTSIDE_MAX_AGE"]
    assert s.get_feature_view("stats").most_recent_end_time == t+4*h
    def current() -> int:
        return s.get_online_features(features=["stats:x"], entity_rows=[{"id":1}]).to_dict()["x"][0]
    s.push("incoming", df.iloc[[0]].assign(x=9))
    assert current() == 8
    s.push("incoming", df.iloc[[2]].assign(x=10))
    assert current() == 10
    try:
        s.push("incoming", df.iloc[[2]].assign(x=11, extra=7), to=PushMode.ONLINE_AND_OFFLINE)
    except ValueError as exc:
        print("dual write", exc)
        assert "extra_unexpected_columns" in str(exc)
    else:
        raise AssertionError("missing failure")
    print("after failure", current(), pd.read_parquet(src).x.tolist())
    assert current() == 11 and pd.read_parquet(src).x.tolist() == [4, 6, 8]
    asyncio.run(s.close())
    print("OK")
```

【运行验证】脚本退出码 0，输出含 `history [6, 4.0]`、`after failure 11 [4, 6, 8]` 和 `OK`。对照下列实现解释结果：

- 样本时刻 01:00，更新版 6 在 02:00 才产生。默认排序选 6，增加创建时间约束选 4。`sdk/python/feast/infra/offline_stores/dask.py:402-447`。
- 物化读到最后事件 03:00 的 8，登记终点 04:00，缺键 2 和过期键 1 的状态不同。`sdk/python/feast/infra/registry/registry.py:1151-1169`、`sdk/python/feast/utils.py:1943-1968`。
- 旧事件 9 不覆盖，等时写 10 成功。再加多余列，在线更新成 11 后离线校验报错 `extra_unexpected_columns: ['extra']`。`sdk/python/feast/infra/online_stores/sqlite.py:343-360`、`sdk/python/feast/feature_store.py:3582-3600`、`sdk/python/feast/feature_store.py:4151-4166`。

## B. `no_promote` 的后端对照

【运行验证】使用独立文件与 SQLAlchemy SQLite，通过 Registry 接口直接调用两遍。首次注册 `driver_id,x`，再次新增 `y` 并暂存，不启用读副本。下面是可重跑的等价最小例，断言的是本次观察，**不是理想行为**。

```python
from datetime import timedelta
from tempfile import TemporaryDirectory
from feast import Entity, FeatureView, Field, ValueType
from feast.types import Int64
from feast.infra.registry.registry import Registry
from feast.infra.registry.sql import SqlRegistry, SqlRegistryConfig
from feast.repo_config import RegistryConfig

with TemporaryDirectory() as d:
    registries = [
        Registry("demo", RegistryConfig(path=f"{d}/file.pb"), None),
        SqlRegistry(SqlRegistryConfig(registry_type="sql", path=f"sqlite:///{d}/reg.db"), "demo", None),
    ]
    for reg in registries:
        e = Entity(name="driver_id", join_keys=["driver_id"], value_type=ValueType.INT64)
        for names in [["driver_id", "x"], ["driver_id", "x", "y"]]:
            v = FeatureView(name="stats", entities=[e], ttl=timedelta(days=1),
                            schema=[Field(name=n, dtype=Int64) for n in names])
            reg.apply_feature_view(v, "demo", commit=True, no_promote="y" in names)
        active = reg.get_feature_view("stats", "demo", allow_cache=False)
        assert len(reg.list_feature_view_versions("stats", "demo")) == 2
        assert ("y" in {f.name for f in active.schema}) == isinstance(reg, SqlRegistry)
        print(type(reg).__name__, [f.name for f in active.schema], active.current_version_number)
```

【运行验证】文件活动字段集合 `{driver_id,x}`，SQL 活动字段集合 `{driver_id,x,y}`，两者 `current_version_number` 都是 `None`。只查版本号或版本记录数量会漏掉差异。

【源码确认】文件实现保存快照后插回旧定义；SQL 先 `_apply_object` 更新活动行，保存版本后遇到 `no_promote` 返回，跳过的是第二次更新。对应 `sdk/python/feast/infra/registry/registry.py:1002-1020`、`sdk/python/feast/infra/registry/sql.py:1437-1466`、`sdk/python/feast/infra/registry/sql.py:2495-2511`、`sdk/python/feast/infra/registry/sql.py:1500-1544`。已有版本测试夹具是文件型：`sdk/python/tests/integration/registration/test_versioning.py:24-31`。其他 SQL 方言、完整 CLI 组合和并发发布仍待验证。

## C. 命令和 HTTP 层

【运行验证】另一临时目录中保存与 A 相同的 local、SQLite、键版本 3 配置，Registry 改为 `registry.pb`。创建单行 `src.parquet`（`id=1,x=8,ts=2025-01-01T03:00:00Z`）和 `sample_fv.py`，仅声明 `account` 与直接绑定该 FileSource 的 `stats`，TTL 七天。用 Click `CliRunner` 调用 `feast.cli.cli.cli`，`plan`、`apply`、`materialize 2025-01-01T00:00:00Z 2025-01-01T04:00:00Z` 均返回 0。

【运行验证】重新构建 `FeatureStore(repo_path=".")`，通过 `get_app(store, registry_ttl_sec=0)` 和 `app.router.lifespan_context(app)` 启停，使用 `httpx.ASGITransport` 发送 `GET /health` 与 `POST /get-online-features`，请求体 `{"features":["stats:x"],"entities":{"id":[1,2,1]}}`。两者均 200。响应列 `["id","x"]`，第二列值与状态同 A，事件时间分别为 03:00 UTC、Unix epoch、03:00 UTC。此处 epoch 是缺失位置的表示，不代表有一条 1970 年的业务记录。见 `sdk/python/feast/feature_server.py:687-709`、`sdk/python/feast/feature_server.py:738-788`、`sdk/python/feast/feature_server_utils.py:51-79`。

【待验证】这是进程内 ASGI，不涉及监听端口、TLS、反向代理、Gunicorn 多进程或认证提供方。没有对吞吐或 P99 做外推。

## D. 既有用例

【运行验证】从仓库根运行下列选择集；因未安装所有测试插件，禁用项目 `conftest` 和 `pytest.ini`，显式设置测试标志。这不是官方完整目标。最初缺 Ibis、GCS、boto3，补齐后最终结果 **42 passed，5 skipped，0 failed，12 warnings**。警告含 `Entity.value_type` 弃用与 Milvus 配置字段遮蔽。下列结果不重复计算单独试跑的 Milvus 用例。

```bash
export PYTHONPATH="$PWD/sdk/python" FEAST_USAGE=False IS_TEST=True PYTHONDONTWRITEBYTECODE=1
python -m pytest --noconftest -c /dev/null -p no:cacheprovider -q -rs \
  sdk/python/tests/unit/infra/offline_stores/test_filter_by_created_timestamp.py \
  sdk/python/tests/unit/test_repo_operations_validate_feast_project_name.py \
  sdk/python/tests/unit/test_online_tiling.py \
  sdk/python/tests/unit/test_online_tiling_serving.py \
  sdk/python/tests/unit/infra/online_store/test_milvus_online_store.py::test_online_read_requested_features \
  --tb=short
```

【运行验证】5 个跳过均来自 `sdk/python/tests/unit/infra/offline_stores/test_filter_by_created_timestamp.py:82-108` 的 `importorskip`，分别缺 `pyspark`、`trino`、`psycopg`、`clickhouse_connect`、`couchbase_columnar`。成功渲染 SQL 模板不等于在对应云仓库运行 SQL。覆盖样本还包括 `sdk/python/tests/unit/test_online_tiling_serving.py:256-284` 的同 hop 累加，以及 `sdk/python/tests/unit/infra/online_store/test_milvus_online_store.py:1915-1956` 的三种列选择。
