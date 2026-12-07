# 登录 / 错误页明细

> 源码：`src/views/login/` · [规范](./PAGE_GUIDE.md) · [页面总览](../views.md)

---

## 登录 `/login`

| 项 | 内容 |
| --- | --- |
| 文件 | `index.vue` |
| 弹窗 | `forgotPop.vue` 忘记密码 |
| 类型 | 独立全屏页（无 Home 布局） |

### 结构要点

- 账号密码登录；密码 RSA 加密（`utils/crypto.ts`）
- 登录成功拉用户信息/菜单后进 `/stats/ops`
- 忘记密码走 forgotPop

### 相关能力

Token：`utils/token.ts`  
加密：`utils/crypto.ts`（先取公钥再加密）

---

## 403 `/403`

| 项 | 内容 |
| --- | --- |
| 文件 | `403.vue` |
| 说明 | 无权限页；路由守卫 `meta.permiss` 不通过时进入 |

---

## 404 `/:pathMatch(.*)*`

| 项 | 内容 |
| --- | --- |
| 文件 | `404.vue` |
| 说明 | 未匹配路由兜底 |
