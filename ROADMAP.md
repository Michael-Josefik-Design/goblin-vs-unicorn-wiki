# Goblin vs Unicorn — Living Roadmap

> The single place to track what's built, what's broken, and what's been decided.
> Design intent lives in `Assets/GameDesignDoc.md`. This file tracks **status**.
> Update it whenever something ships, changes, or gets decided. Last updated: 2026-12-29.

**Status legend:** ✅ built (seen in code) · 🟡 partial / rough · ⬜ not started · ❓ needs verification (code exists, not yet play-tested by us)

> Note: statuses began as a code read on 2026-09-21 and have been updated as things were built and tested. A full start-to-finish playtest is still to do.

---

## Where we are (one paragraph)

The full game loop exists in some form: **Meta screen → new run → Matching (7×7 board) → Battle (units, outposts, castle, timer) → Resolution (report + pick an upgrade) → next round**, plus a run-end and a Magic Dust stash that carries between runs. The foundation pass and the economy core's first four steps are done (see `Docs/Plans/`); the blight redesign is half built: blight is the fifth colour drawing from one World Blight pool (A1, 2026-12-29), readable, with levels that climb over the run and outposts that grow tougher and busier with level (B7, 2027-01-01); tap to focus and the bosses are next.

---

## What's next

The build order is the work list, `Docs/Work/WORKLIST.md` (private to the game repo). This file tracks status, bugs and decisions only. The older build order and milestone list that used to be here were folded into it on 2026-12-02.

---

## Phase 1 — Core architecture & data models

| Item | Status | Notes |
|---|---|---|
| `TileEntity` (terrain, blight, modifiers, structure) | ✅ | `Core/TileEntities/TileEntity.gd` |
| `GridSpot` | ✅ | `Board/GridSpot/` |
| Game state machine (Matching / Battle / Resolution) | ✅ | `Core/Game.gd`, enum `GamePhase` |
| Blight state (world pool, carryover, round) | 🟡 | Lives as fields on `Board.gd`, not a dedicated Resource |
| `WorldState` resource | ⬜ | Doesn't exist yet; world/run state is scattered across `Game`, `Board`, `MetaBank` |
| Global event/signal bus | ⬜ | Systems use direct signals + `game` back-references; no central bus |
| Autoloads: `MetaBank`, `ResourceRegistry`, `StructureRegistry` | ✅ | |

## Phase 2 — Matching phase (match-3 core)

| Item | Status | Notes |
|---|---|---|
| Board size from `BoardLayout` (odd sizes, width 5–7, height 5–9), castle at centre | ✅ | Default 7×7; leaders can override; debug key **7** cycles sizes. See `Docs/Plans/01-board-layout.md` |
| Spawn, swap, gravity, cascades | ✅ | `Board.gd`, `BoardView.gd`, `BoardController.gd` |
| Group-based match detection (L/T/cross) | ✅ | `MatchingSystem.gd` |
| Wave-based cascade resolution + combo multiplier | ✅ | `_chain_multiplier`: 1.0× / 1.25× / 1.5× / 2.0× for chains 1/2/3/4+ — confirmed intentional (matches original design chat), not an arbitrary guess |
| Match-4/5 "keep" tile behaviour | 🟡 | See Phase 2 detail row above — documented in design doc §20.6 now |
| Move counter, resource rewards | ✅ | |
| Starting-board has no pre-made matches | ✅ | `_reroll_until_no_starting_matches` |
| No-valid-moves ("deadlock") detection | ⬜ (rejected, 2026-09-23) | Not needed: every adjacent swap is legal here whether or not it matches (repositioning terrain/blight on purpose is valid play), so a "stuck, no legal move" state can't occur. See design doc §22.3 correction and Decisions log. |
| "End matching phase early" action | ✅ | HUD button (`UI/main.tscn` RoundInfo row), gated to a real, always-usable `Board.end_matching_phase_early()`. Requires a confirm dialog naming the actual remaining move count before it does anything, so an accidental thumb-tap can't cost moves. Tested (`_Debug/EndPhaseEarlyTest`). §22.3 |
| Board regenerate / "mulligan" | ⬜ (cut, 2026-09-23) | Its only remaining justification ("I dislike this board") was speculative and never separately validated — see Decisions log. Not building until real playtesting shows an actual need. |
| Diagonal swap (cardinal already built) | ⬜ | 2 moves vs. 1 for cardinal; baseline for all leaders |
| Special-move system (prepped orbs, slots, scrolls) | ⬜ | Full design in `Assets/GameDesignDoc.md` §20. Consumes a regular move, doesn't add one; slots = permanent unlock, move-count-per-phase = in-run growth |
| Match-4/5 "keep" tile (modifier / chest at run center) | 🟡 | **Already built** (`apply_match4_mods_at`, `apply_match5_chest_at`) — just mountain-only for match-4, chest not biome-flavored. Closer to spec than the roadmap previously showed |
| Enemy-leader "turn" during matching | ⬜ (rejected) | Considered and explicitly rejected — enemy pressure stays passive (§20.5) for legibility/simplicity |

## Phase 3 — Blight system

| Item | Status | Notes |
|---|---|---|
| **Blight model redesign (2026-10-06)** | 🟡 steps 1–5 of 10 built | Design §6.0, §6.6, §7A. Plan: `Docs/Plans/05-blight-and-bosses.md`. Readable (A4, 2026-12-29): labelled bar, outpost levels, report lines. Level ramp and World Settings card (A2, 2026-12-29). Outposts by level (B7, 2027-01-01). Next: tap to focus (B2), bosses (B3, B8) |
| Blight as the fifth colour, World Blight pool | ✅ ❓ | A1 (2026-12-29). `Board/BlightManifest.gd`: each new tile 20% blight (`blight_share`), level from round-1 weights, points drawn from the pool (100), hidden biome never Water; only blight matches blight. Numbers now on the World Settings card (A2). `BlightPoolTest` proves no point is made or lost. Old pressure, carryover and pending pool removed; the Seething Evil upgrade deleted |
| Match power destroys blight | ✅ | Only blight matches: `BlightManifest.kill_power` (1 + 1 per tile beyond 3, both on the Inspector); the rest return to the pool. Dust per blight tile is 2 (World Settings card) |
| Outposts carry their tile's level; survivors return to the pool | ✅ | Level stored on the outpost (`blight_value`); strength by level built (B7) |
| Win condition | 🟡 temporary | Survive the battle of the round the pool ran dry (`BlightManifest.dry_round`); the final boss replaces it (B8) |
| Difficulty escalation per round | ⬜ | Level ramp (A2) and event tokens (B3) |

## Phase 4 — Phase transition

| Item | Status | Notes |
|---|---|---|
| Board locks at move depletion | ✅ | `matching_phase_ended` → `start_battle_phase` |
| Gems → terrain tiles | ✅ | `Battle/Terrain/` |
| Blight → Enemy Outposts | ✅ | `Core/BlightConverter.gd` |
| Transition animation / clarity of phase change | ⬜ | Design principle: "strong distinction between phases" |

## Phase 5 — RTS battle layer

