# 进度、验收与待验证事项

[返回导航](README.md) · [验证记录](05-validation.md) · [二次开发](06-evaluation.md)

## 阶段交付记录

以下记录的是此提交的研究范围，不是项目开发完成度或测试行覆盖率。

- [x] Phase 0：[项目基线](00-landscape.md)。Git 分支、SHA、Tag、工作区、目录和环境已核对。未将发布镜像依赖版本当成 Git 版本。
- [x] Phase 1：[架构](01-architecture.md)。交叉检查配置入口、Provider 工厂与实际组合；标明两类读、部署和数据的关系。
- [x] Phase 2：[模块索引](README.md)。19 篇模块文档，按调用者及实现、数据、边界和扩展入口组织。初次完整模块检查覆盖全景、架构和模块共 21 页、22 张图。
- [x] Phase 3：[工作流](02-workflows.md)。串联 CLI 与直接 SDK、历史求值、物化成功/异常、双写及服务启停；本地实测不替代远端验证。
- [x] Phase 4：[运行专题](03-consistency-performance.md)。区分事件时间、创建时间、水位、缓存与后端键过期；复核锁、并发阶段及指标计时范围。
- [x] Phase 5：[工程实践](04-engineering.md)、[验证](05-validation.md)。核对构建、CI、部署；复跑验证页面两个 Python 代码块，另做 Click 与进程内 HTTP 实验。pytest 定向 42 通过，5 跳过。
- [x] Phase 6：[评价与改造](06-evaluation.md)。区分复现行为、代码差异和性能假设；补充 SQL 暂存对照，统一入口与未决事项。

## 待验证清单

以下均为【待验证】，按对数据正确性和发布的影响排序。完成后记录 SHA、环境、样本、执行命令、观测值和反例；不要仅打勾。

### P0：发布与一致性

- [ ] **版本暂存**：将[文件与 SQLite 对照](05-validation.md)扩展到 PostgreSQL、MySQL、RemoteRegistry、并发申请同一版本、重启后读取。验收活动 schema、历史 schema、版本号、物理表四者，而非仅数快照数量。见[注册表](modules/registry.md)、[RPC 边界](modules/remote.md)。
- [ ] **双写中断**：在第二视图、第二目标或预计算失败时检查实际写入集合及重复执行后的事件条数。比较 `push`、`push_async` 和缓冲 HTTP 写，记录请求确认与持久化时间。见 [Push](modules/push.md)。
- [ ] **时间一致性**：使用同键同 T 不同标签、TTL 临界、空 C、迟到更正和亚秒窗口，在 Dask 和实际 SQL 仓库核对行数、值和空值。补齐跳过的 Spark、Trino、Postgres、ClickHouse、Couchbase 模板用例；模板通过与服务端执行通过分开记录。见[历史查询](modules/offline.md)。
- [ ] **重跑与进度**：让在线批次成功、Registry 登记失败，以及第二批失败、第一批保留，分别复核状态、区间、事件数和预计算结果。见[物化](modules/materialize.md)。

### P1：后端、部署与资源

- [ ] **跨进程窗口**：对真实 Redis 验证同 hop 等时更新、聚合并发与序列重放。检查相同键在 Python、Go、Java 的字节、状态及响应字段，特别是历史编码版本。见[在线存储](modules/storage.md)。
- [ ] **计算**：Ray 跨块重复、聚合峰值、远端 job 失败上报，Local 多源节点名冲突，以及 ODFV 写时 UDF 调用次数。用非幂等计数函数与不同父表断言，见[执行引擎](modules/engine.md)、[转换](modules/transform.md)。
- [ ] **部署**：真实 K8s 验证 CronJob 首次状态、版本传递、滚动更新、退出时在途任务；测量远程 Registry 断连、Flight 取消、Gunicorn 多进程刷新与连接释放。见 [Operator](modules/operator.md)、[服务](modules/server.md)。
- [ ] **扩展场景**：远端 Milvus 用带真值的语料验证混合过滤、向量回显、距离与召回率。验证质量基线增补前后旧字段标记，UI 刷新与 MCP 两种模式的授权和审计。见[向量检索](modules/vector.md)、[监控](modules/monitoring.md)、[UI](modules/ui.md)、[MCP](modules/mcp.md)。
- [ ] **性能数据**：按[实验设计](03-consistency-performance.md)记录吞吐、客户端 p50/p95/p99、结果字节数、峰值 RSS、CPU、缺失与过期率；给出数据分布和正确性对照后再评估优化。

## 维护和审查规则

【设计推断】每次更新先记录版本与未提交差异。用 `git diff --name-only <旧提交> HEAD` 找到受影响模块，按符号追到调用者与实现并刷新行号。先运行最小对照，再扩展后端矩阵。新增页必须从 README 可达；图中若省略分支，应在正文写清适用组合。

【运行验证】本轮检查 28 篇 Markdown，均可从首页到达；182 个链接及锚点、28 个 Mermaid 代码块通过校验，1,390 处引用对应 259 个仓库文件、1,252 个不同的文件行区间，路径存在且行号未越界。标题与围栏检查无异常，IDE 未报告诊断错误。

结构检查不能保证每行证据在语义上都充分，Mermaid 11 解析也不等同于所有渲染器的视觉验收。未运行完整仓库 CI、云服务、集群或性能基准。样例后端按代表性选取，未逐项审阅所有插件和生成代码。
