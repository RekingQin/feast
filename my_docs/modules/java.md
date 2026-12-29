# Java Serving：从 gRPC 请求到 Redis 特征列

[导航](../README.md)

## 制品、协议与实体键版本

【源码确认】`java/pom.xml:25-46` 聚合 datatypes、serving、serving-client 和 coverage，默认制品版本为 0.69.0。构建要求 Maven ≥3.6 且 <4、JDK ≥11，编译目标为 Java 11。datatypes 使用 protoc 3.12.2 和 gRPC Java 1.63.0 生成协议类与桩，protobuf Java 运行库为 3.25.5。生成器、运行库与制品版本不能互换。见 `java/pom.xml:324-328`、`java/pom.xml:354-369`、`java/datatypes/pom.xml:55-77`、`java/datatypes/pom.xml:92-101`。

【源码确认】服务类名里的 V2 也不是请求版本。实际 RPC 接收 `GetOnlineFeaturesRequest`，不是同文件中的 `GetOnlineFeaturesRequestV2`。独立客户端 `FeastClient` 把实体行转成列，用可设截止时间的阻塞桩调用，再按元数据还原行。带 project 的重载直接转发，不切换项目；`close()` 关闭通道并限时等待。见 `protos/feast/serving/ServingService.proto:28-54`、`java/serving-client/src/main/java/dev/feast/FeastClient.java:161-199`、`java/serving-client/src/main/java/dev/feast/FeastClient.java:240-268`。

## 从制品到监听端口

【源码确认】serving 在 package 阶段生成含依赖的 JAR，主类是 `ServingGuiceApplication`。生产镜像复制仓库协议，按 `VERSION` 覆盖 revision，只构建服务及依赖并跳过测试；开发镜像直接拿本地 JAR。两者的默认 CMD 都没传配置，直接执行会触发主类的无参异常。Helm 子图另写启动命令，按开关把内置、生成、密钥和覆盖配置拼成一个参数。见 `java/serving/pom.xml:61-83`、`java/infra/docker/feature-server/Dockerfile:15-41`、`java/infra/docker/feature-server/Dockerfile.dev:10-15`、`infra/charts/feast/charts/feature-server/templates/deployment.yaml:91-110`、`java/serving/src/main/java/feast/serving/ServingGuiceApplication.java:27-45`。

【源码确认】Guice 装配服务。配置模块只拆分首参，依次合并 YAML，忽略未知字段。显式载入内置文件时端口为 6566；`ServerModule` 注册反射、带追踪拦截器的业务服务和健康检查，主线程启动后等待终止。健康检查只调用返回默认消息的服务信息方法，不能证明 Redis 可读。见 `java/serving/src/main/java/feast/serving/service/config/ApplicationPropertiesModule.java:38-75`、`java/serving/src/main/resources/application.yml:37-42`、`java/serving/src/main/java/feast/serving/service/config/ServerModule.java:37-55`、`java/serving/src/main/java/feast/serving/service/controller/HealthServiceController.java:37-53`、`java/serving/src/main/java/feast/serving/service/OnlineServingServiceV2.java:77-82`。

【源码确认】注册表与在线值有不同生命周期。`RegistryRepository` 构造时从本地、GCS、S3 或 Azure 文件读快照；仅正刷新间隔才启动守护线程，按固定延迟检查，有新内容才替换。在线存储只装配 Redis 单机或集群；单机适配器在创建时连接，后续复用异步命令对象。见 `java/serving/src/main/java/feast/serving/service/config/RegistryConfigModule.java:69-100`、`java/serving/src/main/java/feast/serving/registry/RegistryRepository.java:39-73`、`java/serving/src/main/java/feast/serving/service/config/ServingServiceV2Module.java:34-84`、`java/serving/src/main/java/feast/serving/connectors/redis/retriever/RedisClient.java:47-67`。

【源码确认】配置叠加有一个例外：`stores` 禁用合并，后一个文件提供的列表会替换前一份。启动时按 `activeStore` 精确匹配名称，找不到就报错。排查连接失败前可先对照最后一份列表。注册表快照另按名称建立视图、按需视图、服务和实体连接键索引；查具体字段时仍要遍历该视图的字段列表，缺少定义会抛出 `SpecRetrievalException`。见 `java/serving/src/main/java/feast/serving/service/config/ApplicationProperties.java:79-92`、`java/serving/src/main/java/feast/serving/service/config/ApplicationProperties.java:137-145`、`java/serving/src/main/java/feast/serving/registry/Registry.java:38-99`。

## 一次查询的输入、重排与输出

