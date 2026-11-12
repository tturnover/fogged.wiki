# `[datapacks]`: common

The conversions the mod ships are built-in datapacks made of ordinary `fogged:murk_transform` recipes. Each one has a switch here. A pack can still override any single recipe.

The switches are read when datapacks load, so a change needs `/reload` or reopening the world. Turning a pack off in the world's own pack list has the same effect and is saved with the world, which is the better choice for servers.

| Option | Default | Description |
|---|---|---|
| `grassScourch` | `true` | Grassed blocks become coarse dirt. Grassy stone, deepslate, chalk and peat from biome mods become their bare base. |
| `mossScourch` | `true` | Removes moss: moss blocks, prismoss, mossy cobblestone and bricks, and their stairs, slabs and walls. |
| `copperOxidation` | `true` | Unwaxed copper oxidises all the way. Waxed copper is left alone. This is the only pack shown in JEI. |
| `silverfishSuffocation` | `true` | Infested blocks turn back into plain stone. |
| `coalRemover` | `true` | Coal ore (including `#c:ores/coal`) becomes stone or deepslate. Coal blocks are removed. |
| `deadFarms` | `true` | *Alpha only.* A crop on farmland becomes a dead brain coral plant on a dead brain coral block. Bare farmland still turns to dirt. Shown in JEI. |

## Packs without a switch

Three more built-in packs hold tags rather than recipes: **Plant Scouring**, **Device Snuffing** and **Mushroom Survival**. They have no config switch. Turn them off from the world's pack list instead. See [[Datapack Built-in Packs]].
