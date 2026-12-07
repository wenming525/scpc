# 用户中心页面明细

> 源码：`src/views/user/` · [规范](./PAGE_GUIDE.md) · [页面总览](../views.md)

---

## 用户管理 `/user/users`

| 项 | 内容 |
| --- | --- |
| 列表 | `users/index.vue` |
| 详情 | `users/details.vue` |
| 类型 | diyList + tabs/统计 + delPop |

### 筛选

姓名/手机号 · 状态 · 常用站点

### 顶栏

| 按钮 | 行为 |
| --- | --- |
| 批量导出 | 按筛选/勾选导出 |

### 行操作

| 按钮 | 条件 |
| --- | --- |
| 详情 | → `userUsersDetails` |
| 禁用 | status==0 |
| 启用 | status==1 |
| 删除 | delPop（通常仅禁用可删，详情页有更严限制） |

### 权限 path

`user/users`：批量导出 · 详情 · 禁用 · 启用 · 删除

---

## 用户详情 `/user/users/details`

| 项 | 内容 |
| --- | --- |
| 文件 | `users/details.vue` |
| 类型 | 详情页 + 关联订单表 + 订单 detailPop |

### 顶栏按钮（canBtn）

| 按钮 | 条件 |
| --- | --- |
| 禁用用户 / 启用用户 | 按当前状态 |
| 删除用户 | 仅禁用状态可点；启用时 disabled + tip |

### 结构

1. 用户基础信息卡
2. 关联订单筛选/表格
3. 订单「查看详情」→ 复用 `business/orders/detailPop`（权限 `business/orders` · `查看详情`）
