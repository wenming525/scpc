# Constants 明细

> 源码：`src/constants/` · [索引](../constants.md)

---

## 规范

- 业务枚举/位掩码放这里，避免写死在多个页面
- 导出 `as const` + 映射表；编解码函数同文件
- 新增常量文件后更新本明细

---

## stationTag.ts · 站点标签

位掩码选项（id 为 2 的幂）：

室外地上(1) · 室内地下(2) · 室内地上(4) · 免费WIFI(8) · 饮用水(16) · 便利店(32) · 自助洗车(64) · 卫生间(128) · 遮阳棚(256) · 公交可充(512)

| 导出 | 说明 |
| --- | --- |
| `STATION_TAG_OPTIONS` | 选项列表 |
| `STATION_TAG_MAP` | id → 名称 |
| `toStationTagIds(value)` | 中文名/数字串/位掩码 → id[] |
| `formatStationTags(tagIds)` | → 中文名[] |

使用页：站点新增/编辑/详情（`views/org/sites`）。
