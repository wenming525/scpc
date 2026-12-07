# 公共组件明细

> 源码：`src/components/` · [规范](./GUIDE.md) · [索引](../components.md)

---

## 布局 common/

| 组件 | 职责 | 关键依赖 |
| --- | --- | --- |
| `home.vue` | 后台壳：侧栏+顶栏+tags+router-view | sidebar/header/tags |
| `header.vue` | 顶栏用户/消息入口 | user store、messages |
| `sidebar.vue` | 侧栏菜单 | userMenu、menu.ts、menuIconUrls |
| `tags.vue` | 多标签 | tags store |

---

## diyList.vue / diyList.ts

**职责**：标准后台列表。

### 核心 Props

| Prop | 说明 |
| --- | --- |
| `searchList` | 筛选项（input/select/dataTime/dateTime/twoinput） |
| `buttonList` | 顶栏按钮（自动按权限过滤） |
| `tableList` | 列配置 |
| `operationList` | 行操作（`name`/`permission`/`show`） |
| `tableData` / `total` | 数据 |
| `serverPaging` | 服务端分页 |
| `tabs` / `activeTab` / `statList` | Tab 与统计卡 |
| `setDiy` | 自定义列 |
| `showSearchLabel` | 是否显示筛选项 label |
| `onSearch` / `onReset` / `onPageChange` / `onTabChange` / `onSelectionChange` | 回调 |

### 插槽

`#diytemplate="{ row, col }"` · `#topdiyContent`

### 类型导出

`SearchItem` · `ButtonItem` · `TableItem` · `OperationItem` · `ColTip`（见组件内）

### 权限

按钮/行操作展示名（或 `permission`）→ `getPageButtonPermission(当前路由对应 component, name)`

---

## delPop.vue

| Prop | 说明 |
| --- | --- |
| `delHeadTit` | 对话框标题 |
| `delTitle` / `delText` | 主文案 / 说明 |
| `isForm` / `labelName` / `validateForm` | 备注输入 |
| `plain` | 简洁模式（核销等） |
| `confirmText` / `popWidth` | 按钮文案、宽度 |

事件：`@confirm` · `@close`  
命令式：`$confirm`（utils/confirm）

---

## 导入导出 importZj/

| 组件 | 说明 |
| --- | --- |
| `importPop.vue` | 下载模板 + 上传 xls/xlsx；`importDataUrl`；结果预览 |
| `exportPop.vue` | 导出弹窗（较少页使用） |
| `operateBtn.vue` | 导入/导出组合按钮（全局注册） |

列表页常见：`diyList` 配 `templateFileName` + 顶栏「导入」打开 `importPop`。

---

## 图表 echartZj/

| 组件 | 说明 |
| --- | --- |
| `lineEchart.vue` | 折线 |
| `pieEchart.vue` | 饼图 |

附带 `.md` 说明文件；看板 Panel 内使用。

---

## 表单 / 媒体杂项

| 组件 | 说明 |
| --- | --- |
| `editorView.vue` | 富文本（协议等）；`setContent` / excludeKeys |
| `dataTime.vue` | 起止日期（全局 `data-time`） |
| `TimeSelect.vue` | 时间选择 |
| `numInput.vue` | 数字输入 |
| `treeGs.vue` | 树选择 |
| `qTip.vue` | 问号提示 |
| `setDiyTable.vue` | 自定义列配置 UI |
| `getPosition.vue` | 腾讯地图选点 |
| `videoFile.vue` / `fuJianFile.vue` / `wenJianDiv.vue` | 视频/附件/文件展示 |
| `pdfPop.vue` | PDF 预览 |
