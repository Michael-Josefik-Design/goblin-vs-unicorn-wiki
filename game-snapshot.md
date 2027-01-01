# Goblin vs Unicorn — game snapshot

_Generated from the game files on **2027-01-01** (game repo revision `c190aed`). Numbers are exported straight from the game; rules text is hand-maintained. For design *intent* see `GameDesignDoc.md`; for status/plan see `ROADMAP.md`._

Status tags used below: **built** (in the game and tested), **planned**, **idea** (not committed to), **cut**.

## The story (developer's narrative)
A Shrek-style mash-up fairy-tale world where every story creature lives together, good and evil. **Good side:** Santa, leprechauns, the Tooth Fairy… **Evil side:** witches, mummies, Dracula… The **Blight is pure evil**: it powers the evil creatures and is trying to take over the good side's world. The player leads one of the good side's champions (the leaders) and defends a magical castle. Upgrading the castle can change the world around it (e.g. which ores appear). Real name and full plot are not written yet.

## What the game is
A round-based strategy game. A **Matching phase** (Puzzle & Dragons-style tile matching) earns resources and destroys *blight*; a 30-second **Battle phase** turns the same board into a battlefield where leftover blight becomes enemy outposts that spawn raiders and the player's units act autonomously (indirect control, no click-to-move); then a **Resolution** screen. Runs are several rounds; a Magic Dust stash persists between runs. Godot 4.5, GDScript, portrait mobile.

## Round flow (built)
1. **Matching:** 3 moves. Swap two adjacent tiles; every swap is legal whether or not it matches. Ends when moves run out or the player ends it early (confirm dialog).
2. **Battle:** 30 seconds. Board becomes terrain; blight left over becomes outposts; units fight and gather on their own.
3. **Resolution:** report + pick one run upgrade; next round has more blight.

Board 7x7, 192px tiles, castle in the center. About 20% of new tiles are blight (the fifth colour), each taking its level (round-1 weights 75/22/3/0/0%) from a World Blight pool of 100; only blight matches kill blight (1 + 1 per tile beyond 3), the rest returns to the pool; outposts carry their tile's level, survivors return their points. The top bar reads 'World Blight N, In play N', outposts show their level, and the round report lists blight destroyed (matching, battle), returned and left in the pool. Temporary win until the final boss: survive the battle of the round the pool ran dry.

## Matching rules (built, pinned by MatchingRulesTest)
- A tile counts only if it is in a straight horizontal or vertical line of **3 or more** of one biome. There is **no upper cap** on line length.
- Counted tiles of the same biome that touch **orthogonally** (up/down/left/right) merge into **one group**: plus, L, T, stacked and offset-by-one lines all merge.
- A lone tile touching a line but not in its own line of 3+ does **not** join.
- **No diagonal** adjacency, ever. Lines touching only at a corner stay separate groups (both still clear).
- The castle never matches; it breaks any line it sits in.
- **Match power** = 1 + (tiles beyond 3). It is a budget that permanently kills blight (1 per point) on tiles in the group. Blight left on destroyed tiles goes to a pending pool and reappears on new tiles that round.
- **Payout (built 2026-09-25):** each group pays its **match power** in items of its biome's resource (Field=food, Forest=wood, Mountain=stone, Water=water): 3 tiles -> 1 item, 4 -> 2, 5 -> 3, 6 -> 4. Each *destroyed* tile also pays 1 Magic Dust (a kept 4/5-match tile is not destroyed, so a 4-match pays 3 dust, a 5-match 4). Modifiers may add bonus yield. Before this change the game paid 1 item per tile.
- **Kept tiles:** the longest straight run in a group decides. A run of 4+ keeps one tile (may receive a modifier); a run of 5+ keeps a chest. The kept tile is `run[len/2]`, so in even-length runs it is the tile just past center (right/bottom). _Open design question: whether the kept tile should instead be the one the player moved._ Longer runs (6, 7) give no bigger reward than 5.
- **Cascades:** after clearing, tiles fall and refill; new matches resolve as another wave, repeating until stable. Each wave shows "Chain xN". Chain count gives **no** reward multiplier yet (planned).

## Terrain (built; speeds from code)
| Terrain | Resource | Ground speed | Ground units |
|---|---|---|---|
| Field | food | x1.0 | full speed |
| Forest | wood | x0.75 | slowed |
| Mountain | stone | x0.5 | slowed |
| Water | water | — | blocked (solid wall; units path around) |

