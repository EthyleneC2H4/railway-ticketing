# Railway Ticketing · 互联网购票乘车系统

2023 春季 · SEC II 团队课程项目 · Vue、Spring Boot、PostgreSQL

从[查询车次](l23o6-frontend-main/src/pages/search.vue)开始，旅客可以选择车次并在[订单页面](l23o6-frontend-main/src/pages/order.vue)查看订单。服务端通过[车次接口](backend/src/main/java/org/fffd/l23o6/controller/TrainController.java)和[订单接口](backend/src/main/java/org/fffd/l23o6/controller/OrderController.java)处理相应请求。

## 设计与测试

[需求规格](Docs/互联网购票乘车系统需求规格说明文档.md) · [体系结构](Docs/体系结构文档.md) · [详细设计](Docs/详细设计文档.md) · [测试报告](Docs/测试报告.md)

我参与了购票需求、架构文档框架与业务逻辑层分解。各文档保留了团队的版本记录和分工。

## 开发环境

- [前端](l23o6-frontend-main/) 使用 Vue。依赖和启动脚本见 [package.json](l23o6-frontend-main/package.json)。
- [后端](backend/) 使用 Java 17 和 Spring Boot，构建配置见 [build.gradle](backend/build.gradle)。
- 本地运行前需准备 PostgreSQL，并为 `backend/src/main/resources/application.yaml` 中的数据库配置提供本机连接信息。请勿提交个人凭据。

课程中的原项目代号为 `l23o6`，源码包名和前端目录沿用该名称。
