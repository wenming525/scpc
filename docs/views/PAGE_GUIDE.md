# 新增 / 恢复页面规范

> 用于快速恢复本项目列表页、表单页、详情页的统一格式。  
> 返回：[页面索引](../views.md)

---

## 1. 页面类型

| 类型 | 典型路径 | 结构要点 |
| --- | --- | --- |
| **列表页** | `xxx/index.vue` | 优先用 `diy-list`；筛选 + 顶栏按钮 + 表格 + 行操作 |
| **表单页** | `xxx/add.vue`（新增/编辑共用） | `el-card` + 表单 + 底部取消/保存；`route.query.id` 区分编辑 |
| **详情页** | `xxx/details.vue` | 信息卡片 + 操作按钮；部分含关联列表 |
| **弹窗页** | `components/*Pop.vue` | `v-if` 控制挂载；`v-model` 显隐；确认后 `@confirm` / 刷新列表 |
| **特殊页** | 看板 / 协议 / 消息 / 卡片网格 | 不套 diyList，按各自结构 |

---

## 2. 列表页标准骨架（diyList）

```vue
<template>
  <div class="xxx-page">
    <diy-list
      ref="listRef"
      :tableData="tableData"
      :total="total"
      :serverPaging="true"
      :setDiy="false"
      :showSearchLabel="true"
      :searchList="searchList"
      :buttonList="buttonList"
      :tableList="tableList"
      :operationList="operationList"
      :onSearch="handleSearch"
      :onReset="handleReset"
      :onPageChange="handlePageChange"
      :onSelectionChange="(rows: any[]) => (selectedRows = rows)"
    >
      <template #diytemplate="{ row, col }">
        <!-- 自定义列：dot-tag / 双行 cell / 金额等 -->
      </template>
    </diy-list>

    <!-- 删除确认 -->
    <delPop v-if="isDelPop" ... @confirm="delConfirm" @close="isDelPop = false" />
    <!-- 其它弹窗按需 -->
  </div>
</template>
```

### 必配数据

| 配置 | 说明 |
| --- | --- |
| `searchList` | 筛选项：`input` / `select` / `dataTime` / `dateTime` / `twoinput` |
| `buttonList` | 顶栏按钮；`name` 即权限名（diyList 内部按 `getPageButtonPermission` 过滤） |
| `tableList` | 列：`selection` / 普通 / `diytemplate` |
| `operationList` | 行操作；`name` 或 `permission` 对权限；`show(row)` 控制显隐 |
| `page` | `{ pageNum, pageSize }` + `serverPaging` |
| `getList` | `request(url, 'GET', para)` → `tableData` / `total` |

### 可选增强

| 配置 | 场景 |
| --- | --- |
| `tabs` + `activeTab` + `onTabChange` | 状态 Tab（订单、反馈等） |
| `statList` | 顶部统计卡片 |
| `importPop` + `templateFileName` | 导入（员工、服务项） |
| `request.download` | 导出；勾选行主键拼逗号串 |

---

## 3. 按钮与权限约定

1. **权限 path**：与路由 component 一致，无前导 `/`，如 `business/orders`、`org/sites`
2. **校验**：`getPageButtonPermission(pagePath, '按钮中文名')`
3. **diyList 自动过滤**：`buttonList` / `operationList` 的 `name`（或 `permission`）与菜单按钮中文名一致
4. **动态文案**：`name: (row) => row.status == 0 ? '禁用' : '启用'`，权限仍按对应名校验；若展示名与权限名不同，用 `permission: '配置权限'`
5. **批量按钮**：菜单常配「处理」；前端按钮可写「批量处理」，工具会去「批量」前缀比对

### 顶栏按钮常见写法

```ts
{ name: '新增xxx', onClick: add }                          // 主按钮
{ name: '导出', type: 'icon', icon: 'Download', onClick } // 图标按钮
{ name: '导入', type: 'icon', icon: 'Upload', onClick }
{ name: '新增轮播图', type: 'img', icon: 'plus', onClick } // 图片图标
```

### 行操作常见写法

```ts
{ name: '详情', onClick: (row) => detail(row) }
{ name: '编辑', onClick: (row) => edit(row) }
{ name: '删除', onClick: (row) => askDel(row) }
{ name: (row) => ..., show: (row) => ..., onClick }
```

---

## 4. 确认 / 删除交互

| 场景 | 组件 |
| --- | --- |
| 简单确认（启停、处理） | `$confirm(说明, 问题标题, { delHeadTit, confirmText })` |
| 删除不可恢复 | `delPop`：`delHeadTit` + `delTitle` + `delText` |
| 需填原因（取消订单） | `$confirm` 带输入项配置 |
| 核销确认 | `verifyPop`（基于 delPop plain） |

---

## 5. 新增完整业务页清单

按顺序做完即可对齐本项目格式：

1. **路由** `src/router/routes.ts`  
   - 父级 `/模块` + `Home`  
   - children：`path` 与菜单 component 一致；`name` 驼峰；`meta.title`
2. **列表页** `views/模块/功能/index.vue`（按上文骨架）
3. **表单页**（如需）`add.vue`：新增/编辑同页，`query.id`
4. **详情页**（如需）`details.vue`
5. **弹窗** 放 `components/`，命名 `xxxPop.vue`
6. **权限按钮名** 与后端菜单按钮中文名对齐（见各模块明细）
7. **样式**：列表标签复用 `@/assets/style/pageCss/table-cell-tag.scss`；`dot-tag` + `tag-green/red/grey/...`
8. **站点账号**：筛选项里「所属站点」常按账号隐藏；列表请求补 `stationId`

---

## 6. 表单页惯例

- 顶部返回 / 标题；底部「取消」→ `router.push` 列表；「保存」走统一 `request`
- 编辑：`onMounted` 用 `route.query.id` 拉详情回填
- 密码类提交：先取公钥，再 `encryptRsaText`
- 富文本：`editorView`；发布前确认用 `$confirm`

---

## 7. 详情页惯例

- 顶栏：返回 + 业务按钮（编辑 / 启停 / 删除），`v-if="canBtn('xxx')"`
- 主体：信息分组卡片；关联数据用表格或嵌套弹窗
- 删除后 / 返回：显式 `router.push` 列表路由

---

## 8. 请求约定（不写死后端 path）

- 统一：`import { request } from '@/api'`，具体 URL 以后端契约 / 联调为准
- 列表：`res.rows` + `res.total`；详情：`res.data`
- 勾选导出：主键数组用 `.join(',')`，勿传 JS 数组
- 时间区间：常用 `params: { beginTime, endTime }`
