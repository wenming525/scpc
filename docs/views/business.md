# 订单中心页面明细

> 源码：`src/views/business/` · [规范](./PAGE_GUIDE.md) · [页面总览](../views.md)  
> 状态机 / 详情弹窗 / 批量规则补齐 → [补文档清单 §1 §3](../补文档清单.md)

---

## 订单列表 `/business/orders`

| 项 | 内容 |
| --- | --- |
| 文件 | `orders/index.vue` |
| 类型 | 列表（diyList + tabs + statList） |
| 弹窗 | `detailPop` 详情；`verifyPop` 核销；`delPop` 删除 |

### 结构

1. 顶部统计 `statList`（各状态数量）
2. Tab 状态筛选 `tabs`
3. 搜索区 + 顶栏按钮 + 表格 + 行操作
4. 自定义列：类型标签、次卡、状态（含有效期/取消原因/核销人）、下单人双行、金额

### 筛选 searchList

| name | key | type |
| --- | --- | --- |
| 订单信息 | kw | input |
| 订单类型 | type | select |
| 是否次卡商品 | card | select |
| 所属站点 | site | select（站点账号隐藏） |
| 下单时间 | begin/end | dataTime |

### 顶栏按钮 buttonList

| 按钮 | 权限名 | 行为 |
| --- | --- | --- |
| 批量处理 | 批量处理 → 处理 | 勾选待处理订单批量处理 |
| 批量完成 | 批量完成 → 完成 | 勾选处理中订单批量完成 |
| 批量导出 | 批量导出 | 按筛选/勾选导出 |

### 行操作 operationList

| 按钮 | 显示条件 | 行为 |
| --- | --- | --- |
| 查看详情 | 始终 | 打开 detailPop |
| 处理 | status==1 | $confirm 后处理 |
| 取消订单 | status==0/1 | $confirm（可填原因）后取消 |
| 完成 | status==2 | $confirm 后完成 |
| 核销 | status==3/4 | verifyPop |
| 删除 | status==6 | delPop |

### 表格列

selection · 订单编号 · 所属站点 · 订单类型 · 是否次卡 · 商品明细 · 订单金额 · 订单状态 · 下单人 · 下单时间 · 备注

### 权限页 path

`business/orders`  
详情弹窗按钮：处理 / 完成 / 核销 / 取消订单 / 删除 / 查看详情

---

## 订单报表 `/business/reports`

| 项 | 内容 |
| --- | --- |
| 文件 | `reports/index.vue` |
| 类型 | 列表（diyList + statList，无行操作） |

### 筛选

统计时间(dataTime) · 所属站点 · 商品类型 · 是否次卡

### 顶栏按钮

| 按钮 | 行为 |
| --- | --- |
| 导出数据 | 按筛选/勾选导出 |

### 权限

导出走本页按钮名；点商品看详情依赖 `business/orders` · `查看详情`
