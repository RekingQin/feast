# 04｜开发、构建、排障与交付

[导航](README.md) · [实验证据](05-validation.md) · [性能诊断](03-consistency-performance.md)

## 从干净检出开始

【源码确认】开发目标从 `python --version` 取主次版本，根 Makefile 导出 `UV_NO_SYNC=1`。安装时 `uv pip sync` 会把环境同步到指定依赖集；dev 目标还安装预提交钩子；minimal 用不同依赖文件，不等价于完整测试环境；CI 目标另指定 CPU torch 源与构建约束。`Makefile:24-45`、`Makefile:103-130`。在**可写的独立开发检出**上可按下列方式走 CI 风格的安装路径，命令是建议，非本次测试日志：

```bash
uv venv --python 3.11 .venv
source .venv/bin/activate
python --version
make install-python-dependencies-ci
python -c 'import feast; print(feast.__file__)'
make test-python-unit pattern=filter_by_created_timestamp PYTEST_UNIT_WORKERS=2
```

【设计推断】先检查 Python 路径和对应 `sdk/python/requirements/py3.11-ci-requirements.txt`，避免 shell 指向另一个解释器。没有仓库 tag 时区分源码 SHA、安装分发版本、镜像版本。运行 `feast version` 查询的是安装元数据（`sdk/python/feast/cli/cli.py:167-174`）；只设置 `PYTHONPATH` 的实验不保证该命令能报告版本。

【源码确认】定点检查可用 `uv run --no-sync ruff check sdk/python/feast/feature_store.py`、`uv run --no-sync ruff format --check sdk/python/feast/feature_store.py`，进入 `sdk/python` 后执行 `mypy feast/feature_store.py`。`make lint-python` 涵盖 SDK 与测试的 Ruff 检查和 SDK mypy，`make format-python` 会改文件，见 `Makefile:67-78`。

## 配置管理与运行命令

【源码确认】以 `sdk/python/feast/templates/local/feature_repo/feature_store.yaml:1-12` 为底稿。仓库目录装 Python 声明和 YAML；数据集、Registry、在线库是三个不同位置。YAML 加载前展开环境变量，显式 `-f` 路径根据调用目录解析；省略在线存储与显式 null 含义不同。`sdk/python/feast/cli/cli.py:119-137`、`sdk/python/feast/repo_config.py:781-842`、`sdk/python/feast/repo_config.py:1013-1029`。

【设计推断】在已准备好数据源的**隔离特征仓库**中运行，替换路径、视图和 UTC 窗口。`plan` 输出包含 `Created` 一类差异文本，不能以这段文字证明表已建好。先检查删除项、目录和项目，再决定是否运行下面的写操作。

```bash
feast -c "$FEATURE_REPO" --log-level DEBUG plan
feast -c "$FEATURE_REPO" apply
feast -c "$FEATURE_REPO" materialize 2025-01-01T00:00:00Z 2025-01-01T04:00:00Z -v stats
feast -c "$FEATURE_REPO" serve --host 127.0.0.1 --port 6566 --metrics
```

【源码确认】对照 `sdk/python/feast/cli/cli.py:324-366`、`sdk/python/feast/cli/cli.py:417-517`、`sdk/python/feast/cli/serve.py:88-171`。本地模板配置了 `no_auth`，不能直接当生产配置。`serve` 的 HTTP 与 `serve_registry`、`serve_offline` 的协议及权限入口分开看：[Python 服务](modules/server.md)、[远程边界](modules/remote.md)。

## 测试与 CI：改了什么，就验证哪项契约

【源码确认】根 `Makefile:167-183`、`Makefile:194-233` 给出 pytest 入口，`sdk/python/pytest.ini:1-29` 规定异步、标记、超时和告警策略。以下为源码中的验证路径，不代表本机跑过它们。

