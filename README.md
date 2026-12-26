# Railway Ticketing

**互联网购票乘车系统**　2023 春季 · SEC II 团队项目 · Vue 3 · Spring Boot · PostgreSQL

[需求规格](Docs/互联网购票乘车系统需求规格说明文档.md) · [架构](Docs/体系结构文档.md) · [详细设计](Docs/详细设计文档.md) · [测试报告](Docs/测试报告.md)

## 跟着旅客走一遍

```mermaid
flowchart LR
    A[查询车次] --> B[查看车次]
    B --> C[提交订单]
    C --> D[查询订单]
```

| 旅客操作 | 前端 | 后端 |
| --- | --- | --- |
| 选择出发地与目的地 | [查询页](l23o6-frontend-main/src/pages/search.vue) | [车站接口](backend/src/main/java/org/fffd/l23o6/controller/StationController.java) |
| 查询车次 | [页面目录](l23o6-frontend-main/src/pages/) | [TrainController](backend/src/main/java/org/fffd/l23o6/controller/TrainController.java) · `GET /v1/train` |
| 提交与查看订单 | [订单页](l23o6-frontend-main/src/pages/order.vue) | [OrderController](backend/src/main/java/org/fffd/l23o6/controller/OrderController.java) · `POST /v1/order` |

## 本地开发

准备 JDK 17、PostgreSQL、Node.js 和 npm。先在本机配置数据库连接，不要把个人凭据写入提交。前后端分别从仓库根目录打开一个终端。

**后端**　[Gradle 配置](backend/build.gradle)

```bash
cd backend
bash gradlew bootRun
```

**前端**　[依赖与脚本](l23o6-frontend-main/package.json)

```bash
cd l23o6-frontend-main
npm ci
npx vite --host 127.0.0.1
```

首次联调前，检查前端请求地址与本机后端端口是否一致。[端到端用例](l23o6-frontend-main/cypress/e2e/)可用于了解已覆盖的交互。

## 项目分工

我参与了购票需求、架构文档框架和业务逻辑层分解。团队的版本记录保留在设计文档中。源码中的 `l23o6` 是课程原项目代号。
