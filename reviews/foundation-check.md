# Foundation check (C4, 2026-12-28)

Tested against the vision, not tidiness: **can you tune it in Godot, is it built from small parts, can it hold what is planned** (blight levels, bosses, tiers, tile art, new biomes, meta tree, leader kit). Builds on the September reviews (`matching-board-review.md`, `dead-code-report.md`, plan 03) and doesn't repeat them. Battle was read only where B5, B10 and B12–B14 didn't reach.

**Overall: the bones are still fine.** One piece should be rebuilt before blight. The rest are small fixes, or can wait until their feature starts. Cost: S = part of a chat, M = one chat, L = several.

## Before A1

| Part | Verdict | Plain reason | Blocks | Cost |
|---|---|---|---|---|
| **What a tile kind is** (Field, Forest, Mountain, Water) | **Rebuild** into one Inspector recipe per biome | A Forest's facts are typed into 7 code files: its resource (`TileEntity`), gem color and picture (`Gem`), battle picture (`TerrainTileRenderer`, `TerrainTile`), walking speed 0.75 (`MovementComponent`), the 1-in-4 roll (`Board`), the merchant's list. None of it is in the Inspector, and a new kind means editing all 7. | Blight as the fifth color (A1: 1-in-5 roll, hides a biome), roll weights per world (A2), tile art, later biomes (swamp, desert) | M |
| Board numbers (moves 3, world blight 10, mine chance 3%) | **Fix, already planned** | They're on the Board node in the scene, so they can be tuned, but not as a per-world recipe. Payout (3/4/5 tiles → 1/2/3, 1 dust a tile) is typed in `MatchingSystem`. Plan 05 step 4 (A2) makes a World Settings recipe; add moves, mine chance and the payout rule to it. | Later worlds as "new values, not new code" | S (inside A2) |
| `Board.gd` (905 lines) | **Keep**, split as planned | Already known. Plan 05 step 1 pulls blight out first. A1 changes the save too, so pulling out save/load at the same time is cheap. | Nothing | S (inside A1) |
| Matching rules, `TileEntity`, tile modifiers | **Keep** | Correct and tested (September). A tile owning its terrain, blight, modifiers and building is the right shape for blight tiles and tile events. Deposits already have recipes. | Nothing | none |

## Small fixes (one housekeeping chat, any time no code lane is in `Game.gd`/`UI.gd`)

| Part | Verdict | Plain reason | Cost |
|---|---|---|---|
| `Game.gd` talking to `UI.gd` | **Fix** | About 20 calls go by name and first check the name exists ("if UI has `refresh`, call it"). If a name changes, nothing errors; the button quietly stops working. Typed calls let Godot catch it. Worth doing before the boss win and lose rules (plan 05 step 8) rework this flow. | S |
| Dead code in `UI.gd` | **Fix** | About 150 lines of old modal code left commented out. Delete. | S |
| Flaky `GatherLoopTest`, `BattleSandboxTest` | **Fix** (parked) | Random boards sometimes make the test impossible. Give them fixed boards. | S |
| Project still named `puzzle-test`, unused C# section | **Fix** (known) | Rename once the real name is picked; drop the C# section now. | S |
| Lumber mill | **Fix** (known) | A copy of the mine, including a "figure out what this builds on" note. Delete it until lumber is designed. | S |
| **Old art** | **Your call** | 408 of 445 art and font files are unused: unit sprite sheets in 6 colors, decorations, effects, a UI kit, 7 fonts, 3 old water gems. In use: the 5 gem pictures, castle, house and tower, resource icons, one button set, 4 fonts. They break nothing; they cost import time and clutter. | S |

## When its feature starts (not before)

| Part | Verdict | Plain reason | Blocks | Cost |
|---|---|---|---|---|
| Unit list | **Fix** before the roster grows | Battle has one slot per unit (Knight, Archer, Farmer, Miner), the buy buttons list those four by name, and run-upgrade targets are a fixed list of those names. A Pikeman means code in 3 places. Make it one roster list in the Inspector, and target by tag. | Unit roster and tiers (§23) | S |
| Meta shop | **Rebuild** with the meta tree | One upgrade, its name and cost (10 dust) typed in code; carry-in cap 10 too. Only 140 lines, nothing worth saving. Meta upgrades become recipes using bundles. | Meta tree (§21.2) | S (the tree itself is L) |
| Leaders | **Fix** with the leader kit | A code class per leader; Scout's +1 move and free gatherer are typed. Make leaders recipes: number effects as bundles (+1 move already exists as one), verbs as small ability scripts. The ability recipe is an empty stub today. | Leader kit (§19.4) | S–M |

## Keep, nothing to do
Phase flow in `Game.gd` (simple; holds the boss rules) · saves (`RunStateIO`, `MetaBank`, `SaveSwitch`) · board size (`BoardLayout`) · input (`BoardController`) · camera · battle components, brains, recipes and bundles (B5, B10, B12–B14) · `BattleRoot` (big, but B-lane items keep splitting it).
