# Go 特征服务：两种协议如何共享一次在线查询

[导航](../README.md)

## 设计目的与模块目录

【源码确认】`go/main.go` 选择监听方式，`internal/feast/server/` 处理协议，`FeatureStore` 负责把服务或特征引用翻译成查询。`registry/` 提供元数据，`onlineserving/` 负责行列变换，`onlinestore/` 访问数据，`transformation/` 对接远程计算。两种协议共享的边界是内存中的 `FeatureVector` 列集合，并非已有的 HTTP 响应。定位：`go/main.go:119-148`、`go/internal/feast/featurestore.go:23-37`、`go/internal/feast/featurestore.go:169-220`、`go/internal/feast/server/http_server.go:200-235`、`go/internal/feast/server/grpc_server.go:49-89`。

## 启动与元数据生命周期

【源码确认】主程序默认启动 HTTP，业务端口 8080、指标端口 9090。`-chdir` 指向配置目录，默认取当前目录。加载器读取 `feature_store.yaml`，展开环境变量，反序列化为 `RepoConfig` 并记录绝对路径。可选的 OpenTelemetry 导出器在加载仓库前初始化，正常返回时关闭。定位：`go/main.go:68-127`、`go/main.go:321-352`、`go/internal/feast/registry/repoconfig.go:72-90`。

【源码确认】`NewFeatureStore` 先构造在线存储，再创建并初始化注册表，最后按端点配置创建转换客户端。在线存储类型缺省为 SQLite，还支持 Redis、DynamoDB、Postgres、Bigtable；未知类型导致构造失败。转换客户端的构造错误却没有向上传递，按需视图请求会另行检查客户端是否存在。定位：`go/internal/feast/featurestore.go:49-82`、`go/internal/feast/featurestore.go:109-122`、`go/internal/feast/onlinestore/onlinestore.go:61-98`。

【源码确认】首次读取注册表失败时，文件存储会返回错误，其他实现则尝试写入只带模式版本的空注册表。后台协程在非正 TTL 时退出；正 TTL 下周期检查缓存是否过期，读取成功才加锁重建实体、服务和各类视图索引。刷新失败记录错误，不在失败分支清空旧索引。定位：`go/internal/feast/registry/registry.go:69-130`。

## 请求入口与返回契约

【源码确认】主程序只启动一种业务协议。HTTP 和 HTTPS 共用路由，后者要求证书与密钥齐备；`/health` 固定响应 `Healthy`。在线路由外层记录方法、路径、状态及耗时，内层捕获异常。gRPC 则注册业务与健康服务，并用一元拦截器统计处理时间。两者都另开 HTTP 端口暴露 `/metrics`。定位：`go/main.go:134-148`、`go/main.go:174-209`、`go/main.go:250-274`、`go/internal/feast/server/http_server.go:326-339`、`go/internal/feast/server/http_server.go:361-431`。

【源码确认】`POST /get-online-features` 接收特征服务名或列表、实体列、请求上下文与全名开关。解码器按引号、小数点、数字及数组层次判断列类型，随后组装 `RepeatedValue`。非 POST 返回 404，非法 `status` 参数返回 400，而请求体解码错误走 500。gRPC 从请求的联合字段区分列表与服务，无法识别时直接返回错误。定位：`go/internal/feast/server/http_server.go:43-89`、`go/internal/feast/server/http_server.go:136-212`、`go/internal/feast/server/grpc_server.go:35-59`、`go/internal/feast/featurestore.go:226-244`。

【源码确认】两条路径在查询后再次分开。HTTP 直接编码 Arrow 数组，默认仅输出列名和值；指定 `status=true` 才增加状态及事件时间。gRPC 将每列转回协议值并附带状态、时间，列表类型按 Arrow 偏移量拆分。下图定位：`go/internal/feast/server/http_server.go:214-248`、`go/internal/feast/server/grpc_server.go:62-89`、`go/types/typeconversion.go:166-202`、`go/internal/feast/featurestore.go:90-219`。

```mermaid
flowchart TD
  A[HTTP JSON] --> B[实体和上下文转协议列]
  C[gRPC 请求] --> D[解析特征列表或服务]
  B --> E[FeatureStore.GetOnlineFeatures]
  D --> E
  E --> F[校验并按关联键分组去重]
  F --> G[逐组读取在线存储]
  G --> H[回填原行号并转为 Arrow 列]
  H --> I[按需变换和输出投影]
  I --> J[HTTP 编码数组]
  I --> K[gRPC 编码协议值]
```

## 从视图解析到 SQLite

【源码确认】查询汇集普通、流式和按需视图，再按服务投影或显式引用选择所需视图。校验阶段检查特征重名、实体列等长和请求数据是否齐备。额外实体列会被移入请求上下文，涉及无实体视图时会补虚拟键。输入映射会变化，调用方不能假定它们保持原样。定位：`go/internal/feast/featurestore.go:97-167`、`go/internal/feast/featurestore.go:246-274`、`go/internal/feast/onlineserving/serving.go:274-348`、`go/internal/feast/transformation/transformation.go:104-122`。

