# 入口与资源规范

> 返回：[入口与资源索引](../assets.md)

---

## 1. 应用启动顺序（main.ts）

1. `createApp` + Pinia（含 persistedstate）
2. Router + Element Plus（large + zhCn）
3. 省市区插件 + provide `chinaAreaData`
4. 全局注册列表相关组件
5. Element Plus 图标全量注册
6. 腾讯地图脚本
7. `v-permiss` 指令
8. `rem.ts` 副作用引入
9. `app.mount`

恢复项目时勿漏：persistedstate、全局组件、`$utils`、地图 key 加载。

---

## 2. 环境变量

| 文件 | 用途 |
| --- | --- |
| `.env.development` | 本地 `VITE_API_BASE_API` |
| `.env.production` | 生产 API |

**禁止**把密钥、token、后端地址写进源码（request 里 clientId 为历史约定，新密钥走 env）。

---

## 3. 样式约定

| 路径 | 用途 |
| --- | --- |
| `assets/style/element-variables.scss` | Element 主题变量 |
| `assets/style/pagePulic.css` | 页面公共类（`pulic_*`） |
| `assets/style/pageCss/table-cell-tag.scss` | 列表 `dot-tag` |
| `assets/style/pageCss/site-pick.scss` | 站点选择相关 |
| `assets/style/icon.css` / `index.scss` | 图标与全局 |

列表页标签色：`tag-green` / `tag-red` / `tag-grey` / `tag-orange` / `tag-violet` / `tag-blue`。

---

## 4. 静态资源

| 目录 | 说明 |
| --- | --- |
| `assets/images/` | 占位图、按钮图、菜单图标素材 |
| `assets/font/` | DIN 系列 + ys.TTF |

图片引用：`import x from '@/assets/images/...'` 或模板 `@/assets/...`。  
接口相对路径图：`getFileUrl` / `placeholderImg`。

---

## 5. 常用命令

```bash
pnpm dev
pnpm buildDev
pnpm buildPro
```
