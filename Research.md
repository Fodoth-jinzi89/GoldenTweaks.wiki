# 研究与分类 / Research & Categories

---

## 中文

### 1. 研究分类（`goldentweaks:category`）

路径：`data/<命名空间>/thaumcraft/categories/<名字>.json`

```json
{
  "type": "goldentweaks:category",
  "key": "GT_MODIFICATIONS",
  "icon": "goldentweaks:textures/item/thaumcraft/warptheory_cleanser.png",
  "background": "thaumcraft:textures/gui/gui_researchback.png"
}
```

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| `key` | ✅ | 分类 key，研究条目用 `category` 引用它 |
| `icon` | ✅ | 分类图标贴图（**贴图路径**，不是物品） |
| `background` | ✅ | 书页背景贴图（例：`thaumcraft:textures/gui/gui_researchback.png`） |

### 2. 研究条目（`goldentweaks:research`）

路径：`data/<命名空间>/thaumcraft/research/<名字>.json`

```json
{
  "type": "goldentweaks:research",
  "key": "GT_BRAIN_JAR_RESEARCHER",
  "category": "GT_MODIFICATIONS",
  "column": -3,
  "row": 5,
  "complexity": 2,
  "icon": { "id": "thaumcraft:brain_jar", "count": 1 },
  "aspects": { "atrpotentia": 1, "exanimis": 1, "cognitio": 1, "lucrum": 1 },
  "parents": ["JARBRAIN"],
  "concealed": true,
  "secondary": false,
  "pages": [
    "tc.research_page.GT_BRAIN_JAR_RESEARCHER.1"
  ]
}
```

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| `key` | ✅ | 研究 key（其它模组/配方用 `research` 引用它） |
| `category` | ✅ | 所属分类 key |
| `column` / `row` | ✅ | 在书页里的坐标（格子） |
| `complexity` | ✅ | 书写所需的研究复杂度 |
| `icon` | ✅ | 图标物品栈 |
| `aspects` | ✅ | 勾勒该研究需要的要素（不能为空） |
| `parents` | ❌ | 前置研究 key 数组 |
| `concealed` | ❌ | 默认 `false`，`true` 表示要先发现才显示 |
| `secondary` | ❌ | 默认 `false`，`true` 为附属研究（不占主网格位置） |
| `pages` | ❌ | 书页数组，见下方页类型；不写就是没有内容页 |

### 3. 研究页类型

| `type` | 额外字段 | 说明 |
| --- | --- | --- |
| `goldentweaks:text` | `text` | 文本页，值是语言文件 key |
| `goldentweaks:arcane_crafting` | `recipe_id` | 显示一条奥术合成配方 |
| `goldentweaks:crucible` | `recipe_id` | 显示一条坩埚配方 |
| `goldentweaks:infusion` | `recipe_id` | 显示一条注魔配方 |
| `goldentweaks:infusion_enchantment` | `recipe_id` | 显示一条注魔附魔配方 |

```json
"pages": [
  { "type": "goldentweaks:text", "text": "tc.research_page.GT_INFUSION_INTERCEPTER.1" },
  { "type": "goldentweaks:infusion", "recipe_id": "goldentweaks:infusion_intercepter" }
]
```

- `recipe_id` 的规则：`<命名空间>:<去掉目录前缀与 .json 的文件名>`。
  例如 `data/goldentweaks/recipe/thaumcraft/infusion_matrix/infusion_intercepter.json` → `goldentweaks:infusion_intercepter`。
- 字符串页（直接写 `"tc.research_page.XXX.1"`）等价于 `goldentweaks:text`，兼容老写法。

注意事项：

- 分类**必须**先于引用它的研究条目注册（GT 内部已保证顺序）。
- 文本页的语言 key 建议用 `tc.research_page.<key>.<序号>`，和神秘时代原生格式一致。
- 研究 key 全局唯一；重名会被后注册的覆盖。

---

## English

### 1. Research categories (`goldentweaks:category`)

Path: `data/<namespace>/thaumcraft/categories/<name>.json`

```json
{
  "type": "goldentweaks:category",
  "key": "GT_MODIFICATIONS",
  "icon": "goldentweaks:textures/item/thaumcraft/warptheory_cleanser.png",
  "background": "thaumcraft:textures/gui/gui_researchback.png"
}
```

| Field | Required | Description |
| --- | --- | --- |
| `key` | ✅ | Category key referenced by research entries |
| `icon` | ✅ | Category icon **texture path** (not an item) |
| `background` | ✅ | Page background texture (e.g. `thaumcraft:textures/gui/gui_researchback.png`) |

### 2. Research entries (`goldentweaks:research`)

Path: `data/<namespace>/thaumcraft/research/<name>.json`

```json
{
  "type": "goldentweaks:research",
  "key": "GT_BRAIN_JAR_RESEARCHER",
  "category": "GT_MODIFICATIONS",
  "column": -3,
  "row": 5,
  "complexity": 2,
  "icon": { "id": "thaumcraft:brain_jar", "count": 1 },
  "aspects": { "atrpotentia": 1, "exanimis": 1, "cognitio": 1, "lucrum": 1 },
  "parents": ["JARBRAIN"],
  "concealed": true,
  "secondary": false,
  "pages": [
    "tc.research_page.GT_BRAIN_JAR_RESEARCHER.1"
  ]
}
```

| Field | Required | Description |
| --- | --- | --- |
| `key` | ✅ | Research key (referenced by `research` in recipes) |
| `category` | ✅ | Owning category key |
| `column` / `row` | ✅ | Grid position on the research table |
| `complexity` | ✅ | Research complexity needed to write it |
| `icon` | ✅ | Icon item stack |
| `aspects` | ✅ | Aspects used to draw the research (must not be empty) |
| `parents` | ❌ | Array of prerequisite research keys |
| `concealed` | ❌ | Defaults to `false`; `true` hides it until discovered |
| `secondary` | ❌ | Defaults to `false`; `true` marks it as a secondary entry |
| `pages` | ❌ | Page array, see below; without it the entry has no content pages |

### 3. Research page types

| `type` | Extra field | Description |
| --- | --- | --- |
| `goldentweaks:text` | `text` | Text page; the value is a language key |
| `goldentweaks:arcane_crafting` | `recipe_id` | Shows an arcane crafting recipe |
| `goldentweaks:crucible` | `recipe_id` | Shows a crucible recipe |
| `goldentweaks:infusion` | `recipe_id` | Shows an infusion recipe |
| `goldentweaks:infusion_enchantment` | `recipe_id` | Shows an infusion enchantment recipe |

```json
"pages": [
  { "type": "goldentweaks:text", "text": "tc.research_page.GT_INFUSION_INTERCEPTER.1" },
  { "type": "goldentweaks:infusion", "recipe_id": "goldentweaks:infusion_intercepter" }
]
```

- `recipe_id` format: `<namespace>:<file name without directory prefix and .json>`.
  E.g. `data/goldentweaks/recipe/thaumcraft/infusion_matrix/infusion_intercepter.json` → `goldentweaks:infusion_intercepter`.
- A plain string page (e.g. `"tc.research_page.XXX.1"`) is shorthand for `goldentweaks:text`.

Notes:

- Categories are always registered before the research entries referencing them.
- Text keys should follow the vanilla pattern `tc.research_page.<key>.<index>`.
- Research keys are global; a later entry with the same key overrides an earlier one.
