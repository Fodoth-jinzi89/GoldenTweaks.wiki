# 注魔 / Infusion

---

## 中文

**type**：`thaumcraft:infusion_matrix`、`thaumcraft:infusion_transform`、`thaumcraft:infusion_enchantment`
**路径**：`data/<命名空间>/recipe/thaumcraft/infusion_matrix/<名字>.json`（三种都放这个目录）

最常用的是 `thaumcraft:infusion_matrix`（符文矩阵上的普通注魔）：

```json
{
  "type": "thaumcraft:infusion_matrix",
  "research": "GT_CRIMSON_RITES",
  "instability": 8,
  "result": { "id": "thaumcraft:crimson_rites", "count": 1 },
  "aspects": { "atrpotentia": 32, "atrpraecantatic": 32, "evil": 32, "vitium": 32 },
  "catalyst": { "id": "irons_spellbooks:ruined_book", "count": 1 },
  "ingredients": [
    { "id": "taintedmagic:crimson_blood_phial" },
    { "id": "irons_spellbooks:blood_vial" }
  ]
}
```

| 字段 | matrix | transform | enchantment | 说明 |
| --- | --- | --- | --- | --- |
| `research` | ✅ | ✅ | ✅ | 前置研究 key |
| `instability` | ✅ | ✅ | ✅ | 不稳定度，必须为正整数 |
| `result` | ✅ | ✅ | ❌ | 产物物品栈 |
| `enchantment` | ❌ | ❌ | ✅ | 附魔 id，例如 `minecraft:sharpness` |
| `recipeXP` | ❌ | ❌ | 可选 | 附魔配方的经验消耗，默认 1，必须为正 |
| `aspects` | ✅ | ✅ | ✅ | **源质**消耗（要素 tag → 正整数） |
| `catalyst` | ✅ | ✅ | ❌ | 中央祭品（物品栈） |
| `ingredients` | ✅ | ✅ | ✅ | 基座上的祭品数组（物品栈） |

三种类型的区别：

- `infusion_matrix`：普通注魔，对应 TC 的 `addInfusionCraftingRecipe`。
- `infusion_transform`：TC 的转换型注魔（`addInfusionTransformRecipe`），字段与 matrix 相同。
- `infusion_enchantment`：给物品附魔（`addInfusionEnchantmentRecipe`），用 `enchantment` 代替 `result`。

注意事项：

- `aspects` 是**源质**消耗，不是 vis；需要矩阵周围有对应源质。
- `catalyst` / `ingredients` 用物品栈写法（`{ "id": ..., "count": ... }`），这里**不支持** `type: tag`。
- 想让研究页面显示这条配方，见 [研究与分类](Research) 的 `goldentweaks:infusion` 页类型。

---

## English

**type**: `thaumcraft:infusion_matrix`, `thaumcraft:infusion_transform`, `thaumcraft:infusion_enchantment`
**Path**: `data/<namespace>/recipe/thaumcraft/infusion_matrix/<name>.json` (all three live in this folder)

The common one is `thaumcraft:infusion_matrix` (a regular infusion on the Runic Matrix):

```json
{
  "type": "thaumcraft:infusion_matrix",
  "research": "GT_CRIMSON_RITES",
  "instability": 8,
  "result": { "id": "thaumcraft:crimson_rites", "count": 1 },
  "aspects": { "atrpotentia": 32, "atrpraecantatic": 32, "evil": 32, "vitium": 32 },
  "catalyst": { "id": "irons_spellbooks:ruined_book", "count": 1 },
  "ingredients": [
    { "id": "taintedmagic:crimson_blood_phial" },
    { "id": "irons_spellbooks:blood_vial" }
  ]
}
```

| Field | matrix | transform | enchantment | Description |
| --- | --- | --- | --- | --- |
| `research` | ✅ | ✅ | ✅ | Prerequisite research key |
| `instability` | ✅ | ✅ | ✅ | Must be a positive integer |
| `result` | ✅ | ✅ | ❌ | Output stack |
| `enchantment` | ❌ | ❌ | ✅ | Enchantment id, e.g. `minecraft:sharpness` |
| `recipeXP` | ❌ | ❌ | optional | XP cost of the enchantment recipe, defaults to 1, must be positive |
| `aspects` | ✅ | ✅ | ✅ | **Essentia** cost (aspect tag → positive integer) |
| `catalyst` | ✅ | ✅ | ❌ | The central offering (item stack) |
| `ingredients` | ✅ | ✅ | ✅ | Pedestal offerings (array of item stacks) |

Differences:

- `infusion_matrix`: a regular infusion (`ThaumcraftApi.addInfusionCraftingRecipe`).
- `infusion_transform`: Thaumcraft's transform infusion (`addInfusionTransformRecipe`), same fields as matrix.
- `infusion_enchantment`: applies an enchantment (`addInfusionEnchantmentRecipe`), uses `enchantment` instead of `result`.

Notes:

- `aspects` is the **essentia** cost, not vis; the matrix needs that essentia nearby.
- `catalyst` / `ingredients` are item stacks (`{ "id": ..., "count": ... }`); `type: tag` is **not** supported here.
- To show the recipe on a research page, see the `goldentweaks:infusion` page type in [Research](Research).
