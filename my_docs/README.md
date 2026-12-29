# Feast 源码知识库

基线：`feat/learning` · `9fecb8b0aa6866b78e7ab542c3690099609b300c` · 2026-12-29 · 本地无 Tag。详见[版本、环境与目录](00-landscape.md)。这套文档独立于项目官网，可整目录移动；正文源码定位均相对于 **Feast 仓库根目录**。

## 先记住一个边界

【设计推断】Feast 让模型在训练和服务时引用同一组特征，但**定义已发布、历史样本可见、线上已有最新值**是三个不同事实。排查时先确定自己在问哪一个。

【源码确认】`FeatureStore` 根据配置获得 Registry 和 Provider，前者保存定义与进度，后者把检索和物化交给存储与计算引擎。历史路径构造作业；普通在线路径将实体去重后按位置还原值、时间和状态。见 `sdk/python/feast/feature_store.py:451-510`、`sdk/python/feast/infra/passthrough_provider.py:376-401`、`sdk/python/feast/infra/passthrough_provider.py:605-667`、`sdk/python/feast/utils.py:1937-1968`。

【运行验证】先看[实验 A、B、C](05-validation.md)：同一训练样本随创建时间过滤由 6 变 4；双写报错后在线已经是 11；`no_promote=True` 在文件 Registry 和使用 SQLite 的 SqlRegistry 上得到不同的活动字段集合。三个例子分别说明时间、写入和版本的边界。

## 按阅读目标进入

- 初次接触： [00 项目全景](00-landscape.md) → [01 架构图、模块图、依赖图](01-architecture.md) → [02 端到端工作流](02-workflows.md)。
- 复现实验与排障： [04 环境、构建和 CI](04-engineering.md) → [05 测试结果与可运行代码](05-validation.md) → [03 一致性、并发与 Profiling](03-consistency-performance.md)。
- 设计评审与开发： [06 架构评价和改造路线](06-evaluation.md) → [分析进度、质量与 TODO](TODO.md)。

## 模块索引

### 声明和控制

1. [领域模型](modules/model.md)：Entity、Field、DataSource、FeatureView、投影、FeatureService 和协议往返。
2. [配置、计划与发布](modules/apply.md)：仓库解析、两套 diff、直接 apply、版本切换与拆除。
3. [Registry](modules/registry.md)：文件快照、SQL 事务、缓存、版本历史和迁移。
4. [远程元数据与离线服务](modules/remote.md)：Registry gRPC、Arrow Flight、提交和资源边界。

### 计算与数据

5. [离线检索](modules/offline.md)：样本可见性、Dask 和 BigQuery 的实际算法。
6. [按需转换](modules/transform.md)：ODFV 依赖、读写时机和结果对齐。
7. [物化调度](modules/materialize.md)：显式窗口、增量起点、批量提交和失败状态。
8. [计算引擎](modules/engine.md)：逻辑图、物理节点、Local 与 Ray 的交付边界。
9. [Push 与在线窗口](modules/push.md)：外部事件扇出、双写、tile 读改写和并发。
10. [在线检索](modules/online.md)：去重还原、预计算、序列、过期与缺失。
11. [在线存储](modules/storage.md)：键序列化、SQLite、Redis 和重放策略。
12. [向量与文本检索](modules/vector.md)：文档查询、Milvus、空投影与过滤。

### 运行与消费

13. [Python 特征服务](modules/server.md)：FastAPI、授权、线程池、缓冲写入与关闭。
14. [Go 特征服务](modules/go.md)：HTTP/gRPC、查询执行、跨语言转换和退出。
15. [Java Serving](modules/java.md)：gRPC 到 Redis 的另一套实现及兼容性边界。
16. [Kubernetes Operator](modules/operator.md)：CR、Reconcile、子资源、物化 CronJob。
17. [质量监控与血缘](modules/monitoring.md)：基线、分布比较、逐行回放、OpenLineage 和 MLflow。
18. [React UI](modules/ui.md)：项目发现、元数据展示与缓存。
19. [MCP 服务](modules/mcp.md)：独立进程、服务内挂载、工具执行与权限。

## 术语与证据

- **Feature repo**：使用者保存 Python 定义和 YAML 的目录，不是 Feast 源码仓库。**Project**：定义与数据的逻辑命名范围。
- **Entity / join key**：业务实体定义 / 实际连接列。**FV** 表示 FeatureView；**ODFV** 表示 OnDemandFeatureView。**FeatureService** 是消费投影集合，**Feature Server** 是服务进程。
- **PIT**：按每条样本的时间点决定可见数据。**物化**：按任务把计算结果写向目标存储；**水位**在这里指登记区间最大终点，不特指流处理系统的事件时间水印。
- **Registry** 统称注册表；出现具体类名 `Registry` 时指基于整份 proto 的实现。**Provider** 协调基础设施与数据操作；**ComputeEngine** 执行计算任务。**预计算向量**指服务特征打包结果，和相似度搜索用的 **embedding** 不同。

【源码确认】表示当前实现能直接证明；【运行验证】只覆盖本机写明的环境和输入；【设计推断】表示解释、风险、复杂度估算或建议；【待验证】表示缺少证据或尚未完成的实验。标签适用于后续同一论述及其图示，遇新标签切换。行号区间为闭区间。分支与上游移动后应按符号重新定位，不可直接沿用旧行号。
