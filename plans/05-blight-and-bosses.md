# Plan 05: Blight, levels, bosses and focus

**Status:** approved 2026-12-02 (work item C1). Steps 1–2 built 2026-12-29 (A1); steps 3–4 2026-12-29 (A4, A2); step 5 2027-01-01 (B7).
**Goal:** build the 2026-10-06 decisions (design doc §6.0, §6.6, §7A, §8.4) plus the 2026-12-02 settlements below, in steps that can each be played.
**Out of scope:** later worlds and their biomes, outpost types by biome, matching upgrades, tile events beyond sharing the token idea, real meta rewards for bosses, retuning battle speed and power (C3).

## The rules in short
1. Every new tile has a 1-in-5 chance of being blight; otherwise it is one of four biomes. Blight is the fifth color. *Why: with 4 colors, cascades were too frequent to plan around (simulated: 62% of matching moves cascade with 4 colors, 43% with 5).*
2. A blight tile hides a real biome (never Water) and takes its **points** (1–5) from the **World Blight pool** when it appears. If the pool is short, it takes what is left.
3. Only blight matches kill blight: 1 point, +1 per tile beyond 3. The rest of the match's points return to the pool. Matched blight tiles are removed like any others; nothing is revealed in matching. *Example: 1-1-2-2 holds 6, kills 2, returns 4.*
4. Unmatched blight tiles become one outpost each, at the tile's level (no merging). A destroyed outpost's points are gone; a survivor's go back to the pool. Nothing else carries over.
5. When the pool reaches a **sub-boss mark**, a sub-boss comes with the next deal. Marks fire once each, at most one per round, and cannot be skipped.
6. When the pool is empty and another blight tile would appear, the **final boss** comes in that same round, even partway through matching. Points still on the board don't delay it.
7. **Only the enemy castle's death wins the run.** Your castle dying, or time running out with the enemy castle or a sub-boss alive, loses it.
8. A full clear (every outpost destroyed, at least 5 at battle start) pays power, not pool removal.

## World settings (World 1 starting points)
Kept together in one place per world, so a later world is a new set of values, not new code.

