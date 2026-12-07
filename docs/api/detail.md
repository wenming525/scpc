# API 明细

> 源码：`src/api/index.ts` · [规范](./GUIDE.md) · [索引](../api.md)  
> 业务 URL 不写入文档，见各页源码与后端契约。

---

## 文件

仅 `index.ts`：导出 `request`、`importExcelData`、类型 `RequestWithMethods`。

依赖：

- `utils/request` 实例
- `types/api` 的 `ApiResponse`
- 导出失败且未登录时可能跳转 `/login`（前端路由）

---

## request 行为细节

| 行为 | 说明 |
| --- | --- |
| 返回值 | 已是 `response.data`（整包 `{ code, msg, data/rows }`） |
| 调用方判断 | `if (res.code == 200)` |
| postParams/putParams | `normalizeQueryParams`：数组 join，空串丢弃 |
| download | 若 blob 实为 JSON 错误体 → toast 并 reject |

---

## 页面侧请求归属

各业务页的请求写在对应 `views` 内，结构/按钮见：

- [订单](../views/business.md)
- [组织](../views/org.md)
- [运营](../views/operation.md)
- [服务](../views/service.md)
- [用户](../views/user.md)
- [系统](../views/system.md)
- [消息](../views/messages.md)
