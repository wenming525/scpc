# 系统日志页面明细

> 源码：`src/views/system/` · [规范](./PAGE_GUIDE.md) · [页面总览](../views.md)

---

## 登录日志 `/system/loginLogs`

| 项 | 内容 |
| --- | --- |
| 文件 | `loginLogs/index.vue` |
| 类型 | diyList（只读 + 导出） |

### 筛选

登录账号 · 登录时间(dataTime) · 登录结果

### 顶栏

导出

### 行操作

无

### 列

selection · 登录时间 · 登录账号 · 登录 IP · 登录结果 · 终端/浏览器

---

## 操作日志 `/system/opLogs`

| 项 | 内容 |
| --- | --- |
| 文件 | `opLogs/index.vue` |
| 类型 | diyList（只读 + 导出） |

### 筛选

操作人 · 操作模块 · 操作时间

### 顶栏

导出

### 行操作

无

### 列

selection · 操作时间 · 操作人 · 操作模块 · 操作内容 · 操作 IP
