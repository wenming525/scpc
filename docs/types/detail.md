# Types 明细

> 源码：`src/types/` · [索引](../types.md)

---

## 规范

- 接口响应统一用 `ApiResponse<T>`
- 第三方无类型时在此补 `*.d.ts`，勿改 `node_modules`
- Vue 全局属性 / `$confirm` 声明放本目录，保证模板与 TS 提示一致

---

## 文件

| 文件 | 内容 |
| --- | --- |
| `api.ts` | `interface ApiResponse<T> { code; msg; data?; rows? }` |
| `vue-global.d.ts` | 全局组件/`$utils` 等 |
| `vue-confirm.d.ts` | `$confirm` |
| `china-area-data.d.ts` | 省市区数据包 |
| `elui-china-area-dht.d.ts` | 省市区组件库 |

### ApiResponse 使用

```ts
const res: any = await request(listUrl, 'GET', para) // listUrl 联调填写
if (res.code == 200) {
  tableData.value = res.rows // 列表
  // 或 res.data          // 详情/对象
}
```

列表响应常见：`rows` + `total`；详情：`data`。