The tile decides speed/blocking, never decorations. Flying units (planned) ignore terrain speed and water/mountain blocking. Movement uses A* on the tile grid with water as solid cells.

**One square, two looks.** A board square is one object (`TileEntity`) for the whole round: biome, blight, building, deposit. Matching shows it as a gem, battle as ground (built). What a biome means lives on one Inspector card per biome that every part reads (built, A6, 2026-12-29): resource paid, gem colour and picture, battle ground tile, walking speed (0 = can't be walked on), whether the castle may sit on it, whether the merchant trades its resource. Blight becomes a fifth card (A1). How often each appears: every card equally (1 in 4) until World Settings (A2). Which unit gathers it stays on the unit recipe; where a deposit grows is on the deposit card (iron: Mountain).

## Units (built; numbers from the unit definition files)
| Unit | HP | Damage | DPS | Speed (tiles/s) | Range | Cost |
|---|---|---|---|---|---|---|
| Archer | 20 | 4 | 3.3 | 0.31 | 2.34 tiles | 1 food, 1 stone, 1 wood, 4 dust |
| Farmer | 10 | 1 | 0.6 | 0.26 | melee | 1 food, 1 water, 2 dust |
| Knight | 20 | 4 | 3.3 | 0.31 | melee | 1 food, 1 water, 1 wood, 4 dust |
| Miner | 10 | 1 | 0.6 | 0.26 | melee | 1 food, 1 water, 2 dust |
| Raider | 10 | 2 | 1.7 | 0.36 | melee | enemy unit |

Attack cooldown 0.6s unless a recipe says otherwise. Aggro radius 450px (2.34 tiles). **Reach** (one shared rule for movement and combat) = attack range + own radius + target radius, centre to centre. Combat numbers are **placeholder** and unbalanced.

**Surround** (built 2026-12-31): melee attackers book a spot on a ring around their target (unit, outpost, castle), just inside melee reach, and walk there instead of at its middle; the spots move with a walking target. Ring full: wait on a second ring just behind, step in when a spot frees, or take another foe in sight with a free spot. Both sides; archers need no spot. A Knight-sized ring holds 6 around a Raider, 8 around an outpost, 7 around the castle. Before: 3-4 of 6 Knights could swing at one Raider; now 6. Knobs per recipe: surround_gap, surround_inset, surround_wait_gap.

**Brains** (re-think ~2.5x/second and commit to a choice):
- Who fights whom (both sides, built 2026-12-20): 1) engaged: the enemy I'm fighting, above all one beside me; 2) retaliation: whoever hit me, any distance; 3) vision: the nearest enemy unit I can see, fighter or gatherer; 4) objective: raiders march on the castle, player fighters go to the next outpost, else hold. Next outpost (built 2027-01-01): lowest walk from the castle + 0.5 x the fighter's own walk, both around water; fighters round a fallen outpost measure from its spot so they stay together. Units that meet stand and fight.
- Threat scoreboard: each hit adds damage (before armor) x the attacker's threat multiplier (a recipe stat, 1 for everyone today). A rival beside me must beat my current target by 10%; one farther away by 30%, plus 20 points while I'm in a melee. If my target isn't beside me, an enemy who steps in and hits me takes over, starting level. A fight ends when the target dies or passes 1.5x vision (unless it hit me in the last 3s). A raider already hitting the castle ignores units it only sees; a hit turns it around.
- Gatherers: find the nearest tile of their terrain (Farmer: Field, Miner: Mountain), claim one of 4 spots on it, gather 3s, carry the load home, drop it at the castle, repeat (haul loop, built 2026-09-26). Hit from afar they keep hauling; with the attacker in reach they stop and swing back weakly (1 damage every 1.8s). A lone gatherer loses to a raider.

