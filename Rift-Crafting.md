# 裂缝合成（神秘视界）/ Rift Crafting (Thaumic Horizons)

需要安装 **Thaumic Horizons（神秘视界）**。没有装的话这些配方会被跳过，也不会报错。

Requires **Thaumic Horizons**. Without it these recipes are simply skipped (no errors).

---

## 中文

**type**：`goldentweaks:rift_crafting`
**路径**：`data/<命名空间>/recipe/thaumichorizons/rift_crafting/<名字>.json`

```json
{
  "type": "goldentweaks:rift_crafting",
  "input": { "type": "item", "id": "minecraft:wither_skeleton_skull" },
  "result": { "id": "minecraft:nether_star", "count": 1 }
}
```

按物品 tag 匹配：

```json
{
  "type": "goldentweaks:rift_crafting",
  "input": { "type": "tag", "id": "minecraft:skulls" },
  "result": { "id": "minecraft:nether_star" }
}
```

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| `input` | ✅ | 投进裂缝的物品：`{ "type": "item", "id": ... }` 或 `{ "type": "tag", "id": ... }` |
| `result` | ✅ | 产出物品栈：`{ "id": ..., "count": ... }` |

合成流程：

1. 用**稳定化的异界裂缝**（平面漩涡）：节点上加 4 个传导增幅器打开裂缝，再用 6 台漩涡弱化设备把它稳定住。
2. 把 `input` 指定的物品作为掉落物丢进裂缝的判定范围（裂缝方块周围 1 格）。
3. 裂缝会把它「虚空合成」掉，产物进入裂缝的产物列表（上限 128 件）。
4. 手持魔杖右击裂缝取回产物。

注意事项：

- 匹配规则是**物品 + 组件完全一致**（`input` 里写了物品组件时也要匹配），`count` 不参与匹配。
- 神秘视界自带的裂缝配方（元始珍珠→口袋位面、傀儡活化粉→虚空傀儡、僵尸脑→小精灵、虚空种子→虚空油灰、惰性法杖→一次性法杖）**不受影响**，GT 的配方只在原版链没认领该物品时才生效（每条每 tick 消耗 1 件，1:1 不刷物）。
- 想把这些配方显示在 JEI/EMI 里：GT 自带「异界裂缝」页，会把原版链和所有 JSON 配方一起列出，对着裂缝方块按 R / 鼠标就能打开。

---

## English

**type**: `goldentweaks:rift_crafting`
**Path**: `data/<namespace>/recipe/thaumichorizons/rift_crafting/<name>.json`

```json
{
  "type": "goldentweaks:rift_crafting",
  "input": { "type": "item", "id": "minecraft:wither_skeleton_skull" },
  "result": { "id": "minecraft:nether_star", "count": 1 }
}
```

Matching an item tag:

```json
{
  "type": "goldentweaks:rift_crafting",
  "input": { "type": "tag", "id": "minecraft:skulls" },
  "result": { "id": "minecraft:nether_star" }
}
```

| Field | Required | Description |
| --- | --- | --- |
| `input` | ✅ | Offering thrown into the rift: `{ "type": "item", "id": ... }` or `{ "type": "tag", "id": ... }` |
| `result` | ✅ | Output stack: `{ "id": ..., "count": ... }` |

How it works in game:

1. Build a **stabilised rift** (planar vortex): four transduction amplifiers on a node open the
   breach, six vortex attenuators hold it open.
2. Drop the item described by `input` into the rift (one block around the rift block).
3. The rift void-crafts it and queues the result (cap: 128 outputs).
4. Right-click the rift with a wand to retrieve the outputs.

Notes:

- Matching is **item + components** (when components are given); `count` is ignored for matching.
- Thaumic Horizons' built-in rift recipes (primordial pearl → pocket plane, golem powder →
  voidling golem, zombie brain → wisps, void seed → void putty, inert wand → disposable wand)
  are **untouched**; GT recipes only apply to offerings the built-in chain ignores
  (one item per tick, strictly 1:1).
- JEI/EMI: GoldenTweaks ships a "Rift Crafting" page listing the built-in chain plus every JSON
  recipe. Press R / use the mouse on the rift block to open it.
