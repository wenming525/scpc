# 公共组件规范

> 源码：`src/components/` · 返回：[组件索引](../components.md)

---

## 1. 全局注册（main.ts）

以下可直接在模板用标签，无需 import：

`diyList` · `delPop` · `data-time` · `numInput` · `videoFile` · `fuJianFile` · `wenJianDiv` · `pdfPop` · `treeGs` · `qTip` · `operateBtn`

其余（`importPop`、`editorView`、`getPosition`、echarts 等）**按需 import**。

---

## 2. 列表页优先复用

| 需求 | 组件 |
| --- | --- |
| 筛选+表+按钮+分页 | `diyList` |
| 删除确认 | `delPop` 或 `$confirm` |
| 导入 | `importPop` |
| 导出按钮样式 | buttonList `type:'icon', icon:'Download'` 或 `operateBtn` |
| 状态圆点 | CSS `dot-tag` + `table-cell-tag.scss` |
| 问号说明 | `qTip` / 列 `tip` |

---

## 3. 新增公共组件 checklist

1. 确认现有组件不能覆盖
2. `<script setup lang="ts">`；props 用类型 + 默认值
3. 样式 scoped；确需全局再进 `assets/style`
4. 若多页复用且简单 → 考虑 `main.ts` 全局注册
5. 写入 `docs/components/` 对应明细

---

## 4. 布局组件勿随意改

`common/home.vue` 是业务父路由 `component`；改结构会影响全部后台页。  
侧栏菜单数据来自 `useCounterStore().userMenu`。