## Structures
- **Castle** (built): 40 HP; losing it loses the run; never matches. Blight on the castle tile causes battle penalties (rules TBD). Its HP is your health for the whole run: it can be healed, buffed and repaired in battle, never refills between rounds on its own (built 2026-12-23: health and lasting buffs carry through rounds and saves; a new run brings a fresh castle; no free repair between rounds for now). Numbers in an Inspector recipe; same health/armor parts as units. Idea: castle upgrades to buy (archers first to playtest; drawbridge, moat, trebuchets floated, none decided).
- **Enemy outposts** (built): made from leftover blight, one per tile at its level; 20 HP at level 1 × (1 + 0.5 × (level − 1)), so 60 HP at level 5, no top level. One shared timer: every 8.0s it picks one outpost, weighted 1 + 1.0 × (level − 1) (its level), which sends 1 raider.
- **Lumber Mill** (built): base cost 5 stone, 5 wood; +1 stone, 1 wood per extra level (assumed linear).
- **Mine** (built): base cost 5 stone, 5 wood; +1 stone, 1 wood per extra level (assumed linear).
- **Iron deposit / mine yield:** 2 iron ore + 1 stone every 1.5s once a mine is running; gather chance 50% (+1%/level).
- **Chest** (partly built): a straight 5+ match leaves one; can't be matched; battle behavior/loot unsettled.

## Economy (numbers from code; income figures are on-paper, not measured in play)
Costs:

| Item | Cost |
|---|---|
| Farmer | 1 food, 1 water, 2 dust |
| Miner | 1 food, 1 water, 2 dust |
| Knight | 1 food, 1 water, 1 wood, 4 dust |
| Archer | 1 food, 1 stone, 1 wood, 4 dust |

Income facts: 3 moves/round; matching pays 1 dust per destroyed tile and each group pays its match power in items; a gatherer hauls 1 load per 3s of gathering plus the walk to the castle and back during a 30s battle. Dust has **no battle income in code** (design doc says gathering should give some).
A Farmer (2 items + 2 dust) now earns ~2 items per battle (measured, see below; ~6 before walking was slowed); a Mine (10 items) yields ~2 items/s once running. Prices have not been re-set yet (plan step 5).

**Measured 2026-09-25 (headless simulation of the real rules, `_Debug/EconomySim.gd`):**
- Matching, per round of 3 moves on a freshly built board (the game rebuilds the board every round): a random player makes a match on 20.7% of moves and earns ~4.8 items + ~4.8 dust per round today; a skilled bot (best swap every move) earns ~31.59 items + ~31.59 dust. Under the decided match-power rule items drop to ~1.91 (random) / ~13.55 (skilled). About half of all groups come from cascades (only 4 tile types).
- Gatherers (re-measured 2026-12-20): 1 Farmer collects ~2.0 items per 30s battle (nearest field tile averages 2.78 tiles from the castle); 4 Farmers ~5.9 total. With raiders and 2 Knights defending: 1 Farmer ~1.4, 4 Farmers ~5.4; the castle held in 3 and 4 of 5 runs.
- Mine: builds in 1.98s, then ~1.2 iron ore/s + 0.6 stone/s. It does NOT persist: the board is rebuilt every round.

Run upgrades that exist: Sharpen Arrows (+1 damage for archers); Fast Gather (Gatherers are 10% faster); Sharpen Swords (+1 damage for knights); Terraformer (More moves when matching). None have a cost yet.

