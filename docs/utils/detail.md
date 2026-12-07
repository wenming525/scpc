# Utils 明细

> 源码：`src/utils/` · [规范](./GUIDE.md) · [索引](../utils.md)

---

## request.ts · Axios 实例

| 项 | 内容 |
| --- | --- |
| baseURL | `VITE_API_BASE_API` |
| 请求头 | `clientId`（PC 客户端）；非白名单带 `Authorization: Bearer` |
| 白名单 | 登录前匿名接口（登录 / 验证码 / 公钥等，见源码常量） |
| 成功码 | `code == 0 \|\| 200` |
| 401 | 跳转 `/login`（除非 SKIP_LOGIN） |
| blob | 跳过 JSON code 校验 |
| 扩展 | `config.skipErrorMessage` 抑制统一错误 toast |

---

## index.ts · 通用方法

| 导出 | 说明 |
| --- | --- |
| `getPageButtonPermission` | 按钮权限 |
| `getPageToButton` / `getTabButton` / `findPageMenu` | 菜单树相关（兼容） |
| `joinApiUrl` / `getFileUrl` | API 根 + 相对路径；表格图片 |
| `placeholderImg` | 空图占位 |
| `getQueryParams` | 从 searchList 组查询对象 |
| `dayjsFormat` | 日期展示 |
| `downLoadExportFile` / `downloadFileByUrl` / `downloadStaticByPath` / `downloadBlob` | 下载 |
| `getDownloadUrl` / `notifyExportTaskSubmitted` | 导出任务提示（async / download） |

全局：`main.ts` → `$utils`

---

## token.ts

| 导出 | 说明 |
| --- | --- |
| `TOKEN_KEY` | `tt_token` |
| `getToken` | cookie；兼容旧 sessionStorage |
| `setToken` | 写 cookie + `EventBus.emit('set-token')` |
| `removeToken` | 清 cookie |

---

## menu.ts / menuIconUrls.ts

| 导出 | 说明 |
| --- | --- |
| `menuTitle` / `menuPath` | 标题、绝对 path |
| `visibleChildren` / `isMenuDir` / `firstLeafPath` / `collectMenuPaths` | 侧栏树 |
| `MENU_ICON_URLS` / `menuIconUrl` | Vite glob 预载图标 |

---

## crypto.ts

登录约定：

1. 16 字符 AES key → Base64 → RSA → 头 `encrypt-key`
2. password 单独 RSA
3. body AES-ECB-Pkcs7

| 导出 | 说明 |
| --- | --- |
| `createAesKey` | 随机 16 字符 |
| `aesKeyToBase64` | key → Base64 |
| `encryptRsaText` | RSA 文本（密码/改密） |
| `encryptRequestBody` | AES 加密 JSON |

---

## confirm.ts

`$confirm(message, title?, options?)` → Promise  
底层动态挂载 `delPop`。

常用 options：`delHeadTit` · `confirmText` · `isForm` · `labelName` · `validateForm`

---

## 其它

| 文件 | 说明 |
| --- | --- |
| `eventBus.ts` | 简易 EventEmitter；`set-token` / `refreshDownloadNum` 等 |
| `timeFormat.ts` | 默认导出时间格式化 |
| `money.ts` | `addThousandSep` |
| `rem.ts` | 根字号适配；`setRem` / `debounce` |
| `editorMediaStyle.ts` | 富文本 img/video/table 内联样式、工具栏配置 |
| `dialogSelectRowId.ts` | 弹窗勾选行主键解析 |
| `mapData.js` | echarts 地图 GeoJSON |
| `jsencrypt.min.js` | 本地 RSA（main 引入） |
