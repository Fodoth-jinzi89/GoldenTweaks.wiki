# GoldenTweaks 神秘时代数据 API

GoldenTweaks 给神秘时代生态（Thaumcraft 及其附属）提供了一套**纯数据包驱动**的 JSON API：
要素、物品/实体要素、奥术合成、坩埚、注魔、研究分类与条目，以及神秘视界的异界裂缝合成。

所有文件都放在 `data/<你的命名空间>/...` 下，随数据包或整合包分发，**不需要写 Java 代码**。

## API 索引

| 用途 | `type` | 路径 | 页面 |
| --- | --- | --- | --- |
| 要素定义（新增要素） | `goldentweaks:aspect` | `thaumcraft/aspects/` | [要素](Aspects) |
| 物品要素 | `goldentweaks:item_aspect` | `recipe/thaumcraft/aspects/` | [要素](Aspects) |
| 实体要素 | `goldentweaks:entity_aspect` | `recipe/thaumcraft/entity_aspects/` | [要素](Aspects) |
| 奥术工作台合成 | `thaumcraft:arcane_crafting` | `recipe/thaumcraft/arcane_crafting/` | [奥术合成](Arcane-Crafting) |
| 坩埚合成 | `thaumcraft:crucible` | `recipe/thaumcraft/crucible/` | [坩埚](Crucible) |
| 注魔 | `thaumcraft:infusion_matrix`、`thaumcraft:infusion_transform`、`thaumcraft:infusion_enchantment` | `recipe/thaumcraft/infusion_matrix/` | [注魔](Infusion) |
| 研究分类 | `goldentweaks:category` | `thaumcraft/categories/` | [研究与分类](Research) |
| 研究条目 | `goldentweaks:research` | `thaumcraft/research/` | [研究与分类](Research) |
| 裂缝合成（神秘视界） | `goldentweaks:rift_crafting` | `recipe/thaumichorizons/rift_crafting/` | [裂缝合成](Rift-Crafting) |

## 通用规则

- **字段名大小写敏感**，`type` 必须和上表完全一致，否则该文件会被跳过并在日志里警告。
- **物品栈写法**：`{ "id": "minecraft:diamond", "count": 2 }`（`count` 省略时为 1，也支持物品组件）。
- **原料写法**（除注魔外）：`{ "type": "item", "id": "..." }` 或 `{ "type": "tag", "id": "c:ingots/iron" }`。
- **要素名**：使用要素 tag 的小写形式，例如 `vitreus`、`praecantatio`、`atrpotentia`。
- **`neoforge:conditions`**：所有条目都支持，条件不满足时静默跳过。
- **引用未安装模组**：条目里出现的物品/原料命名空间对应的模组不存在时，该条目会被跳过（日志 debug 级别），不会崩游戏。
- **解析失败**：只会在日志里 `warn` 并跳过这个文件，其余条目照常加载。
- **加载时机**：进入世界（`ServerAboutToStartEvent` / `ServerStartedEvent`）时读取。改完 JSON 需要重进世界（或重载数据包）。
- **配方 id 规则**（研究页里 `recipe_id` 用）：`<命名空间>:<去掉目录前缀和 .json 的文件名>`。
  例如 `data/goldentweaks/recipe/thaumcraft/infusion_matrix/crimson_rites.json` → `goldentweaks:crimson_rites`。

---

# GoldenTweaks Thaumcraft Data APIs

GoldenTweaks exposes a **pure datapack-driven** JSON API for the Thaumcraft ecosystem
(Thaumcraft and its addons): aspects, item/entity aspects, arcane crafting, crucible, infusion,
research categories and entries, plus Thaumic Horizons rift crafting.

Everything lives under `data/<your namespace>/...` and ships with a datapack or modpack —
**no Java code required**.

## API Index

| Purpose | `type` | Path | Page |
| --- | --- | --- | --- |
| Aspect definitions | `goldentweaks:aspect` | `thaumcraft/aspects/` | [Aspects](Aspects) |
| Item aspects | `goldentweaks:item_aspect` | `recipe/thaumcraft/aspects/` | [Aspects](Aspects) |
| Entity aspects | `goldentweaks:entity_aspect` | `recipe/thaumcraft/entity_aspects/` | [Aspects](Aspects) |
| Arcane crafting | `thaumcraft:arcane_crafting` | `recipe/thaumcraft/arcane_crafting/` | [Arcane Crafting](Arcane-Crafting) |
| Crucible | `thaumcraft:crucible` | `recipe/thaumcraft/crucible/` | [Crucible](Crucible) |
| Infusion | `thaumcraft:infusion_matrix`, `thaumcraft:infusion_transform`, `thaumcraft:infusion_enchantment` | `recipe/thaumcraft/infusion_matrix/` | [Infusion](Infusion) |
| Research categories | `goldentweaks:category` | `thaumcraft/categories/` | [Research](Research) |
| Research entries | `goldentweaks:research` | `thaumcraft/research/` | [Research](Research) |
| Rift crafting (Thaumic Horizons) | `goldentweaks:rift_crafting` | `recipe/thaumichorizons/rift_crafting/` | [Rift Crafting](Rift-Crafting) |

## Common Conventions

- **Field names are case sensitive**; `type` must match the table exactly, otherwise the file is
  skipped with a warning in the log.
- **Item stacks**: `{ "id": "minecraft:diamond", "count": 2 }` (`count` defaults to 1, item
  components are supported).
- **Ingredients** (everywhere except infusion): `{ "type": "item", "id": "..." }` or
  `{ "type": "tag", "id": "c:ingots/iron" }`.
- **Aspect names**: the lower-case aspect tag, e.g. `vitreus`, `praecantatio`, `atrpotentia`.
- **`neoforge:conditions`** is supported everywhere; entries whose conditions fail are skipped.
- **Missing mods**: entries referencing items/ingredients from an unloaded mod are skipped
  (debug level in the log) instead of crashing.
- **Parse failures** only log a `warn` and skip that one file.
- **Load time**: when a world is joined (`ServerAboutToStartEvent` / `ServerStartedEvent`).
  Re-join the world (or reload datapacks) after editing.
- **Recipe ids** (used by research pages): `<namespace>:<file name without directory prefix and .json>`.
  E.g. `data/goldentweaks/recipe/thaumcraft/infusion_matrix/crimson_rites.json` → `goldentweaks:crimson_rites`.
