# React UI：从项目入口到元数据与缓存刷新

[导航](../README.md)

## 同一套组件，三条运行路径

【源码确认】**Python 托管。** `build-ui` 将前端构建产物复制到 Python 包。`feast ui` 默认端口 8888，经 `FeatureStore.serve_ui` 启动 FastAPI 与 Uvicorn。`/` 和 `/p/` 下的深链接都返回注入认证配置的入口页，静态文件挂在根路径；同一应用还提供项目清单和 `/api/v1`。Operator 的 UI 参数和 Helm 的 UI 兼容分支也指向这条命令。见 `Makefile:853-856`、`sdk/python/feast/cli/ui.py:15-27`、`sdk/python/feast/cli/ui.py:76-91`、`sdk/python/feast/feature_store.py:5027-5052`、`sdk/python/feast/ui_server.py:864-874`、`sdk/python/feast/ui_server.py:913-920`、`sdk/python/feast/ui_server.py:1199-1261`、`infra/feast-operator/internal/controller/services/services_types.go:212-216`、`infra/charts/feast-feature-server/templates/deployment.yaml:60-74`。

【源码确认】**本地开发。** Webpack 开发服务器加载 `setupProxy.js`，由 Node 读取示例 `registry.db` 并解码为内存对象，Express 模拟项目清单和 REST 接口。创建视图只改内存数组；不能据此认定生产浏览器也会下载注册表文件，或测试写入能跨进程保留。见 `ui/config/paths.js:65-68`、`ui/config/webpackDevServer.config.js:108-114`、`ui/src/setupProxy.js:1-36`、`ui/src/setupProxy.js:121-140`、`ui/src/setupProxy.js:282-298`。

【源码确认】**作为库嵌入。** `build:lib` 以 `FeastUI.tsx` 为入口，输出 ES 与 CommonJS 模块。宿主可传入查询客户端、项目清单 Promise、请求选项和自定义标签页。独立站点则由 `index.tsx` 创建 React 根节点和查询客户端，注册示例标签页。见 `ui/package.json:1-10`、`ui/package.json:49-57`、`ui/rollup.config.js:13-35`、`ui/rollup.config.js:65-76`、`ui/src/FeastUI.tsx:9-35`、`ui/src/FeastUISansProviders.tsx:52-88`、`ui/src/index.tsx:28-41`、`ui/src/index.tsx:94-99`。

## 项目如何决定数据地址

【源码确认】`FeastUI` 从 `PUBLIC_URL` 取路由基路径。外层组件在渲染时就创建或接收项目清单 Promise，默认请求基路径下的 `projects-list.json`；内层等待认证初始化再展示路由。启用 OIDC 时，`AuthProvider` 初始化 Keycloak，定时检查令牌并包装 API 请求，副作用清理时取消计时器、恢复原始 fetch。见 `ui/src/FeastUI.tsx:14-33`、`ui/src/FeastUISansProviders.tsx:60-100`、`ui/src/FeastUISansProviders.tsx:112-149`、`ui/src/contexts/AuthContext.tsx:110-172`、`ui/src/contexts/AuthContext.tsx:174-221`。

【源码确认】Python 允许从缓存列举项目，空结果或异常时用配置项目兜底，多项目时插入 `all`，各项的 `registryPath` 均为根前缀加 `/api/v1`。前端用 Zod 校验 id、名称和地址，缓存键为 `feast-projects-list`。根页向默认或唯一项目跳转；`NoProjectGuard` 按路由里的 id 匹配，未知项目显示选择器。见 `sdk/python/feast/ui_server.py:55-97`、`ui/src/contexts/ProjectListContext.ts:6-17`、`ui/src/contexts/ProjectListContext.ts:82-129`、`ui/src/pages/RootProjectSelectionPage.tsx:20-49`、`ui/src/FeastUISansProviders.tsx:181-206`、`ui/src/components/NoProjectGuard.tsx:44-69`。

```mermaid
flowchart TD
  A[项目清单与路由参数] --> B[Layout]
  B -->|当前项目和全局范围| C[useLoadRegistry]
  B -->|RegistryPathContext| D[useResourceQuery]
  C --> E[搜索与血缘]
  D --> F[列表与详情]
  G[手动刷新] -->|重取清单| A
  G -->|批量键失效| C
  H[视图写入成功] -->|资源键失效| D
```

## 批量查询与资源查询并存

