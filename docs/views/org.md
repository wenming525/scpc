# 组织架构页面明细

> 源码：`src/views/org/` · [规范](./PAGE_GUIDE.md) · [页面总览](../views.md)  
> 站点/员工/站点员工表单与设备弹窗 → [补文档清单 §2.1～2.3 §3](../补文档清单.md)

---

## 站点管理 `/org/sites`

| 项 | 内容 |
| --- | --- |
| 列表 | `sites/index.vue` |
| 表单 | `sites/add.vue`（新增/编辑） |
| 详情 | `sites/details.vue` |
| 弹窗 | `devicePop` 设备；`bindDevicePop`；复用 `employees/pwdPop` |
| 配置 | `sites/data.ts` |

### 列表 · 筛选

站点信息(kw/input) · 状态(select)

### 列表 · 顶栏

| 按钮 | 行为 |
| --- | --- |
| 导出 | 按筛选/勾选导出 |
| 新增站点 | → `orgSitesAdd` |

### 列表 · 行操作

| 按钮 | 行为 |
| --- | --- |
| 详情 | → `orgSitesDetails` |
| 编辑 | → `orgSitesEdit` |
| 重置密码 | pwdPop（RSA 加密提交） |
| 设备 | devicePop |
| 禁用/启用 | $confirm 后改状态 |

### 详情按钮权限

`org/sites`：`设备` · `编辑`

---

## 员工管理 `/org/employees`

| 项 | 内容 |
| --- | --- |
| 列表 | `employees/index.vue`（含导入 templateFileName） |
| 表单 | `employees/add.vue` |
| 详情 | `employees/details.vue` |
| 弹窗 | `pwdPop` |
| 配置 | `employees/data.ts` |

### 筛选

员工信息 · 角色 · 状态

### 顶栏

新增员工 → `orgEmployeesAdd`（导入由 diyList/import 能力提供）

### 行操作

详情 · 编辑 · 重置密码 · 禁用/启用  
（`userId==1` 超管行隐藏全部操作）

### 详情按钮

`重置密码` · `编辑`（path：`org/employees`）

---

## 站点员工 `/org/siteEmployees`

| 项 | 内容 |
| --- | --- |
| 列表 | `siteEmployees/index.vue` |
| 表单 | `siteEmployees/add.vue` |
| 详情 | 复用 `employees/details.vue`（路由 `orgSiteEmployeesDetails`） |

### 筛选

员工信息 · 所属站点（站点账号隐藏） · 状态

### 顶栏

新增站点员工

### 行操作

详情 · 编辑 · 重置密码 · 禁用/启用

---

## 角色权限 `/org/roles`

| 项 | 内容 |
| --- | --- |
| 列表 | `roles/index.vue` |
| 权限页 | `roles/perms.vue` |
| 弹窗 | `addPop` 新增/编辑角色 |
| 配置 | `roles/data.ts` |

### 顶栏

新增角色 → addPop

### 行操作

| 按钮 | 条件 |
| --- | --- |
| 配置权限 | 非内置 → `orgRolesPerms` |
| 编辑 | 非内置 → addPop |
| 删除 | 非内置 → delPop |

### 权限页按钮

`配置权限` / `编辑权限`（`org/roles`；站点角色带 `?site=1` 时 path 切 `org/siteRoles`）

---

## 站点角色 `/org/siteRoles`

结构同角色列表，差异：

- 顶栏：新增站点角色
- 行操作：配置/查看权限（`permission: '配置权限'`）· 编辑 · 删除（内置站点管理员限制）
- 筛选：角色名称
