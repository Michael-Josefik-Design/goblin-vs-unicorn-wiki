# Plan 06: Building blocks (stats, components, bundles, abilities)

**Status:** approved 2026-12-03 (work item C6). Step 1 built 2026-12-17 (B5). Step 2 built 2026-12-18 (B12). Step 3 built 2026-12-21 (B10): plan fully built.
**Goal:** one way to build and change anything that fights, so upgrades, buffs, tiers and abilities planned later need new data or one new component, not a redo.
**Out of scope:** new abilities, balance numbers, meta tree content (C2).

## The model
1. **Recipe** (Inspector resource): a thing's base stats, its components, its labels (cavalry, air, building).
2. **Component:** what it can do (health, armor, movement, attack). Rules, not balance.
3. **Stat:** any number on a thing. **Every stat can be changed.** One stat sheet per thing holds base values and modifiers; components ask it for the current value and never store their own copy. A stat the recipe doesn't list is 0 or a stated default, so "+1 armor" works on a unit with none.
4. **Modifier:** one change to one stat: flat, percent, or points (for chances), optionally with a condition ("against cavalry").
5. **Bundle:** a named set of modifiers plus optional effects, with a source and a lifetime: forever (meta), run, battle, seconds, or while in range. Buffs, debuffs, upgrades and auras are all bundles. *Developer: "King's Blessing" changes a collection of stats, not one.*
6. **Ability / effect:** something that happens (crit, cleave, poison tick, stun). Attack abilities ride the attack timer (§23.3); their numbers are stats.

Base is never overwritten, so removing a bundle restores the number exactly.
*Example (made-up numbers):* Knight damage 4, run upgrade +1, King's Blessing +20%: (4 + 1) × 1.2 = 6. Blessing ends: 5.

## Rules
- **Sum:** (base + all flat) × (1 + all percents). Percents add: two +20% make +40%. Chance stats take points: 5% + 10 = 15%.
- **Same bundle again** refreshes its timer. Different bundles stack. An upgrade the player picks repeatedly is the exception: each pick counts.
- **Starting caps (Inspector):** speed at least 20% of base; blocked damage at most 80%; crit chance at most 100%. Impassable terrain still blocks.
- **Decimals inside, rounded on screen.** *Why: 4 damage +10% rounds back to 4 today, so a 2% buff would do nothing.*
- **Max health:** rising adds the same current health; falling only trims the excess. It never kills or heals.
- **Damage order:** attacker's damage → crit → conditions → target's flat armor → target's block % → at least the minimum. Each hit carries a type; "normal" is the only one for now.
- **Armor** is flat and can have percent modifiers; **block %** is a separate stat.
- Units, buildings and enemies use the same system.
- **Saves** keep which permanent and run bundles were earned, and how many. Totals are rebuilt. Battle and timed bundles don't outlive their battle.

## How each planned feature fits
| Feature | How |
|---|---|
| Run upgrades (§25) | Bundle, lasts the run; replaces one-stat-per-upgrade |
| Meta tree (§21.2) | Unlock grants an ability, recipe or bundle; investing raises a bundle's level |
| Tiers (§23.2), castle tiers (§19.2) | Swap the recipe; bundles carry over |
| Cleave, crit, leap (§23.2) | Abilities on the attack timer |
| Pikeman counter (§23.1) | Modifier with a condition on a label |
| Leader aura (§19.4) | Bundle while in range |
| Leader death penalty (§19.4) | Damage, or a bundle on the castle |
| Castle in a match (§9.4) | Battle-long bundle scaled by group size; biome picks which |
| Special moves (§20.2), formations (§21.3), tile events (§21.4) | Board systems; may grant bundles or spawn recipes |
| Outposts by level (§6.6) | Formula supplies base stats |
| Sub-boss, boss (§7A) | Recipes with more abilities |
| Flying, anti-air (§10.3) | Labels; targeting checks them |
| Shield | Own component: a second pool in front of health |
| Poison / stun | Ticking effect / "unable to act" status |
| Damage types | Slot on every hit |
| Terrain, later worlds | Bundle on whoever stands there; world settings may grant bundles |

## Found in today's code (read, not played)
- An upgrade holds one target, one stat, one amount; saves hold totals without sources.
- `GatherMoveSpeedDef.tres` ("Fast Gather") targets archers' damage. `BattleRoot.spawn_unit_from_def` also sets the gatherer role after upgrades, so a gatherer-targeted upgrade would miss.
- `Unit._recompute_stats_from_def` passes `Role.COMBAT` where `Target.COMBAT_UNITS` is meant; no current upgrade uses it.
- Every unit has armor 2 and regen 1 per 3 s from component defaults.
- `HealthComponent.max_health` setter: lowering it can leave a living unit at 0.
- `BattleState.player_damage_bonus` is a second damage path; `grant_temp_buff_to_player_units` is empty; `DEFENSE_ADD` and `UnitDef.melee/ranged_damage_mult` are never read; `CastleArcher` has its own crit code.

## Steps
1. ✅ *(built 2026-12-17)* **B5: recipes and the stat sheet.** Every unit's numbers in a recipe, read through the sheet; armor and regen moved in at today's values. *See: edit a Knight in the Inspector, it changes on the field.* Run upgrades keep working by feeding the sheet.
2. ✅ *(built 2026-12-18)* **B12: bundles.** As built: fractional damage carries to the next hit; `BattleRoot.grant_bundle_to_player_units` gives a buff to everyone on the field. Bundle resource, lifetimes, stacking, caps, decimals; run upgrades become bundles; the upgrade bugs above and the save format fixed. *See: a throwaway 10-second King's Blessing in the sandbox raises several Knight stats, then they return exactly.* Needs shared files (`Core/Game.gd`, `RunStateIO.gd`): ask first.
3. ✅ *(built 2026-12-21)* **B10: buildings** use the same sheet and components. As built: `BuildingDef` recipes (castle, outpost; `OutpostDef` adds `spawn_count`); a building's `TileStructure` holds its recipe, stat sheet and current HP, and its `StructureView` gets Health, Armor and Regen and writes health back; one damage path. Castle Archers: a recipe only (an upgrade to buy later). *See: save `CastleDef.tres` with armor 2 mid-battle; hits on the castle shrink by 2.*

Build only this. Crit, cleave, shields, poison, conditions, auras and damage types get built with the first feature that needs them.
