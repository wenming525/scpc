# 仓库明细

> 源码：`src/store/` · [规范](./GUIDE.md) · [索引](../store.md)

---

## useCounterStore · `user.ts`

| 项 | 内容 |
| --- | --- |
| id | `useCounterStore` |
| 写法 | setup + **persist** |
| 职责 | 用户信息、菜单、按钮权限映射、登录态清理 |

### State

| 字段 | 类型 | 说明 |
| --- | --- | --- |
| `userInfo` | object | getInfo 的 user |
| `userMenu` | array | 侧栏菜单树（含前端插入的数据看板） |
| `menuButtons` | `Record<string,string[]>` | `component → 按钮中文名[]` |
| `count` | number | 遗留计数 |

### Actions

| 方法 | 说明 |
| --- | --- |
| `setUser` / `clearUser` | 写/清用户；clear 会 `sessionStorage.clear` + `removeToken` |
| `setUserMenu` / `setMenuButtons` | 同步 sessionStorage `menuList` / `menuButtons` |
| `buildMenuButtons` | 从 getRouters 递归抽 `meta.buttons[].menuName` |
| `fetchUserInfo` | 拉取当前用户信息 |
| `fetchUserMenu` | 拉取菜单路由树，并前置前端「数据看板」 |
| `fetchUserAndMenu` | 上述两者串联 |

### 使用方

登录页、侧栏、`utils/index` 权限函数、各页站点账号判断（`userInfo.stationId`）

---

## usePermissStore · `permiss.ts`

| 项 | 内容 |
| --- | --- |
| id | `permiss` |
| 写法 | Options |
| 职责 | 路由级权限 key；`v-permiss` 指令 |

### State / Actions

| 字段/方法 | 说明 |
| --- | --- |
| `key` | string[]，来自 session `ms_keys` |
| `defaultList` | admin/user 默认码表（历史） |
| `handleSet(val)` | 写入 key |

### 使用方

`router/index.ts` 守卫；`main.ts` 自定义指令

---

## useTagsStore · `tags.ts`

| 项 | 内容 |
| --- | --- |
| id | `tags` |
| 职责 | 顶栏多标签：`{ name, path, title }[]` |

### Actions

`setTagsItem` · `delTagsItem` · `clearTags` · `closeTagsOther` · `closeCurrentTag`

### 使用方

`components/common/tags.vue`

---

## sidebarStore · `sidebar.ts`

| 项 | 内容 |
| --- | --- |
| id | `sidebarStore` |
| persist | true |
| 职责 | 侧栏折叠、`fatherPath` |

### API

`collapse` · `handleCollapse()` · `fatherPath` · `setFatherPath(path)`

### 使用方

`sidebar.vue` / `header.vue`

---

## screenStore · `screen.ts`

| 项 | 内容 |
| --- | --- |
| id | `screenStore` |
| persist | true |
| 职责 | 大屏/统计筛选（运营商、场站、日期区间、车型等，历史字段名 yys/cz） |

### State

`yysId` · `czId` · `dateRange` · `diyDate` · `startDate` · `endDate` · `vehicleType` · `yyData`

看板新逻辑优先看 `views/stats/useStatsGlobal.ts`；本 store 仍可能被旧屏或其它页引用。
