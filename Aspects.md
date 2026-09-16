# 要素 / Aspects

三种东西都在这一页：**定义新要素**、给**物品**挂要素、给**实体**挂要素。

---

## 中文

### 1. 定义新要素（`goldentweaks:aspect`）

路径：`data/<命名空间>/thaumcraft/aspects/<名字>.json`

基础要素（没有合成配方，只能靠调谐/创造获得）：

```json
{
  "type": "goldentweaks:aspect",
  "tag": "lucidus",
  "color": "#ffffff"
}
```

复合要素（两个要素合成，共 2 个父要素）：

```json
{
  "type": "goldentweaks:aspect",
  "tag": "lumen",
  "color": "#ffff7e",
  "components": ["aer", "lucidus"],
  "image": "goldentweaks:textures/aspects/lumen.png",
  "blend": 1
}
```

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| `tag` | ✅ | 要素 tag（**小写**）。显示名走语言文件 `tc.aspect.<tag>` |
| `color` | ✅ | 要素颜色。支持十进制整数、`"0xffaa00"`、`"#ffaa00"` 或 `"ffaa00"` |
| `components` | ❌ | 两个父要素的 tag 数组；不写就是基础要素 |
| `image` | ❌ | 图标贴图，默认 `thaumcraft:textures/aspects/<tag>.png` |
| `blend` | ❌ | 默认 `1`（开启混合） |
| `tint` | ❌ | 默认 `true`：用要素颜色给贴图上色。贴图本身已有颜色时设 `false` |
| `cosmic` | ❌ | 默认 `false`：设 `true` 时用 cosmic 着色器渲染图标（需要 renderblender） |

### 2. 物品要素（`goldentweaks:item_aspect`）

路径：`data/<命名空间>/recipe/thaumcraft/aspects/<名字>.json`

```json
{
  "type": "goldentweaks:item_aspect",
  "item": { "id": "minecraft:diamond" },
  "aspects": { "vitreus": 10, "lucrum": 15 }
}
```

按 tag 一次给一整类物品：

```json
{
  "type": "goldentweaks:item_aspect",
  "item": { "type": "tag", "id": "minecraft:logs" },
  "aspects": { "arbor": 5 }
}
```

### 3. 实体要素（`goldentweaks:entity_aspect`）

路径：`data/<命名空间>/recipe/thaumcraft/entity_aspects/<名字>.json`

```json
{
  "type": "goldentweaks:entity_aspect",
  "entity": { "id": "minecraft:cow" },
  "aspects": { "bestia": 4, "victus": 2 }
}
```

可以加 NBT 条件，只有全部满足的实体才会拿到这份要素：

```json
{
  "type": "goldentweaks:entity_aspect",
  "entity": { "id": "minecraft:sheep" },
  "nbts": [ { "name": "Color", "value": 1 } ],
  "aspects": { "bestia": 4, "vinculum": 2 }
}
```

条件里数字按数值比较，其它类型按字符串相等比较；`name` 支持 `a/b/c` 这种子标签路径。

### 注意事项

- 要素定义**必须先于**引用它的物品/实体要素加载（GT 内部已经保证顺序，正常不用管）。
- 物品/实体要素**后注册的覆盖先注册的**（last wins），所以数据包可以放心覆盖别的模组给的数值。
- `aspects` 里的数值必须为正整数，要素 tag 写错会整条跳过并警告。
- 新增要素会自动加到要素图鉴里，也能被后续的物品/实体/配方引用。

---

## English

### 1. Aspect definitions (`goldentweaks:aspect`)

Path: `data/<namespace>/thaumcraft/aspects/<name>.json`

Primal aspect (no components):

```json
{
  "type": "goldentweaks:aspect",
  "tag": "lucidus",
  "color": "#ffffff"
}
```

Compound aspect (two parent aspects):

```json
{
  "type": "goldentweaks:aspect",
  "tag": "lumen",
  "color": "#ffff7e",
  "components": ["aer", "lucidus"],
  "image": "goldentweaks:textures/aspects/lumen.png",
  "blend": 1
}
```

| Field | Required | Description |
| --- | --- | --- |
| `tag` | ✅ | Aspect tag (**lower case**). Display name comes from `tc.aspect.<tag>` in the language file |
| `color` | ✅ | Decimal integer, `"0xffaa00"`, `"#ffaa00"` or `"ffaa00"` |
| `components` | ❌ | Array of exactly two parent tags; omit for a primal aspect |
| `image` | ❌ | Icon texture, defaults to `thaumcraft:textures/aspects/<tag>.png` |
| `blend` | ❌ | Defaults to `1` |
| `tint` | ❌ | Defaults to `true`; set `false` when the texture is already coloured |
| `cosmic` | ❌ | Defaults to `false`; `true` renders the icon with the cosmic shader (requires renderblender) |

### 2. Item aspects (`goldentweaks:item_aspect`)

Path: `data/<namespace>/recipe/thaumcraft/aspects/<name>.json`

```json
{
  "type": "goldentweaks:item_aspect",
  "item": { "id": "minecraft:diamond" },
  "aspects": { "vitreus": 10, "lucrum": 15 }
}
```

Whole item tag at once:

```json
{
  "type": "goldentweaks:item_aspect",
  "item": { "type": "tag", "id": "minecraft:logs" },
  "aspects": { "arbor": 5 }
}
```

### 3. Entity aspects (`goldentweaks:entity_aspect`)

Path: `data/<namespace>/recipe/thaumcraft/entity_aspects/<name>.json`

```json
{
  "type": "goldentweaks:entity_aspect",
  "entity": { "id": "minecraft:cow" },
  "aspects": { "bestia": 4, "victus": 2 }
}
```

With NBT conditions (all of them must match):

```json
{
  "type": "goldentweaks:entity_aspect",
  "entity": { "id": "minecraft:sheep" },
  "nbts": [ { "name": "Color", "value": 1 } ],
  "aspects": { "bestia": 4, "vinculum": 2 }
}
```

Numbers are compared numerically, everything else by string equality; `name` accepts nested paths
such as `a/b/c`.

### Notes

- Aspect definitions are always loaded **before** the item/entity aspects that reference them.
- Item/entity aspects are **last-registered wins**, so a datapack can override values from other mods.
- Aspect amounts must be positive integers; unknown aspect tags drop that entry with a warning.
- New aspects appear in the aspect list and can be used by any later entry.
