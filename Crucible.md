# 坩埚合成 / Crucible

---

## 中文

**type**：`thaumcraft:crucible`
**路径**：`data/<命名空间>/recipe/thaumcraft/crucible/<名字>.json`

把催化物丢进装有指定要素的坩埚里，得到产物：

```json
{
  "type": "thaumcraft:crucible",
  "research": "GT_SHARD_ALCHEMY",
  "result": { "id": "thaumcraft:air_shard", "count": 1 },
  "catalyst": { "type": "item", "id": "ae2cs:nether_quartz_seed" },
  "aspects": { "aer": 2, "praecantatio": 1 }
}
```

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| `research` | ✅ | 前置研究 key |
| `result` | ✅ | 产物物品栈 |
| `catalyst` | ✅ | 投入坩埚的催化物：`{ "type": "item", "id": ... }` 或 `{ "type": "tag", "id": ... }` |
| `aspects` | ✅ | 消耗的要素与数量（不能为空） |

注意事项：

- 要素数量按**坩埚当前要素**扣除，因此要素不够就不会合成。
- `catalyst` 也支持 `count`，可以要求一次丢入多个。

---

## English

**type**: `thaumcraft:crucible`
**Path**: `data/<namespace>/recipe/thaumcraft/crucible/<name>.json`

Drop the catalyst into a crucible holding the required aspects:

```json
{
  "type": "thaumcraft:crucible",
  "research": "GT_SHARD_ALCHEMY",
  "result": { "id": "thaumcraft:air_shard", "count": 1 },
  "catalyst": { "type": "item", "id": "ae2cs:nether_quartz_seed" },
  "aspects": { "aer": 2, "praecantatio": 1 }
}
```

| Field | Required | Description |
| --- | --- | --- |
| `research` | ✅ | Prerequisite research key |
| `result` | ✅ | Output stack |
| `catalyst` | ✅ | Item dropped into the crucible: `{ "type": "item", "id": ... }` or `{ "type": "tag", "id": ... }` |
| `aspects` | ✅ | Aspects consumed (must not be empty) |

Notes:

- Aspects are taken from the crucible's current contents, so the craft fails when they are missing.
- `catalyst` accepts a `count` as well.
