# 数据看板页面明细

> 源码：`src/views/stats/` · [规范](./PAGE_GUIDE.md) · [页面总览](../views.md)  
> 三页指标 / 图表 / 排行口径 → [补文档清单 §6](../补文档清单.md)

---

## 看板入口 `/stats/ops|uf|rank`

| 项 | 内容 |
| --- | --- |
| 文件 | `index.vue`（三路由共用） |
| 状态 | `useStatsGlobal.ts` |
| 样式 | `stats-common.scss` |
| 类型 | 特殊页（非 diyList） |

### 结构

1. **统计周期条**：今日/近7日/近30日/自定义 + 日期文案 +「刷新数据」
2. **分区导航**：经营数据 / 用户与反馈 / 销售排行（路由切换）
3. **Panel**：`OpsPanel` / `UfPanel` / `RankPanel`（`v-if` 切换重挂载）

### 按钮

| 按钮 | 行为 |
| --- | --- |
| 刷新数据 | `bumpRefresh()` + 成功提示 |
| 周期切换 | `setRange`；自定义未选日期会 warning |

### 子组件

| 文件 | 说明 |
| --- | --- |
| `OpsPanel.vue` | 经营数据图表/表格 |
| `UfPanel.vue` | 用户与反馈 |
| `RankPanel.vue` | 销售排行 |
| `TypePick.vue` | 类型筛选 |

### 路由

| path | name | Panel |
| --- | --- | --- |
| `/stats/ops` | statsOps | OpsPanel |
| `/stats/uf` | statsUf | UfPanel |
| `/stats/rank` | statsRank | RankPanel |