```mermaid
flowchart LR
  A[GetOnlineFeatures] --> B[OnlineServingServiceV2]
  R[RegistryRepository] -->|投影和连接键| B
  B -->|逐组取数| C[RedisOnlineRetriever]
  C --> D[按行回填矩阵]
  D --> E[普通特征向量]
  D -->|依赖列与请求上下文| F[远端转换服务]
  E --> G[响应]
  F --> G
```

【源码确认】业务层优先解析非空特征列表，否则展开特征服务投影。分离按需特征后，把缺少的依赖追加到检索集合。实体列按首列长度转行，空实体映射、空检索集合、重复检索引用都会抛错；gRPC 包装层将运行时异常统一报为 `INTERNAL`。见 `java/serving/src/main/java/feast/serving/service/OnlineServingServiceV2.java:84-123`、`java/serving/src/main/java/feast/serving/service/OnlineServingServiceV2.java:208-274`、`java/serving/src/main/java/feast/serving/service/grpc/OnlineServingGrpcServiceV2.java:51-63`。

【源码确认】服务先分配行列矩阵，再按排序后的连接键集合分组，逐组投影实体、检索、按原列索引回填。Redis 键按键名排序并追加项目名；实体键序列化版本独立于 RPC，遇到 INT64 时版本 ≤2 会抛错，≥3 写入八字节小端整数。见 `java/serving/src/main/java/feast/serving/service/OnlineServingServiceV2.java:276-330`、`java/serving/src/main/java/feast/serving/connectors/redis/retriever/EntityKeySerializerV2.java:43-61`、`java/serving/src/main/java/feast/serving/connectors/redis/retriever/EntityKeySerializerV2.java:88-134`。

【源码确认】每组字段数包括特征字段和每个不同视图的时间戳。少于 50 用 `HMGET`，否则用 `HGETALL`；先逐键提交，再按序等待并解码。普通列返回值、状态和事件时间，缺失标为 `NOT_FOUND`，超过非零 TTL 仍保留值。按需分支将依赖与上下文编码为 Arrow IPC，逐引用阻塞调用转换服务，未配置端点则报错。见 `java/serving/src/main/java/feast/serving/connectors/redis/retriever/RedisOnlineRetriever.java:36-42`、`java/serving/src/main/java/feast/serving/connectors/redis/retriever/RedisOnlineRetriever.java:72-133`、`java/serving/src/main/java/feast/serving/service/OnlineServingServiceV2.java:135-183`、`java/serving/src/main/java/feast/serving/service/OnlineServingServiceV2.java:341-394`、`java/serving/src/main/java/feast/serving/service/OnlineServingServiceV2.java:405-439`、`java/serving/src/main/java/feast/serving/service/OnlineTransformationService.java:59-80`。

【源码确认】排查“有键无值”时，还要区分实体键与哈希字段。后者取 `视图名:特征名` 的 UTF-8 字节做 Murmur3 32 位散列，时间戳字段则用明文 `_ts:视图名`。解码器先按视图建立时间表，再将命中的协议值填入预留位置，跳过无关字段。时间戳或值无法解析时直接报错，不按普通缺失处理。见 `java/serving/src/main/java/feast/serving/connectors/redis/common/RedisHashDecoder.java:41-98`、`java/serving/src/main/java/feast/serving/connectors/redis/retriever/RedisOnlineRetriever.java:34-42`。

【源码确认】转换结果与存储值的时间语义不同。读取器加载一批 Arrow 数据，把列名中的双下划线还原为冒号，只接收请求集合内的列。写入结果向量时使用当前时间和 `PRESENT`，不是原始依赖的事件时间与状态。见 `java/serving/src/main/java/feast/serving/service/OnlineTransformationService.java:138-175`、`java/serving/src/main/java/feast/serving/service/OnlineTransformationService.java:230-238`。

## 扩展与验证

【设计推断】组内并发能重叠网络等待，但串行分组会累加延迟，宽哈希全读还可能放大流量。新增存储应实现 `OnlineRetriever` 并补齐装配分支，保持行数、列序与缺失占位，否则回填会错位。契约见 `java/serving/src/main/java/feast/serving/connectors/OnlineRetriever.java:34-44`、`java/serving/src/main/java/feast/serving/service/OnlineServingServiceV2.java:297-328`。

【待验证】现有单测可对照过期值与时间戳；建议补测 49/50 字段切换、跨语言 INT64 键以及按需依赖未显式请求时列名与结果是否对齐。单测与集成测试分开，后者另有 Python 准备步骤，本次未执行。见 `java/serving/src/test/java/feast/serving/service/OnlineServingServiceTest.java:281-340`、`Makefile:682-695`、`java/serving/pom.xml:85-105`。
