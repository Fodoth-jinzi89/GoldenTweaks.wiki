# 奥术工作台合成 / Arcane Crafting

---

## 中文

**type**：`thaumcraft:arcane_crafting`
**路径**：`data/<命名空间>/recipe/thaumcraft/arcane_crafting/<名字>.json`

有形状（`shaped`）：

```json
{
  "type": "thaumcraft:arcane_crafting",
  "mode": "shaped",
  "research": "DISTILESSENTIA",
  "result": { "id": "thaumcraft:alchemical_furnace", "count": 1 },
  "aspects": { "aqua": 5, "ignis": 5 },
  "mirrored": true,
  "pattern": ["ABA", "ACA", "AAA"],
  "key": {
    "A": { "type": "item", "id": "thaumcraft:arcane_stone" },
    "B": { "type": "item", "id": "minecraft:cauldron" },
    "C": { "type": "item", "id": "minecraft:furnace" }
  }
}
```

无序（`shapeless`）：

```json
{
  "type": "thaumcraft:arcane_crafting",
  "mode": "shapeless",
  "research": "TB.BloodyRobes",
  "result": { "id": "thaumicbases:bloody_fabric", "count": 1 },
  "aspects": { "aqua": 5, "perditio": 5 },
  "ingredients": [
    { "type": "item", "id": "irons_spellbooks:blood_vial", "count": 1 },
    { "type": "tag", "id": "c:ingots/iron" }
  ]
}
```

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| `mode` | ✅ | `"shaped"` 或 `"shapeless"` |
| `research` | ✅ | 前置研究 key（不填就不给写，所以是必填） |
| `result` | ✅ | 产物物品栈：`{ "id": ..., "count": ... }` |
| `aspects` | ✅ | 每次合成消耗的 vis，键为要素 tag，值为正整数（不能为空） |
| `pattern` | shaped ✅ | 1-3 行字符串，每行 1-3 个字符；空格表示空位 |
| `key` | shaped ✅ | 字符 → 原料（`item` / `tag`） |
| `mirrored` | ❌ | 默认 `false`，`true` 时图案可以左右镜像 |
| `ingredients` | shapeless ✅ | 原料数组，元素写法同上（可带 `count`） |

注意事项：

- 原料只有 `{ "type": "item", ... }` 和 `{ "type": "tag", ... }` 两种写法。
- `aspects` 是**合成消耗的 vis**，和物品要素无关。
- `research` 写别的模组的研究 key 也可以（例如 `TB.BloodyRobes`）。

---

## English

**type**: `thaumcraft:arcane_crafting`
**Path**: `data/<namespace>/recipe/thaumcraft/arcane_crafting/<name>.json`

Shaped:

```json
{
  "type": "thaumcraft:arcane_crafting",
  "mode": "shaped",
  "research": "DISTILESSENTIA",
  "result": { "id": "thaumcraft:alchemical_furnace", "count": 1 },
  "aspects": { "aqua": 5, "ignis": 5 },
  "mirrored": true,
  "pattern": ["ABA", "ACA", "AAA"],
  "key": {
    "A": { "type": "item", "id": "thaumcraft:arcane_stone" },
    "B": { "type": "item", "id": "minecraft:cauldron" },
    "C": { "type": "item", "id": "minecraft:furnace" }
  }
}
```

Shapeless:

```json
{
  "type": "thaumcraft:arcane_crafting",
  "mode": "shapeless",
  "research": "TB.BloodyRobes",
  "result": { "id": "thaumicbases:bloody_fabric", "count": 1 },
  "aspects": { "aqua": 5, "perditio": 5 },
  "ingredients": [
    { "type": "item", "id": "irons_spellbooks:blood_vial", "count": 1 },
    { "type": "tag", "id": "c:ingots/iron" }
  ]
}
```

| Field | Required | Description |
| --- | --- | --- |
| `mode` | ✅ | `"shaped"` or `"shapeless"` |
| `research` | ✅ | Prerequisite research key |
| `result` | ✅ | Output stack: `{ "id": ..., "count": ... }` |
| `aspects` | ✅ | Vis consumed per craft (aspect tag → positive integer, must not be empty) |
| `pattern` | shaped ✅ | 1–3 strings of 1–3 characters; a space is an empty slot |
| `key` | shaped ✅ | Character → ingredient (`item` / `tag`) |
| `mirrored` | ❌ | Defaults to `false`; `true` allows horizontal mirroring |
| `ingredients` | shapeless ✅ | Ingredient array, same element syntax (a `count` is allowed) |

Notes:

- Ingredients use only `{ "type": "item", ... }` and `{ "type": "tag", ... }`.
- `aspects` is the **vis cost**, unrelated to item aspects.
- `research` may reference another mod's research key (e.g. `TB.BloodyRobes`).