| Item | Status | Notes |
|---|---|---|
| Battle timer + pause | 🟡 | Timer works; default now 60s (exported). No speed controls |
| Unit spawning from resources / dust | ✅ | Knight, Archer, Farmer, Miner defs; Raider (enemy) |
| Outposts spawn enemies periodically | ✅ | `EnemySpawnSystem`: one shared tick (8 s, set on the node in `Core/main.tscn`) picks one outpost at random, weighted by level (B7, 2027-01-01) |
| Outpost level scales with blight | ✅ | B7 (2027-01-01): HP = recipe `max_hp` × (1 + `hp_gain_per_level` × (level − 1)), pick weight = 1 + `spawn_weight_gain_per_level` × (level − 1); both in `OutpostDef.tres` (0.5 and 1.0: level 5 has 60 HP and is picked 5× as often as a level 1). No top level. `OutpostLevelTest` |
| Outpost clustering (merge adjacent heavy-blight tiles into one bigger outpost) | ⬜ | Full rule in §22.5 — deterministic threshold, not a chance roll. Today: strictly 1:1, `Core/BlightConverter.gd` |
| Unit brains (player / enemy / gather) | ✅ | `Battle/Units/Brains/` |
| Who fights whom: engagement, retaliation, threat scoreboard | ✅ | Built 2026-12-20 (B13), design §10.6. `ThreatComponent` on every unit; shared rules in `ThreatRules.tres`; tests in `ThreatTest` |
| Components (health, combat, movement, gather, armor, regen) | ✅ | Good composition-over-inheritance pattern |
| Stat sheet and bundles (buffs, upgrades, auras) | ✅ | Design §26, `Docs/Plans/06-building-blocks.md`. Stat sheet (B5) and bundles (B12, 2026-12-18) for units: run upgrades are bundles, timed buffs count down, caps in `StatCaps.tres`. Buildings (B10, 2026-12-21): castle and outpost recipes (`BuildingDef`), shared Health/Armor/Regen, one damage path in `StructureView`; tests in `StructureTest` |
| Castle HP carries across rounds | ✅ | Decided 2026-10-06; built 2026-12-23 (B14). The board keeps one castle for the run (`Board.run_castle`), so HP and lasting bundles carry between rounds; saves keep both (bundles by file); a new run makes a fresh one. Tests in `CastleCarryTest` |
| Outpost destruction purges blight permanently | ✅ | `BattleRoot._on_outpost_destroyed` |
| Structures: castle, mine, lumber mill, chest, merchant | ✅ | `Battle/Structures/` |
| Tile actions popup (tap a tile in battle) | ✅ | |
| Flying units / AIR-vs-GROUND targeting | ⬜ | Confirmed requirement in design doc |
| Collision-aware movement, range stopping, no orbiting | 🟡 | Design doc lists as near-term |
| Surround: melee attackers spread around their target | ✅ | Built 2026-12-31 (B15), design §10.5. `Battle/SurroundSpots.gd` (front ring + waiting ring), movement walks to the booked spot; knobs in each `UnitDef` (Surround group); sandbox draws the spots; tests in `SurroundTest` |
| Pikeman unit (anti-cavalry role) | ⬜ | v1 roster target: Knight, Archer, Pikeman. §23.1 |
| Unit tier axis (Knight → Paladin, key-item unlocked) | ⬜ | Uses the "Unlock, then Invest" pattern, §21.2/§23.2 |
| Unit ability-kit axis (slots + small shared pool: cleave/crit/leap) | ⬜ | Reuses the leader kit mental model, built on existing attack-cooldown system, not a new resource. §23.2-23.3 |
| Player/enemy thematic pairing (teddy bear/goblin, unicorn/skeleton horse) | ⬜ | Art direction target, §23.4 |
| More unit variety (fisherman, cavalry, mage, etc.) | ⬜ | Deferred past v1 roster |
| Enemy variety by biome + level | ⬜ | Only Raider today |

## Phase 6 — Resolution & world progression

| Item | Status | Notes |
|---|---|---|
| Resolution report overlay | ✅ | `UI/Resolution/` |
| Pick-1-of-3 run upgrade after each round | ✅ | `UpgradeSystem`, 5 upgrade defs |
| Multi-round loop with persisting blight | ✅ | |
| Victory check (world + carryover blight = 0) | ✅ | `Game._victory_check` |
| Loss → run ends, dust banked to MetaBank | ✅ | `Game.end_run` |
| Post-mortem summary (peak blight, notable modifiers…) | 🟡 | Report has some stats; design wants more |
| **Save/load persistence — meta stash** | ✅ | `MetaBank` autosaves to `user://save.json` on every change, loads on startup. Tested (`_Debug/MetaBankSaveTest`) |
| **Save/load persistence — matching-phase run resume** | ✅ | `RunStateIO` + `Board.get_save_data()`/`load_from_save_data()`. Autosaves at matching-phase start and after every fully-resolved move. Tested (`_Debug/RunStateSaveTest`) |
| **Save/load persistence — battle-phase resume** | 🟡 | Deliberately restarts that battle from its beginning rather than a live mid-fight resume (see `Docs/Plans/02-save-persistence.md`) — implemented and tested, not a gap |
| **"Resume your run?" UI prompt** | ✅ | Built entirely in code (a `ConfirmationDialog`, no scene changes) — shown on launch if a save exists. Tested (`_Debug/ResumePromptTest`) |
| Meta shop / permanent upgrades | 🟡 | `MetaShopOverlay` exists; `Core/Upgrades/Meta/` is empty |
| Magic Dust carry-in cap | 🟡 | Works; slider UI is a "later" comment |
| Castle Refinery (Refined Magic) | ⬜ | Mid/late game |

## Other systems already present

