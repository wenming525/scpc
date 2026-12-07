# 路由注册 / 恢复规范

> 源码：`src/router/` · 返回：[路由索引](../router.md)

---

## 1. 文件职责

| 文件 | 职责 |
| --- | --- |
| `index.ts` | `createRouter`（Hash）、`beforeEach` 登录/权限守卫 |
| `routes.ts` | 全量静态路由表 |

---

## 2. 守卫逻辑（恢复时勿改乱序）

```
SKIP_LOGIN → 直接 next()
无 token 且非 /login → /login
to.meta.permiss 不在 permiss.key → /403
否则 next()
```

- Token：`getToken()`（cookie `tt_token`）
- 权限：`usePermissStore().key`
- 历史模式：`createWebHashHistory()`（地址带 `#`）

---

## 3. 业务板块注册模板

与侧栏菜单对齐规则：

1. **父路由** `path=/<板块>`，`component: Home`，`meta.title=板块名`
2. **子路由** `path` 去掉父级前缀后，须等于菜单项 `component`（面包屑靠它反查）
3. 详情/编辑等隐藏页：仍挂在同一父级下，一般不进侧栏

```ts
{
  path: '/org',
  name: 'org',
  meta: { title: '组织架构' },
  component: Home,
  children: [
    {
      path: 'sites',
      name: 'orgSites',
      meta: { title: '站点管理' },
      component: () => import('../views/org/sites/index.vue')
    },
    {
      path: 'sites/add',
      name: 'orgSitesAdd',
      meta: { title: '新增站点' },
      component: () => import('../views/org/sites/add.vue')
    }
  ]
}
```

### 命名约定

| 字段 | 规则 | 例 |
| --- | --- | --- |
| `path`（子） | 短路径，可多级 | `sites/details` |
| `name` | 板块驼峰 + 功能 | `orgSitesDetails` |
| `meta.title` | 中文，顶栏/标签用 | `站点详情` |
| `meta.typeKey` | 服务项类型（可选） | `dining` |

---

## 4. 特殊路由

| 类型 | 写法 |
| --- | --- |
| 根重定向 | `/` → `/login` |
| 登录/403 | 独立页，不用 Home |
| 消息中心 | `/messages` + children `''` |
| 服务嵌套 | `types` 用 `typesLayout`，编辑/详情排在嵌套前防抢匹配 |
| 404 | 最后 `/:pathMatch(.*)*` |

---

## 5. 新增路由 checklist

1. 在 `routes.ts` 对应板块 `children` 追加
2. 页面文件落到 `views/...`
3. 菜单 `component` 与子 path 对齐（后端 getRouters）
4. 按钮权限 path = 菜单 component（无前导 `/`）
5. 需要鉴权码时加 `meta.permiss`（少用，多数靠按钮级权限）