## Blight, pool & bosses (decided 2026-10-06, settled 2026-12-02, NOT built yet; build plan: plans/05-blight-and-bosses.md)
- **Board:** each new tile is blight about 1 time in 5, otherwise one of the four biomes. Blight matches blight regardless of biome; matched tiles are removed like any match. The hidden biome (never Water) only gives the tile ground in battle. Why a fifth color: with four, cascades were too frequent to plan around. The board starts fresh each round.
- **World Blight pool:** one shared run counter. Each blight tile pulls its level from it; World 1 starts at 100; harder worlds have bigger pools. Only blight matches kill blight (1 point, +1 per tile beyond 3; the rest returns). Surviving outposts return their points. Emptying the pool summons the final boss (points still on the board do not delay it); it does not win the run.
- **Levels:** each blight tile rolls level 1-5 (World 1's range, not a ceiling; outpost strength is a formula of level); early on level 1 is most common, and the weights shift up each round. Starting weights are in plan 05.
- **Outposts:** blight in battle. Spawns come from a shared timer, weighted by outpost level. One blight tile is one outpost (merging dropped for World 1). A full clear of 5+ outposts pays a second upgrade pick.
- **Event tokens:** special tokens at set points in the pool. Sub-boss (World 1: one, at 75 points left): a powerful outpost that must die in its battle or the run ends. Final boss: the same round the pool runs dry, even mid-matching, it spawns the enemy castle and a boss unit. Win = enemy castle dies. Lose = your castle dies, or the timer ends with the enemy castle alive. Bonus if the boss unit is dead when the castle falls.
- **Battle control:** tapping a battle tile pauses the timer and opens a menu. A focus order applies to all combat units; units still fight back when attacked; focus tracks moving targets until the target dies or is unfocused.

## Decided but NOT built yet (economy core; steps 1-4 done: measuring, match payout, haul loop, raider targeting)
Everything above describes TODAY's behavior. These changes are decided and planned (`plans/04-economy-core.md`); the economy numbers above will change when they land.
1. ~~Match payout = match power~~ — **built 2026-09-25** (see Matching rules above).
2. ~~Gatherer haul loop~~ — **built 2026-09-26**: walk to a tile, claim 1 of 4 spots, gather 3s, carry 1 load, return to the castle, instant drop-off. A Farmer's take fell from ~29 to ~6 items per battle.
3. ~~Raider targeting~~ — **built 2026-12-02, replaced 2026-12-20** by the threat scoreboard (see Brains above).
Prices will be set from targets like "purchases per round", using measured income, not from today's guesses.

## Vision, not committed (see GameDesignDoc.md §11.3)
- **Mine redesign:** passive producer of only its deposit's special resource (iron ore, later gems); chance-based tick with upgradable chance and amount; does not persist between rounds; ore banks into the meta stash.
- **Castle Refinery:** a castle upgrade (no build cost) that refines stockpiled ore into bars during every battle (e.g. 2 ore -> 1 bar per 5s); one recipe at a time, **auto-advancing to the next owned ore type (iron -> silver -> gold) when one runs out, stopping if none remain**; throughput-limited (~6 bars per battle at base). Bars buy permanent meta upgrades and unlocks, never per-spawn costs.
- **Metal tiers:** iron (T1), silver (T2), gold (T3), then fantasy metals; start iron-only.
- **Castle deposit-odds selector** and a very costly **castle auto-builder** for Mines.
- **UI rule:** ore and bars never appear on the battle HUD; they live in a castle panel (tap the castle; it pauses the battle).

## Ideas and open questions (not built)
- **Castle in a match -> next-battle buff (idea):** castle joins a group without being destroyed; buff scales steeper-than-linear with group size, capped; buff type by castle biome (rock=defense/HP, forest=damage, field=gather speed/TBD).
- **Battle pace:** Built 2026-12-17: walking cut to about an eighth (Knight and Archer 60, Farmer and Miner 50, Raider 70 px/s). Slow on both sides, outlast more than conquer: early rounds see one or two raiders reach the castle; get gatherers home, keep the castle safe; clearing outposts is a bonus (design §22.10). Raiders are a little faster than anything the player has early, something to build toward. Every unit number lives in its recipe (`Unit Defs/*.tres`), read through a stat sheet; saving a recipe while the game runs updates units on the field.
- **Stats and bundles (decided 2026-12-03; built for units 2026-12-18 and buildings 2026-12-21; plans/06-building-blocks.md):** every stat on units, buildings and enemies can be changed; a buff, upgrade or aura is a named bundle of changes with a lifetime; base is never overwritten; (base + flat) x (1 + sum of percents); same bundle refreshes, different ones stack, repeated upgrade picks count; decimals inside (a hit is whole, the fraction carries to the next hit). Each run upgrade holds a bundle; caps: speed at least 20% of base, block at most 80%.
- **Tank and taunt (later):** the threat scoreboard (built 2026-12-20) has the hook: threat multiplier is a stat, so a recipe or a timed bundle can make a unit pull enemies off its friends.
- **Battle sandbox (developer tool, built 2026-12-02):** place units, pause, slow time, see vision/reach/targets. Since 2026-12-28 a mode inside the game (Sandbox button, dev builds) with Inspector tuning on live units, Restart, and saves switched off. Planned: board builder, saved setups.
- **Terrain decorations (planned):** cosmetic, seeded per tile, battle view only, neighbor-aware edges; gems keep a consistent look, may gain state overlays (blight veins).
- **Ridges between adjacent mountains (explore later):** visual ridge; possible passage-blocking is a gameplay change needing edge-level pathfinding.
- **Flying units, merchant Trade/Shop, meta upgrade tree, chain-count rewards (planned).**
- **Cut:** mulligan; deadlock detection (every adjacent swap is legal, so no stuck state exists).
- **Open:** kept-tile choice in even-length runs; what limits gatherers; combat model (how much armor, damage types); castle-tile blight penalty.