- 改领域对象或解析器：先 `make test-python-smoke`，再 `make test-python-unit pattern=feature_view`，最后核对版本化注册。`pattern` 在该目标传给 pytest `-k`，不是精确 node id；指定单例应直接用 `python -m pytest 文件::用例`。
- 改在线或历史检索：以最小用例固定顺序、重复键、等时、TTL 下界、列映射；再跑 `make test-python-integration-local`。它打开本地及容器标志，排除部分注册、Ray 和远程授权场景。CI 另装 Hadoop。`Makefile:224-233`、`.github/workflows/pr_local_integration_tests.yml:41-64`。
- 改注册、远程权限或计算引擎：分别看 `.github/workflows/pr_registration_integration_tests.yml:18-40`、`.github/workflows/pr_remote_rbac_integration_tests.yml:41-51`、`.github/workflows/pr_ray_integration_tests.yml:15-35`。Ray 套件使用 Pixi `ray-tests`，还受 PR 标签与目标仓库条件控制。
- 改 Operator：`make -C infra/feast-operator test` 与 `bundle` 需要检查生成清单是否同步，见 `.github/workflows/operator_pr.yml:10-32`。Operator 与仓库根是两个 Go module，当前均声明 Go 1.26.10（`go.mod:1-4`、`infra/feast-operator/go.mod:1-4`）。

【源码确认】`.github/workflows/unit_tests.yml:3-28`、`.github/workflows/unit_tests.yml:49-87` 在 PR 与 master push 过滤特定目录，Ubuntu 跑 3.11/3.12/3.13 矩阵，3.12 上传覆盖率。工作流解释了为何安装后不再自动解依赖：生成的 gRPC 模块与 Protobuf runtime 可能不兼容。这里给出的是工作流定义，不是远端 CI 成绩。

## 协议与镜像

【源码确认】`.proto` 变动后 `make protos` 只依赖 Python 生成和协议文档。`BuildPythonProtosCommand` 对五个目录运行 `grpc_tools.protoc`，输出 Python、gRPC 和 mypy 文件，再改写导入前缀。Go 另用 `make compile-protos-go`；`make build-go` 产出 `feast` 可执行文件，`make test-go` 还需要 Python 环境、CGO 和本地安装。见 `Makefile:63-65`、`infra/scripts/generate_protos.py:9-78`、`Makefile:887-915`。根 `feast` 二进制与 Python 控制台脚本同名，运行前应明确 `./feast` 或虚拟环境路径。

【源码确认】镜像选择会改变被测代码：

- `make build-feature-server-docker` 的上下文是 multicloud 子目录，Dockerfile 安装 `requirements.txt` 中的 **`feast[minimal] == 0.69.0`**，不是将当前工作树编进去。见 `Makefile:718-722`、`sdk/python/feast/infra/feature_servers/multicloud/Dockerfile:1-13`、`sdk/python/feast/infra/feature_servers/multicloud/requirements.txt:1-2`。
- `make build-feature-server-dev` 以仓库根为上下文，开发 Dockerfile 构建 UI，复制 `.git`、定义和 `sdk/python`，在 Python 3.12 环境可编辑安装。见 `Makefile:789-797`、`sdk/python/feast/infra/feature_servers/multicloud/Dockerfile.dev:1-35`。
- 聚合目标 `build-docker` 包含特征、转换、Java 服务和 Operator；Go 与 MCP 有独立目标，MCP 还依赖已有基础镜像。见 `Makefile:710-710`、`Makefile:764-785`。集群端从 [Operator](modules/operator.md) 检查镜像、配置、CronJob 与状态。

【源码确认】`.github/workflows/release.yml:54-82`、`.github/workflows/release.yml:109-134` 做版本预演与部分产物检查；`.github/workflows/publish.yml:3-37`、`.github/workflows/publish.yml:42-73` 允许版本标签等触发发布，镜像、Helm、UI 工作依赖 Python SDK 发布。维护时应核对同一组产物的实际版本，而非只比 Git 分支名。

## 排障顺序

【设计推断】尽量先读后写，每一步保留一条可复现输入。

1. **导入报错**：记录解释器、`feast.__file__` 和 `python -m pip check`，核对生成代码与运行时；先用相同 Python 次版本的 CI 集合复现。
2. **定义找不到**：在 `parse_repo`、`FeatureStore._create_registry`、`_get_registry_proto` 分别看对象是否收集、实际 project 与 URI、是否命中旧快照。若 `plan` 空而表缺失，核对 Registry 的 Infra 和真实表。
3. **值为空或不对**：用同一实体检查源事件、创建时间、窗口、键类型与序列化版本；再对照响应的 `metadata.feature_names`、`statuses`、`event_timestamps`。HTTP 非有限浮点会转为字符串，字节走 base64，见 `sdk/python/feast/feature_server_utils.py:36-87`。
4. **写成功但数据不一致**：分别读取最新在线值、批源行和物化区间。遇到双写中断先确认哪边成功；遇到服务返回 202 继续检查后台状态。不要把重启、重放或 `teardown` 作为第一步。
