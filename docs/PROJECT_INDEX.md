# 天泰商城 PC 管理端 · 项目索引

> 技术栈：Vue 3 + TypeScript + Vite + Pinia + Element Plus + Vue Router（Hash）  
> 源码根目录：`src/`（本索引不含 `mock`）

**普通人 / 产品视角（菜单地图、页面能做什么、业务流程）** → [PRODUCT.md](./PRODUCT.md)

**从零 / Mock 验收补齐（字段、状态机、看板、表单；对照原型填写）** → [补文档清单.md](./补文档清单.md) · [模板](./补文档清单模板.md)

各分类均含：**入口索引 → GUIDE/规范 → 明细**，用于快速恢复项目格式。

## 分类索引

| 文档 | 对应源码 | 规范 / 明细 |
| --- | --- | --- |
| [路由](./router.md) | `src/router/` | [GUIDE](./router/GUIDE.md) |
| [页面](./views.md) | `src/views/` | [PAGE_GUIDE](./views/PAGE_GUIDE.md) + 各模块 md |
| [仓库](./store.md) | `src/store/` | [GUIDE](./store/GUIDE.md) · [明细](./store/detail.md) |
| [Utils](./utils.md) | `src/utils/` | [GUIDE](./utils/GUIDE.md) · [明细](./utils/detail.md) |
| [API](./api.md) | `src/api/` | [GUIDE](./api/GUIDE.md) · [明细](./api/detail.md) |
| [公共组件](./components.md) | `src/components/` | [GUIDE](./components/GUIDE.md) · [明细](./components/detail.md) |
| [Types](./types.md) | `src/types/` | [明细](./types/detail.md) |
| [Constants](./constants.md) | `src/constants/` | [明细](./constants/detail.md) |
| [入口与资源](./assets.md) | `src/assets/` 等 | [GUIDE](./assets/GUIDE.md) |

## 源码目录总览

| 目录 | 说明 |
| --- | --- |
| `src/views/` | 业务页面 |
| `src/router/` | 路由定义与守卫 |
| `src/store/` | Pinia 仓库 |
| `src/utils/` | 工具函数 |
| `src/api/` | 接口请求封装 |
| `src/components/` | 公共组件 |
| `src/types/` | TS 类型声明 |
| `src/constants/` | 常量 |
| `src/assets/` | 样式 / 图片 / 字体 |
