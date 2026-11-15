# Fog Walker (alpha)

> **Alpha only:** `1.7.0-alpha.2` test build (1.7 Alpha 2), not in a release yet.

A copper diving suit for the murk. You breathe the murk through a filter fitted into it.

## Wearing it

The fog walker goes in the **chest slot**, and its helmet takes the **head slot** as well.

- **Head slot empty:** the helmet is on, and you breathe through the suit's filter.
- **Another helmet in the head slot:** the suit's own helmet hangs at your side. The suit is then armour and nothing more.

It gives 6 armour points, wears like iron armour, and is repaired with copper ingots.

## Filters

Any intake filter fits, except those in [`fogWalkerFilterBlacklist`](Config-Suffocation). What counts as a filter, and how much murk it holds, is the `intakeFilters` list in the `[compressor]` section of `fogged-common.toml`: `["#minecraft:wool=2000"]` by default, so any wool, holding 2000.

- **Fit one:** in your inventory, hold a filter on the cursor and right-click the suit. If the suit already has a filter and you hold exactly one, they swap.
- **Take it out:** right-click the suit with an empty cursor.

A fitted filter catches **one block of murk per second** while you breathe the murk through it. Deeper down it fills faster, by the same factor as the air loss ([`depthScaling`](Config-Suffocation)). So a filter's capacity is how many seconds it lasts at the boundary: a wool filter (2000) lasts about 33 minutes there.

It only fills while it is doing the work. Above the murk, in a sealed room or a nozzle-filter sphere, under water, or in creative, it catches nothing.

A filter never cleans itself inside the suit. Take it out and clean it the way you clean any filter: set it down as a block out of the murk, or put it in an intake drawing clean air. It keeps its pollution going in and out.

## Clogged filters

A clogged filter lets **no air through anywhere** while the helmet is on: in the murk, out of it, or under water. Your air drains and you start choking. Swap the filter, or take the helmet off by wearing another one. The death message reads "choked on a clogged filter".

## Readout

- **On screen**, where Create shows its backtank air: the suit and the time the filter has left, as `m:ss`. It flashes red in the last minute and stays red at `0:00` once the filter is clogged. It shows while the filter is cleaning the murk for you, and anywhere once it is clogged.
- **In the slot:** a second bar shows the filter's pollution. It sits where the durability bar goes, and two pixels above it while durability shows.
- **Tooltip:** the fitted filter in brackets, such as `[Cyan Wool]`, or `[None]`. Hold Shift for what the suit does.

## Recipe

| | | |
|---|---|---|
| Copper Ingot | Glass Pane | Copper Ingot |
| Copper Ingot | Leather | Copper Ingot |
| Copper Ingot | Block of Copper | Copper Ingot |

Copper ingots and glass panes are matched by tag (`#c:ingots/copper`, `#c:glass_panes`), and the block by `#c:storage_blocks/copper`.

## Resource packs

The worn models are Blockbench files, read as they are:

- `assets/fogged/models/armor/fog_diving_set_worn.bbmodel`: helmet on.
- `assets/fogged/models/armor/fog_diving_set_headless.bbmodel`: another helmet on, the suit's own hanging at the side.

Each top-level group follows the player part of the same name (`head`, `body`, `right_arm`, `left_arm`). Cubes named `armor_*` are skipped, because the normal armour layer draws them from `textures/models/armor/fog_diving_layer_1.png`. Faces on a texture named `filter*` are drawn in the fitted filter's own block texture, and only while one is fitted. Reload resources (F3+T) to see an edit.
