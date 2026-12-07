# 页面索引

> 源码：`src/views/`  
> 返回：[项目总索引](./PROJECT_INDEX.md) · 关联：[路由](./router.md)

---

## 使用说明

| 文档 | 用途 |
| --- | --- |
| [新增/恢复页面规范](./views/PAGE_GUIDE.md) | diyList 骨架、按钮权限、确认删除、新页面 checklist |
| [订单中心](./views/business.md) | 订单列表 / 报表 |
| [组织架构](./views/org.md) | 站点 / 员工 / 角色 |
| [运营中心](./views/operation.md) | 轮播 / 反馈 / 协议 |
| [服务配置](./views/service.md) | 服务类型 / 服务项 / 类型管理 |
| [用户中心](./views/user.md) | 用户列表 / 详情 |
| [系统日志](./views/system.md) | 登录日志 / 操作日志 |
| [消息中心](./views/messages.md) | 消息列表 |
| [数据看板](./views/stats.md) | 经营 / 用户反馈 / 排行 |
| [登录与错误页](./views/login.md) | 登录 / 403 / 404 |

每份模块明细含：**结构、筛选、顶栏按钮、行操作、表格列、权限名**（不含后端接口地址），用于恢复页面格式。

---

## 页面清单速查

### 登录 / 错误

| 路径 | 说明 |
| --- | --- |
| `login/index.vue` | 登录 |
| `login/403.vue` | 无权限 |
| `login/404.vue` | 未找到 |
| `login/components/forgotPop.vue` | 忘记密码弹窗 |

### 数据看板 `stats/`

| 路径 | 说明 |
| --- | --- |
| `index.vue` | 看板入口 |
| `useStatsGlobal.ts` | 全局周期状态 |
| `components/OpsPanel.vue` | 经营数据 |
| `components/UfPanel.vue` | 用户与反馈 |
| `components/RankPanel.vue` | 销售排行 |
| `components/TypePick.vue` | 类型选择 |

### 订单中心 `business/`

| 路径 | 说明 |
| --- | --- |
| `orders/index.vue` | 订单列表 |
| `orders/components/detailPop.vue` | 订单详情弹窗 |
| `orders/components/verifyPop.vue` | 核销确认 |
| `reports/index.vue` | 订单报表 |

### 用户中心 `user/`

| 路径 | 说明 |
| --- | --- |
| `users/index.vue` | 用户管理 |
| `users/details.vue` | 用户详情 |

### 服务配置 `service/`

| 路径 | 说明 |
| --- | --- |
| `types/index.vue` | 服务类型卡片 |
| `types/details.vue` | 服务详情 |
| `types/itemIndex.vue` | 服务项列表 |
| `types/itemEdit.vue` | 服务项编辑 |
| `types/components/*` | 布局/弹窗/局部 store |
| `typeManage/index.vue` | 类型管理 |

### 组织架构 `org/`

| 路径 | 说明 |
| --- | --- |
| `sites/index\|add\|details.vue` | 站点 CRUD |
| `employees/index\|add\|details.vue` | 员工 CRUD |
| `siteEmployees/index\|add.vue` | 站点员工 |
| `roles/index\|perms.vue` | 角色与权限 |
| `siteRoles/index.vue` | 站点角色 |

### 运营中心 `operation/`

| 路径 | 说明 |
| --- | --- |
| `banners/index\|add.vue` | 轮播图 |
| `feedback/index.vue` | 意见反馈 |
| `agreements/index.vue` | 协议管理 |

### 系统 / 消息

| 路径 | 说明 |
| --- | --- |
| `system/loginLogs/index.vue` | 登录日志 |
| `system/opLogs/index.vue` | 操作日志 |
| `messages/index.vue` | 消息中心 |