| System | Status | Notes |
|---|---|---|
| Leaders (`Leader`, `LeaderScout`: +1 move, free gatherer) | 🟡 | One leader; `LeaderAbilityDef` is an empty stub, no leader select, no field-presence/summon system, no kit-slot or cap-growth model. Full target design now in `Assets/GameDesignDoc.md` §19.4. Ability ideas (Foresight, Meteor Shower, etc.) in `Docs/history-and-vision-notes.md` |
| Castle tiers (Motte-and-Bailey → keep) + garrisoning | ⬜ | Design only, §19.2. Today the castle is a fixed structure with no tier or garrison concept |
| Unit role slots + tiered rank-up (Knight → Paladin, etc.) | ⬜ | Design only, §19.3. Today units are separate fixed defs (Knight, Archer, Farmer, Miner) with no slot/tier relationship |
| Merchant shop (mid-battle, buys run upgrades + resource trades) | ✅ | Two real bugs found and fixed: (1) dead code threw a startup error and made the feature look broken; (2) selecting "Open Merchant Shop" from the tile-action popup immediately closed the shop it had just opened — the generic popup-close-after-action step didn't know this action opened a bigger modal. Fixed via a new `TileAction.opens_own_modal` flag. `_Debug/MerchantShopTest` now exercises the real tap-popup-select path (not just calling the action directly), and was confirmed to fail without the fix. Two layout/UX fixes today: the modal panel's inner box was pinned to a hardcoded 40x40px in its scene file regardless of the code trying to make it fill the screen (fixed — now fills the board area); given a temporary red-tinted debug background + white text so it's obviously a full-screen modal, and Card icons show a checkerboard placeholder instead of hiding when there's no real icon yet. All deliberate placeholder styling, not final art. A third real bug found via screenshot: the X close button was never actually wired to anything — BoardModalPanel's close-button connection lived in an unused setup() method that nothing ever called; the only real caller used set_title() directly. Moved the wiring into _ready() so it can't be skipped. Battle art is still a placeholder sprite |
| Resource registry/bank/HUD | ✅ | Food, wood, stone, water, iron ore, Magic Dust |
| Deposit modifiers (iron deposit) | ✅ | |
| Tiered/nested loot tables | 🟡 | `Resources/GemLootTable.gd` is a flat, non-tiered stub — needs growing into the shared-subtable system, §21.1 |
| Meta upgrade tree (key-item unlock + gem-investment leveling) | ⬜ | Full design in §21.2 ("Unlock, then Invest" — now a named house pattern used across castle/leaders/moves/upgrades). `Core/Upgrades/Meta/` is still an empty folder |
| Environmental formations (moat, wall, etc.) | ⬜ | Curated diegetic patterns only — general P&D-style shape-bonus system explicitly rejected. §21.3 |
| "Devil in the Tile" special events (egg, altar, + backlog) | ⬜ | Category design in §21.4; build order is egg-style first (reuses blight's counter architecture), altar after leader summon/targeting exists |
| Player unit targeting/priority system | ⬜ | Confirmed **does not exist** — `PlayerBrain` is fully autonomous today. Needed for leader-targeted abilities (§19.4); a general rally-point/unit-command system was explicitly rejected |
| Debug tools | ✅ | `_Debug/` |

---

## Tech debt / cleanup list

**Done 2026-09-21**
- ✅ Leader ability was called twice per round. Harmless in effect (the first call was reset before it counted, so the Scout really gave +1), but removed the dead call and the confusing debug print.
- ✅ Dust carry-in was withdrawn twice at run start (up to 2× the cap). Removed the duplicate block.
- ✅ Two separate dust stashes in `MetaBank`: run-end dust went into `resources`, but the Meta shop spent from `magic_dust_stash`, which nothing ever filled, so upgrades could never be bought. Now one stash (`MetaBank.get_dust()`).
- ✅ Lumber mill structure id was copy-pasted as `&"mine"`; now `&"lumber_mill"`.
- ✅ Battle length default 10s → 60s (still exported; press **P** in-game to skip a phase while testing).
- ✅ Renamed `Core/BlightSystem.gd` → `BlightConverter.gd` and `DebugConroller.gd` → `DebugController.gd`.
- ✅ Removed duplicate unused `_on_outpost_spawn_unit_requested` in `BattleRoot`.

**Still open**

- No save system seen: `MetaBank` is in memory, so the stash resets when the game closes. (To confirm.)
- Big files: `Board.gd` 905 lines, `BattleRoot.gd` ~750, `UI.gd` 616 (about 150 of them dead, commented out). Keep extracting; A1 splits blight and save/load out of `Board.gd`.
- Tight coupling: `Game` calls UI by method-name strings (housekeeping, before B8); `Board` and `BattleRoot` hold a `game` back-reference. Move toward signals.
- Units are listed by name in 3 places, the meta shop and leaders are typed in code (fixed with their features; see `Docs/Reviews/foundation-check.md`).
- 408 of 445 art and font files are unused (decided in housekeeping).
- `Board._reset_round_counters()` is flagged `TODO: MOVE THIS TO ROUND RESOLUTION`.
- Blight distribution rules (clustering, castle bias, biome bias) still to be designed into the live code.
- Project is still named `puzzle-test`; unused `[dotnet]` section in `project.godot`.

## Bug list

### First real playtest — 2026-09-24 (rounds 1–3; battle phase made further testing unreliable)

Findings below came from the developer playing, then a diagnostic probe (`_Debug/BattleProbe`, not part of the regression suite) that spawned a Knight + Archer into a real battle and measured what they actually did over 25 simulated seconds.

| # | Finding | Evidence / root cause | Status |
|---|---|---|---|
| B1 | **Units get stuck and never reach their targets** (Archers freeze ~10px outside their range for 7+ seconds; Knights freeze outside melee reach; first attack took 5–8s) | Water tiles are solid physics walls (collision polygon on the water atlas tile in `main.tscn`'s TileSet) but units steer in a **straight line** at their target — no pathfinding — so any lake in the way traps them against the shore. Probe showed `v=0` with terrain speed 0.55/0.75 (not the speed multiplier), i.e. physically blocked. Enemies have the same problem (they can't reach the castle around lakes). | ✅ fixed 2026-09-24 — `BattlePathfinder` (A* on the tile grid, water solid); units follow waypoints, re-plan on a 0.35s timer (not per frame), fall back to the closest reachable point if walled off. `_Debug/BattlePathingTest`: first attacks now 0–2s (was 5–8s or never) |
| B2 | `AttackSlotManager` ("node system" for attacking structures) is effectively dead code | Nothing ever called `set_slot_manager`, so it was never wired up at all (movement recomputed its own ring point). Decision: with pathfinding + range-stop + separation, slots aren't needed | ✅ removed 2026-09-24 |
| B3 | Outposts/chests have no `get_attack_radius()` → movement and combat treat them as zero-size points (only Castle and Unit are special-cased by type) | Outpost view has `radius_px = 18` but it's never read | ⬜ open |
| B4 | Melee reach feels wrong for Knights | `UnitDef.melee_range = 50` on top of an 18px body radius ≈ attacks from ~68px, ~3.5× an outpost's visual radius | ✅ `melee_range` 50 → 14 → 4 (tune per unit in its def; melee units now touch what they hit). Units also no longer hard-collide with each other (terrain only); soft separation (radius 17 → circles touch) spaces them |
| B5 | Brains re-pick a target from scratch **every frame**, no commitment; every target change also drops the unit's attack-slot claim → target flip-flopping (probe: 9–16 target switches per unit in 25s) | `PlayerBrain.tick()` / `EnemyBrain.tick()` | ✅ fixed — new `CombatBrain` base: brains "think" every 0.4s (random phase per unit; immediately if the target dies) instead of every frame, with target commitment (a unit already being fought is kept until it leashes out at 1.5× aggro). `_Debug/BrainTest` |
| B6 | All player combat units pile onto the single enemy structure closest to the castle | `PlayerBrain` rule 2 | ✅ decided 2026-09-24: keep — focused fire, defend-home-first. Refined 2027-01-01 (B16): also weighs the fighter's own walk, around water; design doc §10.5 |
| B7 | Battle timer is a small label in the bottom HUD, hard to see; battle is 60s and should be ~30s | `Game.battle_duration_sec = 60.0`; HUD layout | ✅ 30s; countdown bar + m:ss readout under the blight bar (`UI/BattleTimerBar`) |
| B9 | **Units still far apart in the real game** (found via the developer's screenshots after the first spacing fix) | The battle world is scaled to fit the screen (`Board.fit_world_to_rect` → `WorldRoot.scale`, ~0.5 on the dev window) but every unit distance check compared world-pixel distances against tile-pixel tunables, so spacing and reach came out ~2× too big. Headless tests ran at scale 1.0 and never saw it. Fix: `Unit.world_scale()`; reach, aggro, separation, gather range and waypoint distances all convert. `UnitSpacingTest` runs at scales 1.0 and 0.5 (verified to fail with the old behaviour: 70 tile-px apart, matching the screenshots). Also fixed: `_install_brain` left the old brain tickable until end of frame. | ✅ fixed 2026-09-24 |
| B8 | Resource costs / income numbers feel off | **Diagnosed 2026-09-25:** matching pays 1 item per tile (3× the reference game) and gatherers collect in place forever (~30 items per battle vs ~5–6 with a haul loop). Fix = economy core (plan 04). **Step 1 measured 2026-09-25** (see wiki → Economy → Income): skilled matching ≈ 32 items/round vs random ≈ 5; 1 Farmer ≈ 29 items/battle; Mine 1.2 iron/s, builds in 2s, doesn't persist; raiders often overwhelm 2 Knights. | 🟡 in progress |

---

## Decisions log

| Date | Decision | Why |
|---|---|---|
| 2027-01-01 | **Outposts by level (B7): HP = level-1 HP × (1 + 0.5 × (level − 1)); the shared spawn timer picks one outpost a tick, weighted 1 + 1.0 × (level − 1) (= its level). Both numbers in the outpost recipe. The tick stays at C5's 8 s, not plan 05's 2 s** | A formula of level with no top (design §6.6), so later worlds can have level 25 outposts (13× HP). In the recipe, not World Settings: they are the outpost's own stats, and a later world can have its own recipe. Plan 05 said "keep 2 s"; the later power pass set 8 s on purpose. Developer judged it in the sandbox (levels 1, 2, 3, 5 side by side): "feels right at the moment" |
| 2027-01-01 | **Next outpost (B16): a fighter with nobody to fight picks the outpost with the lowest walk from the castle + 0.5 × its own walk, both around water; measured from the fallen outpost's spot so a group stays together. Replaces "closest to the castle, straight line"** | Developer, B15 sandbox: Knights walked round a lake or across the map for an outpost barely nearer home. Defend-home-first and focused fire kept. Weight `outpost_own_walk_weight` in `ThreatRules.tres`, tuned by feel. Scoring from each Knight's own spot split a ring of 8 (test), hence the fallen outpost's spot |
| 2026-12-31 | **Surround built (B15): melee attackers book a spot on a ring around their target (unit, outpost, castle) and wait on a second ring behind when it's full; both sides; the brain may switch to a foe in sight with a free spot. Reverses the 2026-09-24 "no attack slots"** | C5 playtest (2026-12-30): "units pile up and can't get close enough to swing". Every attacker walked at the target's middle; only 3–4 of 6 Knights swung. Now 6 of 6 (`SurroundTest`). The developer chose one rule for both sides, wait-or-switch, and a sandbox view of the spots |
| 2026-12-29 | **Blight built as the fifth colour with one World Blight pool (A1). A blight tile is a normal square with points (and a biome underneath), not a fifth biome card; its look is one small card (`BlightDef`). Pool 100, 20% share and round-1 weights sit on the Board's Inspector until World Settings (A2). Dust stays 1 per tile until A2. "Dry" = pool empty and another blight tile would appear (that tile stays a plain biome); surviving that round's battle wins for now. Seething Evil (more pressure) removed** | The biome must survive under blight as battle ground, and a destroyed outpost leaves it. Dry uses the boss trigger so B8 swaps the win cleanly. Numbers kept together for A2 (developer agreed). Pressure no longer exists, so the upgrade had nothing to do |
| 2026-12-29 | **Tile recipes built (A6): each biome is one Inspector card (`BiomeDef` in `Core/TileEntities/Biomes/`): resource paid, gem colour and picture, battle ground tile, walking speed (0 = can't be walked on), castle allowed, merchant trades it. A square holds its card; saves store the card's id.** Until World Settings (A2) the board rolls every card equally (1 in 4). Walking speed is read through the pathfinder, which knows each square's card. Iron deposits list the biomes they grow on (Mountain) | A new biome or blight (A1) is then a new card, not edits in 7 files; the developer tunes biomes in the Inspector. Reading speed through the pathfinder (not hidden tile-sheet labels) prepares smarter routes later (prefer field over forest) |
| 2026-12-28 | **Foundation check (C4): keep the bones; rebuild one piece before blight, tile recipes (A6): one Inspector card per biome (resource, gem look, ground picture, walking speed) read by matching and battle. One square keeps its two looks (gem, ground).** Small fixes go to a housekeeping chat before B8; unit list, meta shop and leaders are fixed when their features start | Today a biome's facts are typed into 7 code files, so blight as a fifth color, per-world odds, tile art and new biomes would each touch all of them. Review: `Docs/Reviews/foundation-check.md` |
| 2026-12-28 | **The battle sandbox is a mode inside the game (B11): one tap on the dev-only Sandbox button (bottom-right) or the debug menu; Restart brings back the same board and units; nothing is saved while it is open** | The developer wants to tune with the Godot Inspector on live units; the old separate copy of the game hid them. One "don't save" switch (`Core/SaveSwitch.gd`) replaces the relaunch trick. The developer asked for an on-screen button rather than a key. An Inspector edit to one unit is lost on Restart; an edit to its recipe lasts until the game stops, never written to the file |
| 2026-12-23 | **Castle health carries across rounds (B14); no free repair between rounds to start** | Developer: the castle is your health for the run. A free repair can come later as an earned upgrade if runs feel too punishing. Bundles made in code (with no file) aren't saved; every real bundle lives in a file |
| 2026-12-21 | **Castle health is your health for the run: it can be healed, buffed and repaired in battle, and never refills between rounds on its own. Castle Archers stay a stub** | Developer, in B10. Archers were meant as a castle upgrade you buy, the first to playtest (drawbridge, moat, trebuchets floated, none decided). The code was found refilling the castle every round: B14 fixes it |
| 2026-12-21 | **Buildings use unit parts (B10): recipes, stat sheet, Health/Armor/Regen, one damage path; health kept on the tile; old saves need not load** | The developer wants components shared ("add Health to anything and it has health"). Health on the tile so it outlives the battle (and, after B14, the round). "We're nowhere near saves yet": no compatibility code for old saves |
| 2026-12-20 | **Engagement and threat built (B13). Raiders now also go for fighters they only see (reverses 2026-12-02); both sides use one scoreboard; a gatherer stops and fights an attacker in reach but ignores far hits; gatherers swing every 1.8 s (was 0.6)** | Developer: units that meet should fight, and watched it: "this all feels good for now". Claude added two guards to keep their order true: an enemy stepping in beside me takes over the fight, and a far shooter needs +30% and 20 points to break up a melee. Slower gatherer swings because armor cuts a farmer's and a raider's hit both to 1, which made them an even match |
| 2026-12-18 | **Engagement and threat planned (B13): units that meet stand and fight; order engaged > retaliation > vision > castle; built on a threat scoreboard with threat multiplier as a stat** | Seen in the sandbox: raiders walk on while fighting. The developer wants the StarCraft/Warcraft feel and room for a future tank class. Replaces B1's swing order (gatherer > fighter > structure). Gatherers will swing back weakly |
| 2026-12-18 | **Bundles built (B12): run upgrades and buffs are Inspector bundles; Fast Gather fixed (gatherers +10% speed, was archer damage); fractional damage carries hit to hit; one damage path; saves keep picks; run save version 2 (older run saves are ignored)** | Plan 06 step 2. The developer saw a 10-second King's Blessing raise a Knight's numbers and return them exactly. Old run saves weren't worth migrating (developer: nothing in them matters) |
| 2026-12-17 | **Unit recipes built (B5): every unit number lives in its recipe and is read through a stat sheet; saving a recipe while the game runs updates units on the field. Raiders got their recipe. Starting walk speeds: Knight 60, Archer 60, Farmer/Miner 50, Raider 70 (from 500/500/420/420/500)** | The developer tunes in Godot's Inspector. First live test: "everything way too fast"; a level-1 Knight should be 50–60, raiders slightly faster "so you have something to build towards". Battle pace is slow on both sides, outlast more than conquer (design §22.10). C3 folded in: speeds are set, judging them in full rounds is a playtest check |
| 2026-12-03 | **Plan 06 approved: one stat sheet per thing; buffs, upgrades and auras are named bundles of modifiers.** Built in B5 (recipes, stat sheet), B12 (bundles), B10 (buildings) | The developer wants every stat buffable and permanently upgradable, and a buff ("King's Blessing") to change a collection of stats. Design §26; changes §25's one-stat upgrades |
| 2026-12-03 | **Stacking: flat first, then percents add; chances take points; same bundle refreshes, different ones stack, repeated upgrade picks count; caps in the Inspector; decimals inside** | Readable and can't explode; whole-number damage made small percentages vanish (4 + 10% stayed 4) |
| 2026-12-02 | **Battle sandbox built (B4); units walk far too fast.** Direction, not numbers yet: about a quarter of today's speed mid-game, slower early, a bit faster late; arrows stay quick | The developer watched fights at several speeds: 0.25x felt right, but arrows still felt slow there. Numbers come in the pace pass (C3), as slower walking also lowers gatherer income |
| 2026-12-02 | **Tune in Godot: every unit and building gets an Inspector recipe, components are shared, the sandbox becomes a mode in the game (B5, B10, B11), then a foundation check (C4), all before blight (A1)** | The developer wants Godot's own workflow and modular parts. Nothing is sacred but the vision; rebuild what blocks it |
| 2026-12-02 | **The sandbox will get a board builder (B9) before saved setups** | Edge cases and tile-art combinations must be set up on purpose, not hoped for; saved setups should hold the whole board |
| 2026-12-02 | **Plan 05 approved.** Blight, levels, bosses and focus in 10 steps; all numbers are per-world settings tuned by feel | The developer plays and says how it feels; Claude says which number or mechanic that means. Plan 05 has the table |
| 2026-12-02 | **Only the pool counts for the boss trigger; it comes the same round, even mid-matching** | Simulated boss round 8–12, against 10–23 if the board's points also had to die; avoids a mop-up too small to match. Design §6.0 |
| 2026-12-02 | **Matched blight is removed like any match; the hidden biome only gives battle its ground, and is never Water** | A removed tile has nothing to reveal, and flipping in place brings back unplanned cascades; nothing could reach an outpost on Water. Design §6.0 |
| 2026-12-02 | **World 1's pool is 100; levels 1–5 are its range, not a ceiling; outpost strength is a formula of level** | Later worlds need bigger pools and tougher outposts for upgrades to be tested against. Design §6.0, §6.6 |
| 2026-12-02 | **Blight match power is an upgrade path** | The developer wants matching itself to grow (base kill 2, 3, multipliers). Design §6.0 |
| 2026-12-02 | **Outpost merging dropped for World 1, parked** | With points at 1–5 the "more than 5" rule never fires; sub-bosses are the landmark threats. Design §22.5 |
| 2026-12-02 | **Full clear pays power, not pool removal; needs 5+ outposts; sub-boss marks can't be skipped** | It already destroys every point on the board; more removal rushes the boss with fewer upgrades. Design §22.7, §7A |
| 2026-12-02 | **Raider targeting BUILT (plan 04 step 4).** Raiders keep walking while they swing; `Unit.swing_pause` (default 0) is the knob if gatherers die too easily; a chased gatherer past 1.5× vision is dropped | The developer worried a raider beside a Farmer just pummels it; the swing cooldown softens that, so try it and tune by play. `BrainTest` covers all six rules plus the leash |
| 2026-12-02 | **The work list (`Docs/Work/`) is the only build order; chats work one item each, in lanes (Board, Battle, Design)** | Two competing orders lived here; focused chats cost less and stay on track. Changes of mind are recorded with their why |
| 2026-10-06 | **Blight is a board colour + a shared World Blight pool.** ~20% of new tiles are blight (flat, not per-round); blight matches blight regardless of biome | Keeps the board readable and fragments the match pool at every stage. Replaces per-round blight counts. Design §6.0 |
| 2026-10-06 | **Each blight tile pulls its level from World Blight; short pool spawns the level it can pay; empty pool + a blight spawn fires the next event token** | One counter drives difficulty, the timer and the boss trigger. Design §6.0, §6.7 |
| 2026-10-06 | **Level ramp: weighted levels 1–5, level 1 most common early, weight moves up each round** | Blight gets stronger without filling the board. Numbers TBD by playtest. Design §6.0 |
| 2026-10-06 | **Match power destroys blight (not tile level); leftovers return to the pool; battle outposts that survive return points** | Matches the built rule (§6.3). Design §6.0 |
| 2026-10-06 | **Dropped whole-board blight and blight creep/spread-as-penalty** | Conflicts with the 20% readability model; a penalty for clearing blight is demotivating. Design §6.0 |
| 2026-10-06 | **Outposts spawn from a shared timer, weighted by level** | Level matters for how often an outpost acts, not just how strong it is. Design §6.6 |
| 2026-10-06 | **Sub-bosses (mid-run) and the final boss are do-or-die; event tokens sit at set points in the pool** | A mid-run checkpoint, Hades-style; new runs start from zero. Design §7A |
| 2026-10-06 | **Final boss: win = enemy castle dies only; lose = your castle dies or timer ends; boss unit attacks your castle, is much stronger, has abilities; bonus if boss unit is dead when castle falls (not time-scaled)** | One clear goal, a readable race, and a reward for clearing the guard. Design §7A |
| 2026-10-06 | **No creeping doom clock; castle HP does not regenerate between rounds** | A doom timer tied to travel speed felt like a timer wearing a monster costume. Design §7A |
| 2026-10-06 | **Battle control: tap a tile to pause and open its menu; blanket focus order on all combat units; focus is a priority, not blinders; tracks moving targets; lasts until dead or unfocused; pause is uncapped** | Focus fire is needed for sub-bosses and the final boss, and must fit indirect control. Design §8.4 |
| 2026-10-06 | **Event tokens and Devil in the Tile are one category** | Same counter pattern; build as one system. Design §7A, §21.4 |
| 2026-09-23 | Castle: two axes — random per-run **terrain** flavor + permanent meta **tier** (unlocks verbs like garrisoning) | Keeps run variety and long-term progression separate and both meaningful |
| 2026-09-23 | Units: **role slots** (heavy melee, ranged, gatherer...) filled by **tiered rank-up** lines (Knight → Paladin); no per-unit ability-list, no gacha/shard unlocks | Real strategic choice via alternative unit lines per slot, without exploding scope or predatory unlock gates |
| 2026-09-23 | Leaders: one per run, no swap. Kit capped at 1 passive + 1 active, meta-unlockable to 2 each (verb layer); abilities grow via a **rising cap during the run** (number layer, Hades-style) | Cleanly splits permanent progression (new verbs) from run progression (bigger numbers) |
| 2026-09-23 | Leader can be **summoned onto the battlefield** (cost + aura + real death penalty); is the **one exception to indirect control** (its abilities are player-targeted, units stay autonomous) | Adds tactical agency without reversing the indirect-control pillar or requiring a full command/selection system |
| 2026-09-23 | Themed worlds (ice/fire/lava/cloud) — parked, not v1 | Real scope risk; additive later since leaders can already override board layout |
| 2026-09-21 | Stay on **GDScript**, Godot **4.5** | ~9.4k lines already written in it; faster iteration; C# gives little for this game and hurts mobile export |
| 2026-09-21 | Roadmap lives in `ROADMAP.md`, mirrored as an artifact | One source of truth in the repo; artifact is the pretty view |
| 2026-09-21 | 10-second battle is a test value → make it a setting + debug skip | Keep fast testing without shipping a stub length |
| 2026-09-21 | Board becomes dynamic in **size only: always a solid square or rectangle, no holes**, via a `BoardLayout` object | `GRID_SIZE` is hard-coded in ~11 files. Holes hurt puzzle predictability and complicate battle pathing |
| 2026-09-21 | Biome roles, cost tiers, dust-only payment, blight bonus, random castle terrain, leader passive+active, capped carry-in/out | See `Assets/GameDesignDoc.md` §17–18 |

## Biome status (code vs. design)

| Feature | Code today |
|---|---|
| Match gives biome resource + 1 dust | ✅ |
| Mine on mountain deposit (tick yield, gem chance) | ✅ (only an iron deposit def; gem loot table is a stub) |
| Farmer gathers food, miner gathers stone | ✅ |
| Lumberjack unit | ⬜ (lumber mill def exists; its script is a copy of the mine with `id = &"mine"`) |
| Farm / crops on fields | ⬜ |
| Firefly grove → dust on forests | ⬜ |
| Water use (life-support cost), fishing, boats | ⬜ |
| Each biome is one Inspector card (resource, gem colour and picture, ground tile, walking speed, castle and merchant rules; `Core/TileEntities/Biomes/`) | ✅ (A6) |
| Terrain speed (forest .75, mountain .5, water blocked; on the biome cards) | ✅ |
| Blight bonus on matched tiles | ⬜ (blight currently doesn't affect rewards) |
| Castle terrain random + leader override | ⬜ |
| Unit costs: tiers; dust-only payment at markup | ⬜ (units now have resource costs + a dust cost added together) |
| Carry-in for all resources; capped carry-out (win vs loss) | ⬜ (dust carry-in only; `end_run` banks everything, uncapped) |
| Chest contents | ⬜ (stub: "nothing was inside") |
| Merchant shop UI | ✅ (was already built; blocked by an unrelated startup error, now fixed) |
| Meta upgrade tree (spend gems on unit upgrades) | ⬜ (folder empty) |

| 2026-09-23 | Moves: cardinal (1) + diagonal (2) baseline for everyone; special moves are "prepped spells" that consume a regular move rather than adding one | Keeps pacing/round-length stable regardless of how many special slots a leader has |
| 2026-09-23 | Special-move slots unlock **permanently** (verb layer); total moves-per-phase can **grow during a run**, capped (number layer) | Consistent with the leader kit-slot/cap-growth split in §19.4 |
| 2026-09-23 | Special moves come from a small shared pool (Drag, Teleport, Row/Column Clear, ...); "spell scrolls" from board events teach **one specific leader** a move it doesn't know innately | Small closed option set makes an ability-pool/loadout approach safe here, unlike the combat-ability case we deferred in §19.3 |
| 2026-09-23 | Enemy leaders are passive during matching — no active "turn" | Keeps the puzzle phase legible; avoids building/tuning enemy tile-swap AI |

| 2026-09-23 | Loot tables: tiered, with **shared** sub-tables across every source (mine/chest/farm) | One place to rebalance rarity instead of duplicating it per structure |
| 2026-09-23 | Named house pattern: **"Unlock, then Invest"** — a key item unlocks a node (verb), a secondary resource levels it (number). Applies to castle, leaders, special moves, and the meta upgrade tree | Same shape kept emerging independently; formalizing it as the default template for future progression systems |
| 2026-09-23 | Meta upgrade tree: one tiered key item per node (not stacked duplicates, not a one-time global key); lower tiers convert upward (10→1), unused ones convert to a fallback currency | Spreads rarity cost across many gates instead of concentrating it on one, avoiding the "20 shards" grind feeling |
| 2026-09-23 | Environmental formations (moat, wall) are a **small curated set with diegetic effects**, not a general shape-bonus system | Avoids P&D's memorization/wiki problem; keeps matching legible |
| 2026-09-23 | "Devil in the Tile" is a category (egg, altar, + backlog), all built on one shared modifier+counter architecture (reusing blight's pattern) | Cheap to extend once the first example exists |
| 2026-09-23 | The altar is a **leader-cast ability**, not a new rally-point/unit-command system; no general player-unit-targeting system will be built | Preserves the indirect-control pillar; leader stays the sole exception |

| 2026-09-23 | No automatic board reshuffle, ever — instead one opt-in player tool: always-available "end phase early" | Board state is deliberately built here (unlike normal match-3), so an automatic reshuffle would destroy real player work; an opt-in tool gives a safety valve without the surprise cost. (Originally paired with a "mulligan" full-regenerate tool too — see next entry for why that was cut.) |
| 2026-09-23 | Cut the "mulligan" (full board regenerate) from scope entirely, not just deferred deadlock-detection | It was specced to cover two cases — "I'm stuck" and "I dislike this board." The first case turned out not to exist (swaps never require a match here, so a true stuck state is impossible). That leaves only an unvalidated variance complaint, which is also in mild tension with the reasoning that rejected automatic reshuffle (a mid-round mulligan lets a player discard their own intentional work). Not building it speculatively — if real playtesting shows bad-opening-board variance is an actual recurring problem, it's a small add then, backed by an observed need instead of a leftover justification. |
| 2026-09-23 | Outposts: 1:1 below a blight threshold; adjacent tiles above it **always** merge (deterministic) into one outpost carrying the combined total | Matches everywhere else: matching-side rules must stay predictable, not probabilistic |
| 2026-09-23 | Castle death is permanent and ends the run immediately, no in-round recovery | Castle protection is the central stake of a round |
| 2026-09-23 | Full clears are rare/optional with a large reward, but reward size and rarity are tuned together, not fixed in the abstract | Prevents an easily-repeatable full clear from deflating the world pressure curve |

| 2026-09-23 | v1 combat roster: **Knight, Archer, Pikeman only** (full target is 6: + Cavalry, Mage, Flying) | Keeps first-build scope small; Flying needs unbuilt air/ground targeting anyway |
| 2026-09-23 | Units get **tier** (rank-up) + **ability-kit** (small slots, shared pool) as two separate axes, not one big per-unit skill tree | Reuses the leader kit model exactly — one system for the player to learn, cheaper to build |
| 2026-09-23 | Unit abilities ride the existing attack-cooldown system; no new per-unit stamina/resource | Avoids an unnecessary new subsystem |

| 2026-09-23 | Round/Run/Session treated as three separate, independently-tunable clocks; run length is emergent (round length × round count), not fixed directly | Resolves "don't want it too short" and "don't want a 5-hour run" as one problem, not two |
| 2026-09-23 | Save/load persistence elevated to a near-term priority, ahead of most new content | Directly required by the pacing model (resumable sessions); also means new systems (upgrade tree, key items, kit unlocks) can be built save-ready from day one instead of retrofitted |

| 2026-09-23 | Save persistence built as three pieces: meta stash (done), matching-phase resume (done), battle resume via **restart from checkpoint** rather than live mid-fight fidelity (done, deliberate scope limit) | Live battle-state serialization (unit positions, timers, live target references) is a much larger, riskier undertaking than its value justifies right now; restarting the battle costs almost nothing extra since it reuses the same board-state save |
| 2026-09-23 | Consolidated iron-deposit-def preloads into `ModifierRules.DEPOSIT_DEFS` | One source of truth, and needed by the new save/load factory anyway |
| 2026-09-23 | Dropped "no-valid-moves" deadlock detection entirely — not building it | Traced the swap code: every adjacent swap is already unconditionally legal here, matching or not (repositioning terrain/blight on purpose is valid play per §1). A "player is stuck, no legal move" state literally cannot occur, so there's nothing to detect. "End phase early" is reframed as a plain voluntary forfeit-remaining-moves action (happy with your board, or already have what you need), not a deadlock escape hatch. |

| 2026-09-24 | Battle pathing uses **grid A\*** (`BattlePathfinder`, `AStarGrid2D` over the tile grid, water = solid) rather than Godot's NavigationRegion/NavigationAgent | The world already is a tile grid, so A* is trivial, cheap, deterministic and testable headless, and needs no TileSet surgery. Units go straight when the way is clear, follow cached waypoints otherwise, re-plan on a timer (not per frame). Flying units (future) skip it. |
| 2026-09-24 | Retired `AttackSlotManager` ("nodes around buildings") | It was never wired up (nothing called `set_slot_manager`). With pathfinding + range-stop + soft separation, standard RTS practice needs no slots at this unit count. |
| 2026-09-24 | Units collide with terrain only, not each other; crowding handled by soft separation | Hard unit-vs-unit collision jams corridors; soft push (radius 20, neighbour list refreshed ~8×/sec) spaces them without that. |
| 2026-09-24 | One shared definition of "in reach" (`Unit.melee_reach / ranged_reach / approach_reach`) used by both movement and combat | They used to compute it separately and disagreed, parking units just outside their own attack range. |
| 2026-09-24 | **All unit/battle distance tunables are in tile pixels (192 = one tile); anything compared against `global_position` distances must multiply by `Unit.world_scale()`** | The world is scaled to fit the screen, so world-pixel and tile-pixel distances differ (~2× on a phone). Defaults were re-expressed to keep the gameplay feel that developer had already approved at the ~0.48 window scale: `aggro_radius` 220 → 450, `UnitDef.ranged_range` 220 → 450 (≈ 2.3 tiles). Speeds are still world px/s (unchanged feel). |
| 2026-09-25 | **Match payout = match power (3→1, 4→2, 5→3 items per group); dust stays 1 per destroyed tile** | Matches the reference game the developer replayed; small starting numbers make each extra tile matter more. Prices are set independently of income (from "purchases per round" targets). **Built 2026-09-25** (`MatchingSystem._compute_group_rewards`, tests in `MatchingRulesTest`). |
| 2026-09-26 | **Gatherer haul loop BUILT (plan 04 step 3)** | `GatherSpots` (4 spots/tile, dead holders count as free), `GatherBrain` state machine, `GatherComponent.collect/drop_off`, `UnitDef.gather_time` (3.0, was `gather_interval`) + `carry_capacity` (1). Killed while carrying loses the load. New `GatherLoopTest`; all 12 suites green. Re-measured: 1 Farmer ~6.3 items/battle (was 29.3), 4 Farmers ~23.4; with raiders 3.8 / 20.3. Prices not yet re-set (step 5). |
| 2026-09-25 | **Gatherer haul loop: walk to tile, ~3s gather, carry 1, return to castle, instant drop-off; ~4 gather spots per bare tile** | Replaces stand-and-collect. Makes tile-to-castle distance matter. Capacity/time are tunable; carry capacity is a future upgrade. Not built yet. |
| 2026-09-25 | **Raider targeting: walking rule (committed > nearest visible gatherer > castle) and swinging rule (in reach: gatherer > fighter > structure)** | Castle is the goal; gatherers distract; fighters are not aggro magnets; a raider hitting the castle stays committed. Built 2026-12-02. |
| 2026-09-25 | **Vision (not committed): Mine as passive special-resource producer (chance-based tick, non-persistent); castle Refinery (ore→bars, auto-advances to next owned ore); metal tiers; bars buy meta upgrades, never per-spawn costs; castle deposit-odds selector; castle auto-builder** | Full detail in design doc §11.3. Start iron-only; belongs with the meta tree. Story: good fairy-tale creatures vs blight-powered evil ones (§2). |
| 2026-09-25 | **The dev wiki is ONE public source of truth: a GitHub Pages site + plain-text mirror in the public repo `goblin-vs-unicorn-wiki`** (supersedes the Artifact copy) | `Docs/Wiki/`: hand-written rules pages + numbers exported from the game files, so it can't drift from the code. Pages: Home, Round flow, Matching (with a playable board), Terrain, Units & combat, Structures, Economy (Income/Costs/Payback/Growth curves), Ideas & open questions. The design doc remains the source of truth for *intent*; the wiki shows behavior *as built*. Also holds vision/plan/review docs so outside reviewers (Gemini) see where the project stands. Economy pages surfaced first findings (gatherers out-earn matching on paper; dust is the tight currency) — still assumptions until measured in play. |
| 2026-09-24 | **Foundation pass (keep & repair, not rewrite); world scaling replaced by Camera2D** | Plan: `Docs/Plans/03-foundation-pass.md` (Gemini-reviewed). `WorldRoot` stays scale 1; `WorldCamera` zooms to fit the board slot, so game distances no longer depend on screen size. Supersedes the `Unit.world_scale()` patch (removed). Unit `move_speed` and projectile speeds were multiplied ~2.07× (world px/s used to be screen px/s) to keep the felt speed. Step 2 done (battle layer typed; by-name lookups confined to `Battle/BattleTargets.gd`; count via `bash _Debug/duck_typing_count.sh`). Step 3 done (dead-code sweep; report in `Docs/Reviews/dead-code-report.md`). Step 5 done (matching/board review: keep; `Docs/Reviews/matching-board-review.md`; new `MatchingRulesTest`; fixed missing "Chain xN" popup). Steps still to do: opportunistic file splits, read-only matching/board review (incl. deterministic replay test). |
| 2026-09-24 | **Match groups are P&D-style; stub tiles don't join** | A tile counts only if it is in a straight line of 3+; touching counted tiles of one biome merge (shared, stacked or offset lines all merge); a lone tile touching a line but not in its own 3+ line does not join; no diagonals. Design doc §7.1 reworded to match the code (`MatchingRulesTest` pins it). |
| 2026-09-24 | **Terrain rules for ground units: Field ×1.0, Forest ×0.75, Mountain ×0.5, Water blocked; flyers ignore terrain. Decorations are cosmetic and battle-view only; gems keep a consistent base look** | Tile decides speed/blocking, never decorations. Mountain multiplier changed 0.55 → 0.5 to match. Ridge blocking is explore-later. See design doc §8.2–8.3. |
| 2026-09-24 | Brains are efficiency-minded: think ~2.5×/sec per unit, staggered, with commitment (design doc §10.5) | Developer requirement: don't re-scan the world 25+ times per second per unit. |

## Open questions / parking lot

- Which board sizes per world/leader (rectangles allowed; odd sizes; no holes). Blight and moves need rebalancing per size.
- Chest tile behaviour (matching + battle).
- Balance: Magic Dust flexibility vs resource specificity.
- Exact blight placement algorithm & bias controls.
- Castle-in-a-match buff (castle joins a group without being destroyed → next-battle-only buff scaled by group size) — design doc §9.4; the buff depends on the castle's biome (rock→defense, forest→damage, field→gather speed/TBD); the scaling curve is a playtest question.
- Terrain decorations & neighbor-aware tiles (visual polish, cosmetic only, battle view only) — see design doc §8.3. Separate **explore-later** idea: ridge blocking between adjacent mountains (gameplay change; needs edge-level pathfinding).
- Real game name / project rename.

## Change log

- 2026-09-21: Roadmap created from code audit + design docs.
- 2026-09-21: Git initialised; first cleanup pass (see Tech debt).
- 2026-10-06: Recorded the blight pool redesign, event tokens/boss, outpost spawning and tap-to-focus battle control (design doc §6.0, §6.6, §7A, §8.4; decisions log). No code yet.
- 2026-12-02: Build order and milestones moved to the work list (`Docs/Work/WORKLIST.md`).
- 2026-12-02: Raider targeting built (work item B1; design doc §10.6).
- 2026-12-02: Plan 05 (blight, levels, bosses, focus) written and approved; design doc §6.0, §6.6, §7A, §22.5, §22.7, §22.8 updated (work item C1). No code yet.
- 2026-12-02: Battle sandbox built (work item B4; debug tool in `_Debug/BattleSandbox/`). No game rules or numbers changed.
- 2027-01-01: Outposts by level (B7): tougher and picked more often by the shared spawn timer the higher their level; sandbox shows four outposts at levels 1, 2, 3, 5 with a Raiders on/off button.
- 2026-12-29: Blight made readable (A4): bar labelled "World Blight / In play", outposts show their level, round report lists blight destroyed in matching and battle, returned and pool left; leftover cell number removed.
- 2026-12-29: Level ramp and World Settings built (A2, plan 05 step 4): one Inspector card `Board/World1Settings.tres` holds moves, mine chance, the blight pool, share, kill rule, per-round level table (rounds 1,3,5,7,9,11+) and Dust (2 per blight tile, 1 per other). Blight levels now climb over the run. Match payout rule and biome odds stay where they were (biome odds are on biome cards, A6).
- 2026-12-29: Blight as the fifth colour and the World Blight pool built (A1, plan 05 steps 1–2); pressure, carryover and pending blight removed; run save version 3.
- 2026-12-03: Plan 06 (stats, bundles, abilities) written and approved; design doc §26 added, §25 updated (work item C6). No code yet.
- 2026-12-18: Bundles built (work item B12): run upgrades are bundles, Fast Gather fixed, decimal damage carries, saves keep picks. B13 (engagement and threat) added.
- 2026-12-28: Foundation check (work item C4; `Docs/Reviews/foundation-check.md`): tile recipes (A6) added before blight, housekeeping list grown, notes on the unit roster, leader kit and meta tree. No code changed.
- 2026-12-29: Tile recipes built (work item A6): four biome cards in `Core/TileEntities/Biomes/`, read by board, gems, battle ground, movement, pathfinder, gatherers, merchant, deposits and saves. Unused `TerrainTile` removed. Same game (seeded replay unchanged); new `BiomeCardTest`.
- 2026-12-28: Battle sandbox moved inside the game (work item B11): Sandbox button (dev builds), Restart and Back to game, saves switched off while it is open (`Core/SaveSwitch.gd`). `BattleSandboxTest` proves both saves stay untouched. No game rules or numbers changed.
- 2026-12-23: Castle health carries across rounds (work item B14; design §7A): one castle for the whole run, HP and bundles kept through rounds and saves. Runs are now much harder (20 HP per run, not per round); C5 tunes that. New `CastleCarryTest` suite.
- 2026-12-21: Buildings on recipes (work item B10; design §26): castle, outpost and archer numbers in the Inspector and live; buildings take damage through the shared components; no numbers changed. New `StructureTest` suite. Found the castle refilling every round (B14).
- 2026-12-20: Engagement and threat built (work item B13; design §10.6): units stand and fight, threat scoreboard, gatherers hit back. Re-measured on the same 5 boards: under raids income fell (1 Farmer 1.9 → 1.4 items, 4 Farmers 6.3 → 5.4) and the castle held more often (1 Farmer: 1 → 3 of 5 runs); small sample. New `ThreatTest` suite; `GatherLoopTest` now uses one fixed map (it failed on maps with no field nearby).
- 2026-12-17: Unit recipes and stat sheet built (work item B5); walk speeds cut to about an eighth (design §22.10). Raiders now use `RaiderDef.tres` (10 HP, 2 damage, as before).
- 2026-12-30: Bug fixed (found in C5 playtest): your own units hurt the castle. Every new unit started with the castle as its target, so a knight or archer swung at it in the moment before its brain chose an outpost (10 knights × 4 = the castle's 40 HP, a defeat; fewer buys showed up as "random" castle damage). Now only raiders start aimed at the castle, and no hit ever lands on its own side (`BattleTargets.are_allies`). Check added to `CastleCarryTest`.
- 2026-12-31: Surround built (work item B15; design doc §10.5): melee attackers ring their target instead of piling up.
