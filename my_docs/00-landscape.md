# 00｜从仓库到可执行程序

## 基线与问题

【运行验证】分析日 2026-12-29，分支 `feat/learning`，HEAD `9fecb8b0aa6866b78e7ab542c3690099609b300c`，提交主题 `fix: Return all features in Milvus online reads when none are requested`。写入文档前 `git status --short --branch` 仅有分支行。非浅克隆，本地 tag 数为 0，`git tag --points-at HEAD` 无输出，`git describe --tags --always --dirty` 返回 `9fecb8b0a`。这不能证明上游没有发布版本。当前目录的所有者触发 Git 检查，查询只对单次命令指定 `-c safe.directory=/data/ruiqinchen/feast`，未改全局设置。

【源码确认】项目是 Apache-2.0 的 Feast。Python 包版本动态生成，不能拿 UI 的版本号代替源码版本。见 `pyproject.toml:1-18`、`pyproject.toml:258-275`、`ui/package.json:1-10`。

【设计推断】假设要训练司机接单模型。对昨天 10:00 的样本，不能拿今天的最新接单率；对现在进来的请求，也不应每次扫描历史表。Feast 把“实体是谁、特征叫什么、时间列是什么、要哪些列”从两套查询中提取出来，让训练走时间点查询、服务走实体键查询。它管理的是模型的输入，不负责优化模型参数或分配 GPU。共享定义减少两套代码漂移，但不保证上游数据及时、历史可回溯或在线值与重算值相同。

【源码确认】可从仓库自带用例反向阅读：`sdk/python/feast/templates/local/feature_repo/test_workflow.py:11-81` 按注册、历史、物化、在线、Push、直接写和拆除组织；`sdk/python/feast/templates/local/feature_repo/test_workflow.py:84-112` 展示同一个实体表如何用样本时间或当前时间查询。脚本会执行 `teardown`，不要拿已有生产仓库演示。配置 `sdk/python/feast/templates/local/feature_repo/feature_store.yaml:1-12` 中 `data/registry.db` 与 `data/online_store.db` 是两个不同用途的文件，后者显式选用 SQLite，键版本 3，认证为 `no_auth`。

## 目录地图：发生问题时从哪里进入

【源码确认】以下均以仓库根为起点。

- `sdk/python/feast/`：库与控制命令同包。`pyproject.toml:247-256` 将 `feast` 指向 Click 的 `cli`，`feast-mcp` 另有入口。`sdk/python/feast/cli/cli.py:119-157` 设置目录、YAML、日志级别，`sdk/python/feast/cli/cli.py:700-718` 注册查询和服务命令。Python 用户可从 `sdk/python/feast/__init__.py:19-47` 直接导入领域对象。
- `feature_store.py` 是 SDK 协调者，`sdk/python/feast/feature_store.py:195-255` 决定配置并留空后端句柄；`sdk/python/feast/infra/passthrough_provider.py:171-243` 将存储和批引擎组装起来。找计算执行先看 `infra/compute_engines/`，找读写语义看 `infra/{offline_stores,online_stores}/`，找定义持久化看 `infra/registry/`。
- `protos/feast/`：跨语言契约源。`protos/feast/core/Registry.proto:40-62` 含视图、服务、数据源、权限、项目、版本历史及基础设施描述。`sdk/python/feast/protos/` 是生成物；修改协议不能只改生成文件。
- `go/`：独立服务。`go/main.go:48-91` 分 HTTP、HTTPS、gRPC，默认 HTTP 8080、指标端口 9090。`go.mod:1-12` 声明根模块 Go 1.26.10、云存储、Arrow 等依赖。
- `infra/feast-operator/`：另一个 Go 进程。`infra/feast-operator/cmd/main.go:65-120` 注册 v1alpha1/v1、按管理标签约束部分缓存、配置探活与选主。它和在线服务的启动参数、生命周期不同。
- `java/`：Maven 聚合 datatypes、serving、serving-client、coverage（`java/pom.xml:30-35`）。`ui/`：React、Elastic UI、protobufjs、react-query 的前端包（`ui/package.json:1-43`）。两者均非跑通本地 Python 例子的前提。
- `sdk/python/tests/`、`infra/scripts/`、`.github/workflows/` 分别定位测试用例、构建辅助脚本、自动化入口。`docs/` 为项目参考资料，`examples/` 与 `sdk/python/feast/templates/` 提供使用样例；分析以调用实现而非说明文字为依据。

## 构建、依赖与核验入口

【源码确认】`pyproject.toml:5-50` 要求 Python ≥3.11。Click/PyYAML/Pydantic 处理命令和配置，Protobuf 负责契约，NumPy/Pandas/Arrow/Dask 承接数据处理，SQLAlchemy 对接关系库，FastAPI、Uvicorn、Gunicorn 和 Prometheus 客户端覆盖服务与指标。可选后端依赖分组见 `pyproject.toml:53-98`、`pyproject.toml:156-205`。声明依赖不等于每个请求都会导入或调用它。

【源码确认】`Makefile:103-110` 用 uv 同步带哈希的依赖并可编辑安装；`Makefile:164-183` 区分生成、基准、单测；`Makefile:208-233` 的 CI/本地集成测试都显式排除部分场景；`Makefile:710-746` 区分多种镜像，`Makefile:887-918` 单独处理 Go 生成与测试。**本地集成目标不是全后端覆盖声明。**

【运行验证】初始 PATH 有 `python3` 3.11.6，无 `python`、`uv`、`go`、`node`、`mmdc`；系统解释器未发现 Feast、pytest、pyarrow。后续独立实验与这个初始状态分开记录。

返回 [知识库](README.md)。
