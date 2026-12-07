# Pinia 仓库规范

> 源码：`src/store/` · 返回：[仓库索引](../store.md)

---

## 1. 用法约定

- 组合式：`defineStore('id', () => { ... })`（user / sidebar / screen）
- Options：`defineStore('id', { state, getters, actions })`（tags / permiss）
- 持久化：`persist: true`（依赖 `pinia-plugin-persistedstate`，在 `main.ts` 注册）
- 页面内：`const store = useCounterStore()`，勿另起 axios/用户态

---

## 2. 新增 Store checklist

1. `src/store/xxx.ts` 导出 `useXxxStore` / `xxxStore`
2. 需要刷新保留 → `persist: true`
3. 写入 `docs/store/` 明细（state / actions / 谁在用）
4. 不要在 store 里硬编码密钥；接口走 `@/api` 的 `request`

---

## 3. 与权限的关系

| 数据 | 所在 | 用途 |
| --- | --- | --- |
| `userMenu` | user | 侧栏菜单 |
| `menuButtons` | user | `getPageButtonPermission(path, name)` |
| `permiss.key` | permiss | 路由 `meta.permiss` / `v-permiss` |
| token | cookie（非 store） | 路由守卫 |

登录后典型顺序：`setToken` → `fetchUserAndMenu()`（getInfo + getRouters）
