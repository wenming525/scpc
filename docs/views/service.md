# 服务配置页面明细

> 源码：`src/views/service/` · [规范](./PAGE_GUIDE.md) · [页面总览](../views.md)  
> 服务项表单字段 / 点餐·咖啡·洗衣差异 / 次卡 → [补文档清单 §2.5 §5](../补文档清单.md)

---

## 服务类型卡片 `/service/types`

| 项 | 内容 |
| --- | --- |
| 文件 | `types/index.vue` |
| 布局 | `types/components/typesLayout.vue` 嵌套子路由 |
| 状态 | `serviceTypesStore.ts` |
| 类型 | 卡片网格（非 diyList） |

### 结构

1. 顶栏「选择类型」
2. 站点下类型卡片网格（取单时段、服务项统计）
3. 卡片点击进商品列表；底栏编辑/删除

### 按钮权限（path=`service/types`）

| 按钮 | 位置 |
| --- | --- |
| 选择类型 | 顶栏 |
| 详情 | 进入卡片/列表 |
| 编辑 | 卡片底栏 / typeShell |
| 删除 | 卡片底栏 / typeShell |
| 启用 / 停用 | typeShell |

### 关联弹窗

`typePop` · `groupPop` · `optPop` · `tagPop` · `detailsPop` · `codeRule` · `typeShell`

---

## 服务项列表 `/service/types/{dining|coffee|laundry|generic}`

| 项 | 内容 |
| --- | --- |
| 文件 | `types/itemIndex.vue`（多类型共用） |
| 类型 | diyList + 导入 |

### 顶栏 buttonList

| 按钮 | 行为 |
| --- | --- |
| 导入 | importPop |
| 导出 | 按筛选/勾选导出 |
| 新增服务 | → 对应 `*Add` 路由 |
| 批量上架 / 批量下架 | 批量改状态 |

### 行操作

详情 · 编辑 · 上架(仅下架行) · 下架(仅上架行) · 删除(仅下架行)

### 列概要

selection · 编号 · 商品名称 · 服务类型 · 服务参数/价格 · 是否次卡 · 每日库存 · 状态 · 所属站点 · 添加时间

---

## 服务项编辑 `/service/types/*/add|edit`

| 项 | 内容 |
| --- | --- |
| 文件 | `types/itemEdit.vue` |
| 类型 | 表单页；`meta.typeKey` 区分 dining/coffee/laundry/generic |

保存后返回对应 listPath

---

## 服务详情 `/service/types/details`

| 项 | 内容 |
| --- | --- |
| 文件 | `types/details.vue` |
| 类型 | 详情；可跳编辑 |

---

## 类型管理 `/service/typeManage`

| 项 | 内容 |
| --- | --- |
| 列表 | `typeManage/index.vue` |
| 弹窗 | `addPop` · `tipPop` |

### 筛选

类型名称

### 顶栏

新增类型 → addPop

### 行操作

编辑 · 停用/启用 · 删除

### 列

类型 ID · 类型名称 · 说明 · 添加人 · 添加时间 · 状态
