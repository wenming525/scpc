# 路由索引

> 源码：`src/router/`  
> 返回：[项目总索引](./PROJECT_INDEX.md)

## 使用说明

| 文档 | 用途 |
| --- | --- |
| [注册/恢复规范](./router/GUIDE.md) | 守卫、板块模板、新增 checklist |
| 下文「路由一览」 | path / name / 页面映射 |

## 文件

| 文件 | 说明 |
| --- | --- |
| `index.ts` | 创建路由、登录/权限守卫 |
| `routes.ts` | 全量路由表 |

## 路由一览

| 完整 path | name | 标题 | 页面文件 |
| --- | --- | --- | --- |
| `/` | — | 重定向 → `/login` | — |
| `/login` | `Login` | 登录 | `views/login/index.vue` |
| `/403` | `403` | 没有权限 | `views/login/403.vue` |
| `/:pathMatch(.*)*` | `404` | 404 | `views/login/404.vue` |
| **数据看板** `/stats` | `stats` | 布局 | `components/common/home.vue` |
| `/stats/ops` | `statsOps` | 经营数据 | `views/stats/index.vue` |
| `/stats/uf` | `statsUf` | 用户与反馈 | `views/stats/index.vue` |
| `/stats/rank` | `statsRank` | 销售排行 | `views/stats/index.vue` |
| **订单中心** `/business` | `business` | 布局 | `home.vue` |
| `/business/orders` | `businessOrders` | 订单列表 | `views/business/orders/index.vue` |
| `/business/reports` | `businessReports` | 订单报表 | `views/business/reports/index.vue` |
| **用户中心** `/user` | `user` | 布局 | `home.vue` |
| `/user/users` | `userUsers` | 用户管理 | `views/user/users/index.vue` |
| `/user/users/details` | `userUsersDetails` | 用户详情 | `views/user/users/details.vue` |
| **服务配置** `/service` | `service` | 布局 | `home.vue` |
| `/service/types` | `serviceTypes` | 服务类型 | `views/service/types/index.vue` |
| `/service/types/details` | `serviceTypesDetails` | 服务详情 | `views/service/types/details.vue` |
| `/service/types/dining` | `serviceTypesDining` | 点餐服务 | `views/service/types/itemIndex.vue` |
| `/service/types/coffee` | `serviceTypesCoffee` | 咖啡服务 | `views/service/types/itemIndex.vue` |
| `/service/types/laundry` | `serviceTypesLaundry` | 洗衣服务 | `views/service/types/itemIndex.vue` |
| `/service/types/generic` | `serviceTypesGeneric` | 服务项 | `views/service/types/itemIndex.vue` |
| `/service/types/*/add\|edit` | `serviceTypes*Add/Edit` | 新增/编辑商品 | `views/service/types/itemEdit.vue` |
| `/service/typeManage` | `serviceTypeManage` | 类型管理 | `views/service/typeManage/index.vue` |
| **组织架构** `/org` | `org` | 布局 | `home.vue` |
| `/org/sites` | `orgSites` | 站点管理 | `views/org/sites/index.vue` |
| `/org/sites/add` | `orgSitesAdd` | 新增站点 | `views/org/sites/add.vue` |
| `/org/sites/edit` | `orgSitesEdit` | 编辑站点 | `views/org/sites/add.vue` |
| `/org/sites/details` | `orgSitesDetails` | 站点详情 | `views/org/sites/details.vue` |
| `/org/employees` | `orgEmployees` | 员工管理 | `views/org/employees/index.vue` |
| `/org/employees/add` | `orgEmployeesAdd` | 新增员工 | `views/org/employees/add.vue` |
| `/org/employees/edit` | `orgEmployeesEdit` | 编辑员工 | `views/org/employees/add.vue` |
| `/org/employees/details` | `orgEmployeesDetails` | 员工详情 | `views/org/employees/details.vue` |
| `/org/siteEmployees` | `orgSiteEmployees` | 站点员工 | `views/org/siteEmployees/index.vue` |
| `/org/siteEmployees/add` | `orgSiteEmployeesAdd` | 新增站点员工 | `views/org/siteEmployees/add.vue` |
| `/org/siteEmployees/edit` | `orgSiteEmployeesEdit` | 编辑站点员工 | `views/org/siteEmployees/add.vue` |
| `/org/siteEmployees/details` | `orgSiteEmployeesDetails` | 员工详情 | `views/org/employees/details.vue` |
| `/org/roles` | `orgRoles` | 角色权限 | `views/org/roles/index.vue` |
| `/org/roles/perms` | `orgRolesPerms` | 权限配置 | `views/org/roles/perms.vue` |
| `/org/siteRoles` | `orgSiteRoles` | 站点角色 | `views/org/siteRoles/index.vue` |
| **运营中心** `/operation` | `operation` | 布局 | `home.vue` |
| `/operation/banners` | `operationBanners` | 轮播图管理 | `views/operation/banners/index.vue` |
| `/operation/banners/add` | `operationBannersAdd` | 新增轮播图 | `views/operation/banners/add.vue` |
| `/operation/banners/edit` | `operationBannersEdit` | 编辑轮播图 | `views/operation/banners/add.vue` |
| `/operation/feedback` | `operationFeedback` | 意见反馈 | `views/operation/feedback/index.vue` |
| `/operation/agreements` | `operationAgreements` | 协议管理 | `views/operation/agreements/index.vue` |
| **系统日志** `/system` | `system` | 布局 | `home.vue` |
| `/system/loginLogs` | `systemLoginLogs` | 登录日志 | `views/system/loginLogs/index.vue` |
| `/system/opLogs` | `systemOpLogs` | 操作日志 | `views/system/opLogs/index.vue` |
| **消息中心** `/messages` | `messages` | 布局 | `home.vue` |
| `/messages` | `messagesIndex` | 消息中心 | `views/messages/index.vue` |
