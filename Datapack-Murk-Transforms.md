# Murk transforms

A `fogged:murk_transform` recipe converts something under the boundary into something else. It does the same thing as a line in the `transforms` config option (see [[Config Boundary]]), as a file that reloads, syncs to clients and shows in JEI.

Nothing about it is craftable. It never matches in a crafting table and never appears in the recipe book.

**Location:** `data/<namespace>/recipe/<name>.json`

## Fields

| Field | Type | Default | Description |
|---|---|---|---|
| `type` | string | required | Always `"fogged:murk_transform"`. |
| `from` | list of strings | required | What gets converted: ids, `#tags`, or `*` globs. You can mix them. Block entries convert placed blocks, item entries convert dropped stacks. |
| `to` | string | required | One id, with no tag or glob. A block replaces the placed block and keeps the properties the two share (facing, hinge, waterlogged…). *(Alpha: a target that can hold water and replaces a block that can't takes its water from where it stands.)* An item that isn't a block makes the placed block break and drop that item. `minecraft:air` removes the block. |
| `count` | int 1–64 | `1` | Stack only: how many are taken from a dropped stack per conversion. |
| `result_count` | int 1–64 | `1` | How many are given back. For an item target on a placed block, this is how many drop. |
| `depth` | int 0–512 | `0` | Only convert at least this many blocks below the surface. This moves with the boundary. |
| `silent` | bool | `false` | When `true`, hides the recipe from JEI's "Murk Conversion" category. |

When `count` or `result_count` is above 1, placed blocks are never touched, because you can't take 4 of a block that is standing in one spot. The exception is an item target, where `result_count` is the drop count.

## Examples

**Iron doors rust away deep down:**

```json
{
  "type": "fogged:murk_transform",
  "from": ["minecraft:iron_door", "minecraft:iron_trapdoor"],
  "to": "minecraft:air",
  "depth": 30
}
```

**Every log rots into mud, hidden from JEI:**

```json
{
  "type": "fogged:murk_transform",
  "from": ["#minecraft:logs"],
  "to": "minecraft:mud",
  "silent": true
}
```

**Dropped gold nuggets fuse into ingots (9 → 1):**

```json
{
  "type": "fogged:murk_transform",
  "from": ["minecraft:gold_nugget"],
  "count": 9,
  "to": "minecraft:gold_ingot"
}
```

**A whole modded family with a glob:**

```json
{
  "type": "fogged:murk_transform",
  "from": ["create:*_casing"],
  "to": "minecraft:mud",
  "depth": 20
}
```

**Leaves break into sticks:**

```json
{
  "type": "fogged:murk_transform",
  "from": ["#minecraft:leaves"],
  "to": "minecraft:stick"
}
```

## Rules and precedence

- **Config wins.** If the `transforms` config list and a recipe name the same block, the config line is used.
- **Transforms beat the scour.** A transform runs before the built-in removal, so it overrides it. `#fogged:scour_immune` doesn't stop transforms.
- **No chains.** If a transform's result matches another rule, the result is converted again on the next pass. Don't point one rule at something another rule converts.
- **Master switches.** Nothing converts when `enableTransforms` or `enableWorldChanges` is off.
- **Optional mods.** An id from a mod that isn't installed simply never matches. For a recipe that only makes sense with another mod, add a condition:

```json
"neoforge:conditions": [{ "type": "neoforge:mod_loaded", "modid": "biomesoplenty" }]
```

## Tying a recipe to a built-in pack switch

The mod's own packs use the `fogged:pack_enabled` condition, so their `[datapacks]` config switch can turn them off:

```json
"neoforge:conditions": [{ "type": "fogged:pack_enabled", "pack": "copper_oxidation" }]
```

`pack` takes one of: `grass_scourch`, `moss_scourch`, `copper_oxidation`, `silverfish_suffocation`, `coal_remover`, and `dead_farms` in the alpha build. Any other name always passes.

Run `/reload` after editing.

## Murk sequences (alpha)

> **Alpha only:** `1.7.0-alpha.fog-crafting-sequences` test build, not in a release yet.

A `fogged:murk_sequence` recipe converts **several blocks at once**, judged by how they stand together rather than by what each block is alone. A crop on farmland, a torch on a log, a lantern under a chain. Either every part matches and they all convert together, or nothing happens.

**Location:** `data/<namespace>/recipe/<name>.json`, the same as a transform.

| Field | Type | Default | Description |
|---|---|---|---|
| `type` | string | required | Always `"fogged:murk_sequence"`. |
| `pattern` | list of parts, 1–16 | required | The blocks, in order. At least one part needs a `to`. |
| `depth` | int 0–512 | `0` | Every part that changes has to be at least this far below the surface. |
| `rotate` | bool | `false` | Also match the pattern turned to face each of the four horizontal directions. Only matters when a part has a sideways offset. |
| `silent` | bool | `false` | When `true`, hides it from JEI's "Murk Sequence" category. |

Each **part** of the pattern:

| Field | Type | Default | Description |
|---|---|---|---|
| `from` | string, or list of strings | required | What has to stand in this spot: ids, `#tags`, or `*` globs. |
| `to` | string | none | What it becomes: one id, with the same rules as a transform's `to`. **Leave it out** to make the part a *condition*: it has to be there, and it's left as it is. |
| `offset` | `[x, y, z]` | on top of the part before | Where the part sits relative to the first part. The first part defaults to `[0, 0, 0]`, and a part without an offset sits one block above the part before it, so a column is just a list from the bottom up. Each value is at most 8 blocks either way. |

### Examples

**A dead farm.** This is the built-in Dead Farms pack. A crop and the farmland under it become dead coral:

```json
{
  "type": "fogged:murk_sequence",
  "pattern": [
    { "from": "minecraft:farmland", "to": "minecraft:dead_brain_coral_block" },
    { "from": "#minecraft:crops",   "to": "minecraft:dead_brain_coral" }
  ]
}
```

**A condition part.** A cactus standing on sand dries into a dead bush, and the sand stays:

```json
{
  "type": "fogged:murk_sequence",
  "pattern": [
    { "from": "#minecraft:sand" },
    { "from": "minecraft:cactus", "to": "minecraft:dead_bush" }
  ]
}
```

**Sideways, facing any direction.** A torch beside a log breaks into a stick, deep down:

```json
{
  "type": "fogged:murk_sequence",
  "pattern": [
    { "from": "#minecraft:logs" },
    { "offset": [1, 0, 0], "from": ["minecraft:wall_torch", "minecraft:torch"], "to": "minecraft:stick" }
  ],
  "rotate": true,
  "depth": 20
}
```

### How sequences behave

- **Sequences go first.** They run before every single-block transform, the plant scour and the built-in farmland rule. Otherwise the crop would wilt on its own before the pattern could be seen whole.
- **Any part starts it.** The murk finds the pattern from whichever changing part it reaches first, the crop or the farmland. Condition parts never start a match.
- **All or nothing.** A part in an unloaded chunk, or one standing in breathable air (a filter's sphere or a sealed room), stops the whole pattern.
- **Order.** Sequences from the config come before ones from datapacks. Where two could match the same block, the first one wins.
- **Waterlogging.** A target that can hold water takes it from where it stands, not from its own default. Dead coral on dry farmland comes out dry. This also applies to ordinary transforms in this build.
- The config list accepts columns too, written with `+`. See [[Config Boundary]].