【源码确认】`GroupFeatureRefs` 排序关联键及别名形成组标识，组内对实体行去重并保存每个唯一键对应的原始下标。输入 `[7, 9, 7]` 时，键 7 只需查一次，结果回填位置 0 和 2。各组顺序调用 `readFromOnlineStore`；实现了实体感知接口的后端还会收到从本次请求视图提取的实体名，不必重新查询注册表。定位：`go/internal/feast/onlineserving/serving.go:538-619`、`go/internal/feast/onlineserving/serving.go:622-650`、`go/internal/feast/featurestore.go:174-191`、`go/internal/feast/featurestore.go:327-359`。

【源码确认】`OnlineRead` 返回外层按实体、内层按特征排列的 `FeatureData`，单元含引用、时间和值。SQLite 将排序后的关联键按配置版本序列化，逐个遍历传入的视图名，在项目与视图拼出的表上用 `IN` 绑定键集合。扫描后解码协议值，按实体索引和特征名索引填回矩阵。定位：`go/internal/feast/onlinestore/onlinestore.go:19-47`、`go/internal/feast/onlinestore/onlinestore.go:100-181`、`go/internal/feast/onlinestore/sqliteonlinestore.go:61-122`、`go/internal/feast/onlinestore/sqliteonlinestore.go:141-152`。

【设计推断】组内去重减少重复实体读取，却不保证每张表只查一次。分组时按特征追加视图名，SQLite 又逐项查询，宽视图可能重复扫描同一批键。评估性能应同时统计唯一实体数和实际 SQL 次数。依据：`go/internal/feast/onlineserving/serving.go:592-617`、`go/internal/feast/onlinestore/sqliteonlinestore.go:83-98`。

【源码确认】实体键的编码还决定了跨语言写入能否被检索。编码器先检查键名和值的数量是否相同，按键名排序，再依次写名称段和值段。版本三及以上会在开头增加四字节的小端键数量；值编码明确区分字符串、字节、三十二位和六十四位整数。HTTP 可以解析浮点列，不代表这种类型可以直接当作 SQLite 的关联键。定位：`go/internal/feast/onlinestore/onlinestore.go:100-149`、`go/internal/feast/onlinestore/onlinestore.go:151-204`、`go/internal/feast/server/http_server.go:91-112`、`go/internal/feast/onlinestore/sqliteonlinestore.go:72-82`。

【设计推断】请求上下文虽然从传输层一直传到后端，SQLite 查询实际调用的是 `db.Query`，没有把上下文传给数据库驱动。因而客户端断开和底层查询结束可能不是同一时刻。若要定位长请求拖慢退出的问题，应分别记录请求取消、数据库返回和响应编码结束的时间。依据：`go/internal/feast/server/http_server.go:148-155`、`go/internal/feast/featurestore.go:330-349`、`go/internal/feast/onlinestore/sqliteonlinestore.go:88-98`。

## 转换、退出与测试

【源码确认】转置时，整行缺失或显式空值标为 `NOT_FOUND`；事件年龄严格大于非零秒级 TTL 才标为 `OUTSIDE_MAX_AGE`，仍保留原值。按需变换把已读列、实体和上下文打包成 Arrow IPC，通过 `TransformFeatures` 获取新列。最后按请求筛选和排序，释放未选数组，将实体列放在结果前面。定位：`go/internal/feast/onlineserving/serving.go:370-414`、`go/internal/feast/onlineserving/serving.go:652-657`、`go/internal/feast/transformation/transformation.go:51-101`、`go/internal/feast/transformation/transformation_service.go:57-104`、`go/internal/feast/onlineserving/serving.go:418-462`、`go/internal/feast/featurestore.go:193-219`。

【设计推断】假设一条记录的年龄刚好等于视图有效期，按秒比较仍会判为有效；再过一秒，状态会变而值可能完全不变。默认 HTTP 响应中没有这项状态，单看数值无法识别过期。要求严格新鲜度的调用方应显式请求状态，再按列名对应的行号逐项判断，而不是仅检查网络请求是否成功。依据：`go/internal/feast/onlineserving/serving.go:390-405`、`go/internal/feast/onlineserving/serving.go:652-657`、`go/internal/feast/server/http_server.go:162-172`、`go/internal/feast/server/http_server.go:214-244`。

【源码确认】独立入口传入空日志回调，因此读取日志参数并不等于启动离线日志服务。收到中断或终止信号，gRPC 调用 `GracefulStop`，HTTP 调用 `Shutdown`；两者均等待清理协程。HTTP 分支的五秒期限只给指标服务，业务关闭使用无期限的背景上下文。定位：`go/main.go:129-170`、`go/main.go:211-244`、`go/main.go:276-318`、`go/internal/feast/server/http_server.go:432-437`。

【待验证】HTTP 成功路径异步释放结果数组，gRPC 处理函数未见对应释放；主入口也未显式调用存储析构方法。不能仅凭这些差异断言泄漏。新增后端需实现读取和析构并接入工厂；建议沿用 SQLite 用例逐列对照源数据，再测重复键、过期值、长请求退出与内存变化。本文未运行测试。参考：`go/internal/feast/server/http_server.go:256-297`、`go/internal/feast/server/grpc_server.go:72-106`、`go/main.go:119-150`、`go/internal/feast/featurestore.go:222-224`、`go/internal/feast/onlinestore/onlinestore.go:44-98`、`go/internal/feast/server/grpc_server_test.go:117-175`。
