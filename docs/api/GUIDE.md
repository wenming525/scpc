# API 封装规范

> 源码：`src/api/` · 返回：[API 索引](../api.md)  
> **不在文档中固化后端 path**；URL 以后端契约 / 联调为准。

---

## 1. 原则

- **不要**按业务拆一堆 api 文件；统一用 `request` / `importExcelData`
- 底层实例只在 `utils/request.ts`
- 页面：`import { request } from '@/api'`

---

## 2. 方法一览

| 方法 | 传参位置 | 场景 |
| --- | --- | --- |
| `request(url, method, data)` | GET→params，其它→body | 通用 |
| `request.get/post/put/delete` | 同上 | 语法糖 |
| `request.postParams` | **仅 query** | Spring `@RequestParam` POST |
| `request.putParams` | **仅 query** | Spring `@RequestParam` PUT |
| `request.download` | POST + query，blob | 导出直下 |
| `importExcelData(path, file, extra?)` | multipart | Excel 导入（跳过统一错误 toast） |

---

## 3. 导出约定（恢复格式必看）

```ts
const para: Record<string, any> = { /* 筛选 */ }
if (selectedRows.value.length) {
  para.ids = selectedRows.value.map((r) => r.id).join(',') // 勿传数组
}
request.download(exportUrl, para) // exportUrl 联调时再填
```

- 时间区间常：`para.params = { beginTime, endTime }`
- 空值不要塞进 query（download 内会 normalize）

---

## 4. 导入约定

```ts
import { importExcelData } from '@/api'
// 或通过 importPop 的 importDataUrl（联调填写）
```

`importPop` 内部走 `importExcelData`；`skipErrorMessage: true`，结果页自己展示成功/失败行。

---

## 5. 联调 checklist

1. 确认 method 与后端一致（列表多为 GET）
2. 数组主键 → 逗号串
3. 导出用 `request.download`，勿自写 a 标签拼 token（除非静态模板）
4. 改密/登录类密码字段走 `encryptRsaText`
5. 业务错误已在拦截器 toast，页面 `catch` 勿再弹「请求失败」