【源码确认】`Layout` 用当前项目地址提供上下文，同时取项目数据和全局搜索数据；全局只选首项地址，并不遍历多个注册表。`useLoadRegistry` 并发请求实体、特征视图、标签视图、特征服务、数据源、保存的数据集和项目。单项 401/403 降级为空列表，其他错误向外抛出。解析器合并普通、按需和流式视图，推导直接与间接关系。血缘页要求具体项目。见 `ui/src/pages/Layout.tsx:51-68`、`ui/src/pages/Layout.tsx:175-176`、`ui/src/queries/useLoadRegistry.ts:34-59`、`ui/src/queries/useLoadRegistry.ts:103-195`、`ui/src/queries/useLoadRegistry.ts:197-232`、`ui/src/parsers/mergedFVTypes.ts:41-83`、`ui/src/pages/lineage/Index.tsx:37-44`、`ui/src/pages/lineage/Index.tsx:68-96`。

【源码确认】特征视图列表单独请求 `/feature_views`，跨项目路径显式限制 100 条。Python 路由把项目和分页条件转为协议请求，进程内调用 `RegistryServer.ListAllFeatureViews`，读取注册表时跳过 UDF，返回视图、分页及可选关系。前端将视图归一化，按名称和标签筛选后交给表格。资源查询遇到 403 停止重试，页面区分拒绝访问、空列表和一般失败。见 `ui/src/pages/feature-views/Index.tsx:41-94`、`ui/src/queries/useResourceQuery.ts:30-52`、`ui/src/queries/useResourceQuery.ts:70-79`、`ui/src/queries/useResourceQuery.ts:151-180`、`sdk/python/feast/api/registry/rest/feature_views.py:309-342`、`sdk/python/feast/api/registry/rest/rest_utils.py:24-40`、`sdk/python/feast/registry_server.py:749-773`、`ui/src/pages/feature-views/Index.tsx:268-314`。

【源码确认】点击具体视图后，详情组件同时订阅项目批量结果和按名查询。后者决定展示普通、按需还是流式详情，普通视图还接收批量查询里的权限字段。这里先判断数据是否为空，再看错误；如果请求失败且没有历史数据，界面会先显示“没有该视图”。排查时应对照网络响应，不能单凭提示认定视图已删除。见 `ui/src/pages/feature-views/FeatureViewInstance.tsx:16-65`、`ui/src/pages/feature-views/useLoadFeatureView.ts:8-18`、`ui/src/queries/restApiClient.ts:12-37`。

【源码确认】普通视图详情默认提供概览、血缘和版本，统计页受功能开关控制。要扩展一个业务页签，可向对应类型的注册表传入标签、子路径和组件，详情页将导航项追加到内置项后，并通过路由钩子接入。见 `ui/src/index.tsx:6-17`、`ui/src/FeastUISansProviders.tsx:149-176`、`ui/src/pages/feature-views/RegularFeatureViewInstance.tsx:93-141`。

## 为什么刷新后各处可能不同步

【源码确认】两类查询都设置 30 秒新鲜期，不是每 30 秒轮询。批量键以 `registry-rest-bulk` 开头，资源键以 `rest` 开头并额外区分资源类型。手动刷新先 POST，后端校验配置项目的更新权限并调用注册表刷新；前端再重取并校验清单，写回项目缓存，只让批量键失效，失败提示后也会解除忙碌状态。视图创建或删除则固定访问 `/api/v1`，成功后使资源及两个视图专用键失效，未覆盖批量键。见 `ui/src/queries/useLoadRegistry.ts:239-250`、`ui/src/queries/useResourceQuery.ts:33-44`、`ui/src/hooks/useRegistryRefresh.ts:28-75`、`sdk/python/feast/api/registry/rest/projects.py:55-66`、`sdk/python/feast/feature_store.py:708-723`、`ui/src/queries/mutations/useFeatureViewMutations.ts:33-62`、`ui/src/queries/mutations/useFeatureViewMutations.ts:76-97`。

【设计推断】同键复用可减少重复请求，但冷启动时项目批量、全局批量和列表可能重复传输视图。新增详情页应像现有实现一样把对象名纳入资源键；新增写操作需分别考虑列表和搜索何时重取。见 `ui/src/pages/feature-views/useLoadFeatureView.ts:8-29`、`ui/src/pages/Layout.tsx:59-68`。

【设计推断】如果嵌入方用自定义清单连接多个后端，手动刷新并不会复用传入的清单 Promise，而是按页面基路径请求刷新接口和清单。即使出现成功提示，也不能推断所有远端注册表都已刷新。定位时应分别核对当前项目地址、页面基路径和写入地址。见 `ui/src/FeastUISansProviders.tsx:77-88`、`ui/src/hooks/useRegistryRefresh.ts:28-60`、`ui/src/queries/mutations/useFeatureViewMutations.ts:33-42`。

【待验证】可沿用前端 MSW 路由测试和 Python 刷新成功、失败用例，补测反向代理子路径下的读写地址、写后搜索结果以及刷新后列表是否同步。本次未运行。见 `ui/src/FeastUISansProviders.test.tsx:19-57`、`sdk/python/tests/unit/test_ui_server.py:296-326`。
