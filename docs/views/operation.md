# 运营中心页面明细

> 源码：`src/views/operation/` · [规范](./PAGE_GUIDE.md) · [页面总览](../views.md)  
> 轮播/反馈/协议表单与交互 → [补文档清单 §2.4 §2.10 §9](../补文档清单.md)

---

## 轮播图 `/operation/banners`

| 项 | 内容 |
| --- | --- |
| 列表 | `banners/index.vue` |
| 表单 | `banners/add.vue`（新增/编辑） |
| 弹窗 | `detailsPop` |

### 结构

diyList；`searchList=[]`；无复杂筛选

### 顶栏

| 按钮 | 类型 | 行为 |
| --- | --- | --- |
| 新增轮播图 | img/plus | → `operationBannersAdd` |

### 行操作

详情(detailsPop) · 编辑 → Edit · 上架/下架 · 删除(delPop)

### 列

名称 · 跳转类型 · 状态 · 排序 · 添加人 · 添加时间

### 权限 path

`operation/banners`：新增轮播图 · 详情 · 编辑 · 上架/下架 · 删除  
详情弹窗内编辑按钮：`编辑`

---

## 意见反馈 `/operation/feedback`

| 项 | 内容 |
| --- | --- |
| 列表 | `feedback/index.vue` |
| 弹窗 | `detailsPop` · `replyPop` |

### 结构

diyList + tabs（状态）+ 统计

### 筛选

反馈类型 · 所属站点（站点账号隐藏） · 反馈时间

### 顶栏

导出

### 行操作

| 按钮 | 条件 |
| --- | --- |
| 详情 | 始终 → detailsPop |
| 回复 | status==0 → replyPop |

### 权限

`operation/feedback`：导出 · 详情 · 回复

---

## 协议管理 `/operation/agreements`

| 项 | 内容 |
| --- | --- |
| 文件 | `agreements/index.vue`（非 diyList） |
| 弹窗 | `previewPop`（如有预览） |

### 结构

1. 顶栏标题 +「保存草稿」「发布」
2. Tab：用户协议 / 隐私政策
3. 版本/状态条
4. `editorView` 富文本

### 按钮权限

| 按钮 | path |
| --- | --- |
| 保存草稿 | `operation/agreements` |
| 发布 | 同上 |

### 类型码

用户协议 = `1`，隐私政策 = `2`（与后端字典对齐时再确认）
