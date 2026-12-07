# Utils 使用 / 恢复规范

> 源码：`src/utils/` · 返回：[Utils 索引](../utils.md)

---

## 1. 分层

| 层 | 文件 | 勿重复造 |
| --- | --- | --- |
| HTTP 实例 | `request.ts` | 禁止再 `axios.create` |
| 业务请求封装 | `@/api` 的 `request` | 页面只调 api，不直接打 instance（除 RSA 公钥等特例） |
| 权限 / 下载 / URL | `index.ts` | 按钮权限、文件 URL、导出提示 |
| 登录态 | `token.ts` | cookie `tt_token` |
| 加密 | `crypto.ts` | 登录/改密 RSA+AES |
| 确认框 | `confirm.ts` → delPop | 启停/处理确认 |

---

## 2. 权限调用

```ts
import { getPageButtonPermission } from '@/utils/index'

// path = 菜单 component，无前导 /
getPageButtonPermission('business/orders', '处理')
```

- 数据来源：`useCounterStore().menuButtons`
- 「批量处理」会同时比对「批量处理」与去掉「批量」后的「处理」

---

## 3. 新增工具 checklist

1. 先搜 `src/utils` / `utils/index.ts` 是否已有
2. 单文件单一职责；导出命名小驼峰
3. 需要全局挂载时在 `main.ts`：`app.config.globalProperties.$utils`
4. 补 `docs/utils/` 明细一行说明