| Setting | World 1 |
|---|---|
| World Blight pool | 100 |
| Blight share of new tiles | 20% |
| Point range per tile | 1–5 (World 1's range, not a ceiling for the game) |
| Level weights | table below |
| Base outpost level | 0 (outpost level = base + points) |
| Blight match power | 1, +1 per tile beyond 3 (worked out in one place, so upgrades can change the base, the extra-tile bonus, or multiply it) |
| Sub-boss marks | 75 |
| Dust per blight tile matched | 2 |
| Full clear | second upgrade pick; needs 5+ outposts |

| Round | L1 | L2 | L3 | L4 | L5 |
|---|---|---|---|---|---|
| 1 | 75 | 22 | 3 | 0 | 0 |
| 3 | 60 | 30 | 8 | 2 | 0 |
| 5 | 45 | 35 | 15 | 4 | 1 |
| 7 | 30 | 37 | 22 | 8 | 3 |
| 9 | 18 | 32 | 30 | 14 | 6 |
| 11+ | 10 | 25 | 33 | 21 | 11 |

(Percent. Even rounds sit halfway between their neighbors.)

**Outpost strength is a formula, never a table ending at 5.** Start: HP = level-1 HP × (1 + 0.5 × (level − 1)), so level 5 is 3× and level 25 is 13×. Spawn weight = level. Level-1 HP stays at today's value until C3.

## Boss numbers (placeholders, as multiples)
C3 and C5 will change raw HP, damage and speed, so these are relative to a level-1 outpost or an ordinary raider.

| Thing | Start |
|---|---|
| Sub-boss | 6× a level-1 outpost's HP; spawns with the weight of a level-5 outpost; unmatchable, movable |
| Sub-boss reward | a second upgrade pick that round |
| Enemy castle | 10× a level-1 outpost's HP; movable like a sub-boss; in the opening deal it never lands on the 8 tiles around your castle |
| Boss unit | 5× a raider's HP, 2× damage, 0.6× speed; one ability: a slam hitting everything in reach every 6 s |
| Boss-unit-dead bonus | placeholder: higher carry-out (real reward with the meta tree) |

## What the simulation predicts
Throwaway simulation, 7×7 board, 3 moves, 200–250 runs per player type. The player types are guesses: weak kills 20% of outposts, average 45%, strong 70%. It models the pool, not combat, so nobody's castle ever dies in it.

| | Weak | Average | Strong |
|---|---|---|---|
| Sub-boss (mark 75) | round 7 | round 5 | round 4 |
| Final boss | round 12 | round 9 | round 8 |
| Outposts in an ordinary battle | 10 | 9 | 7 |
| Outposts in the boss battle | 8 | 7 | 5 |

Pool size moves the boss round: 80 gives 10 / 7 / 7, 120 gives 14 / 10 / 9, 150 gives 16 / 12 / 11. Matching does a fifth to a quarter of the killing; battle does the rest.

## Steps
Model in brackets. "Shared" files mean stop and ask first (RULES §6). Saved runs from before step 2 are ignored: `RunStateIO` already drops a mismatched version, so step 2 raises the version.

**Before step 1: tile recipes (A6, added by the C4 foundation check, 2026-12-28; built 2026-12-29).** Each biome becomes one Inspector card read by matching, battle and board-making, so step 2 adds blight as a fifth card. Step 4's World Settings then also take the biome odds, moves, mine chance and the match payout rule.

**Step 1. Move blight out of `Board.gd` (A1, first commit) [Opus High].** ✅ Built 2026-12-29 (also `BoardSaveIO`). Extract `BlightManifest`, no behavior change (asked for by the matching review).
*Files:* `Board/Board.gd`, new `Board/BlightManifest.gd`. *Test:* all suites, unchanged. *See:* nothing different.

**Step 2. Blight color and the pool (A1) [Opus High].** ✅ Built 2026-12-29: `BlightManifest` owns the pool; tunables on the Board node until step 4 moves them to World Settings; look card `Board/Blight/BlightDef`; `BlightPoolTest`. Dust still 1 per tile (step 4). Rules 1–4: the roll, hidden biome, color matching, points drawn and returned, survivors returned, level passed to the outpost (today every outpost is created with value 1). Removes `carryover_blight`, `pending_blight`, round pressure and the `PRESSURE_ADD` run upgrade's effect. Level weights fixed at round 1 for now. **Temporary win until step 8:** surviving the battle of the round in which the pool ran dry.
*Files:* `Board/*`, `BlightConverter` (shared), `Core/TileEntities/` (shared), `Game.gd` (shared), `RunStateIO.gd` (shared), `UI/UI.gd` (shared, bar labels), `BattleRoot.gd` and `OutpostTileStructure.gd` (lane B: agree first), `RoundResolution.gd`, `MerchantSystem.gd`. *Tests:* new `BlightPoolTest` (no points created or lost across deal, match, refill, battle and save), `MatchingRulesTest`, `RunStateSaveTest`.
*See:* a fifth kind of tile, the bar falling as tiles appear and rising when you match.

**Step 3. Make blight readable (A4) [Sonnet; ✅ built 2026-12-29; cut down 2026-12-29: the gem look from A1 already reads well].** Tile look, point pips, World Blight and In Play on the bar, dust popups, round report lines.
*Files:* `Board/BoardView.gd`, gem view, `UI/BlightBar.gd`, `UI/UI.gd` (shared), `UI/Resolution/`. *See:* you can tell a 1 from a 4 at a glance. Judged by eye.

**Step 4. Level ramp and world settings (A2) [Sonnet].** ✅ Built 2026-12-29 (`Board/WorldSettings.gd`, `World1Settings.tres`). Settings resource, weights per round, dust per blight tile.
*Files:* new settings resource, `Board/BlightManifest.gd`, `MatchingSystem.gd`. *Test:* rolled levels match the weights within tolerance per round. *See:* early tiles mostly 1s, later 2s and 3s.

**Step 5. Outposts by level (B7) [Opus Medium; ✅ built 2027-01-01].** HP formula, shared timer weighted by level. The tick stays at 8 s (set later by C5), not 2 s. Numbers in `OutpostDef.tres` (`hp_gain_per_level` 0.5, `spawn_weight_gain_per_level` 1.0). Sandbox shows four outposts at levels 1, 2, 3, 5 and a Raiders button; `OutpostLevelTest`.
*Files:* `Core/EnemySpawnSystem.gd`, `Battle/Structures/Outposts/`. *Test:* pick frequency follows level; a level-25 outpost works. *See:* higher outposts are tougher and busier. Judge in the battle sandbox (B4).

**Step 6. Tap to focus (B2) [Opus Medium].** §8.4; gatherers ignore focus.
*Files:* `Battle/`, `UI/UI.gd` (shared). *Test:* focus priority, fights back, follows, ends on death. *See:* tap a tile, pause, pick a target.

**Step 7. Sub-bosses (B3) [Opus High].** Event-token queue (shared with later tile events), marks, the sub-boss, do-or-die.
*Files:* `Board/` (token placement), `Battle/Structures/`, `Game.gd` (shared), `RunStateIO.gd` (shared: fired marks are saved). *Tests:* marks can't be skipped, one per round, saved and restored. *See:* at 75 a special tile arrives; not killing it ends the run.

**Step 8. Final boss and the real win (B8) [Opus High].** Enemy castle, boss unit, win and lose rules; removes the temporary win.
*Files:* `Battle/`, `Game.gd` (shared), `Board/` (token). *Tests:* only castle death wins; timeout loses; fires mid-matching; survives save and resume. *See:* a complete run with a real ending.

**Step 9. Full-clear and sub-boss rewards (A5) [Sonnet].** Second upgrade pick.
*Files:* `RoundResolution.gd`, `UpgradeSystem.gd`, `UI/Resolution/`, `Game.gd` (shared). *Test:* 5+ outposts and none left pays; 4 doesn't. *See:* two picks after a clean sweep.

**Step 10. Update the docs, archive this plan.** Design doc, ROADMAP, wiki; re-run `EconomySim`, whose numbers step 2 changes.

Order: 1, 2, 3 and 4 in lane A, then 5 (after B4), 6, 7, 8 and 9. Step 6 can run earlier, but not beside a step that needs `UI/UI.gd`.

## Tuning by feel
The developer plays and says how it felt; this says what to turn first.

| If it feels like… | Turn first | Then |
|---|---|---|
| Runs drag on | pool smaller | levels rise faster |
| The boss comes too soon | pool bigger | levels rise slower |
| Matching blight isn't worth a move | Dust per blight tile up | blight match power up (shortens runs) |
| I ignore biomes and only chase blight | Dust per blight tile down | |
| The board is all blight, or too little | blight share | |
| Too many outposts | blight share down | moves per round up |
| A high-level outpost doesn't feel scary | HP per level up | spawn weight steeper than level |
| Battles are too crowded | spawn tick slower | (C5) |
| The boss surprised me unfairly | a warning when the pool is nearly dry | boss comes the next round instead |
| The sub-boss ends too many runs | its HP | move its mark lower (later) |
| A run's middle is flat | add a second mark at 50 | |
| Full clears happen too often | raise the 5-outpost minimum | smaller reward |

## Risks
- **Battle has to do most of the killing.** If players kill under about 20% of outposts, runs get long (10%: about 14 rounds, 0%: about 20). Watch after step 5.
- **Step 2 is large and crosses lanes.** Step 1 exists to shrink it; the point-conservation test is the safety net.
- **Income changes:** a fifth of tiles no longer pay a biome resource. Prices wait for A3.
- **Hidden Water excluded** means about 20% of the battle map is Water instead of about 25%. Revisit with ships or flyers.

## Left open
Later worlds: base level plus 1–5 points, or simply bigger numbers (World 1 plays the same). Outpost type by level and biome, merging, and matching upgrades are in `PARKING.md`.
