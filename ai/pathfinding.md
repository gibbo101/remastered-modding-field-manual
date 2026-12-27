---
title: Pathfinding
description: "Red Alert's stock pathfinder (EA's edge-following Find_Path, with no A*), movement zones and what they ignore, the move thresholds and the head-on rule that jams vehicle columns in one-cell gaps, group moves that send every unit to one cell, and the fixes Tiberian Factions ships: an A* search from CFE Patch Redux tried first, give-way and corridor claims at chokepoints, and a give-up rule that ends path-failure livelocks."
tags: [ai, pathfinding, a-star, movement, zones, dll]
holds_for: Steam build 21590013
status: verified
unproven: [a vehicle meeting another head-on in a one-cell gap with no free cell to back into, units with no ground route at all (a retry storm, not measured since ferrying shipped)]
---

> [!NOTE]
> EA has not endorsed and does not support this product.

# Pathfinding

**Holds for:** C&C Remastered Collection, Steam build 21590013. EA has stopped patching the game and archived the
source in January 2025, so this should hold.

## When you need this

When units in your mod take silly routes, jam in narrow gaps, or try the same failing route forever. Or when your
mod changes maps or movement enough that the stock pathfinder's limits show. A mod that leaves movement alone still
inherits every stock behaviour below.

## The stock pathfinder: edge following, no A*

Red Alert has **no A\*** search. EA's `FootClass::Find_Path` (`FINDPATH.CPP`) heads straight for the destination,
and when it hits something impassable it **follows the obstacle's edge**, clockwise and counter-clockwise, then keeps
the shorter of the two (`Follow_Edge`, `MAX_PATH_EDGE_FOLLOW` 400 steps). It then removes loops and shortens the
result (`Unravel_Loop`, `Optimize_Moves`), in a move list of at most `MAX_MLIST_SIZE` (300) steps. Modders often
call it "crash and turn".

It's cheap, and fine in open country. Its failures are the familiar ones:

- **Detours round the wrong side.** It doesn't search; it walks the edge it hit. A unit can wander the long way
  round a lake or a ridge.
- **It nearly always returns *some* path.** When there's no real route, the edge-follower still produces one that
  heads toward the wall. So code waiting for a "no path" result rarely sees one: the unit just never arrives.

## Movement zones, and what they ignore

Reachability checks use **zones**: a flood fill that numbers each connected region of the map, once per movement
type (`MZONE_NORMAL`, `MZONE_CRUSHER`, `MZONE_DESTROYER`, `MZONE_WATER`; `MapClass::Zone_Span`). Two cells in different
zones can't reach each other.

- **The fill misses one diagonal.** `Zone_Span` scans the rows above and below each span from `xbegin - 1` to `xend`,
  though its own comment says one cell wider on each end. A diagonal step to the right can therefore leave two
  connected areas in different zones, and units refuse to cross. TD's one-cell diagonal bridges show it. Loop to
  `xend + 1`.
- **Zones ignore buildings, by design.** The fill tests each cell with `Is_Clear_To_Move` with vehicles ignored, and
  that clears the occupancy bit for vehicles *and* buildings (`CELL.CPP`: "Drop the vehicle/building bit"): the mask
  is `composite &= 0x5F`, which drops the vehicle bit (`0x20`) and the building bit (`0x80`) together, and with
  infantry ignored too only the `Monolith` bit (`0x40`) is left. So a spot walled in by buildings still counts as
  reachable. Walls still divide zones: they're overlays, tested apart from the occupancy bits (`overlay->IsWall`),
  and block every zone but `MZONE_DESTROYER`, and `MZONE_CRUSHER` for a crushable wall.
- **Building placement never rebuilds zones.** `Zone_Reset` is called for walls being built or destroyed, bridges,
  terrain such as trees, and scenario load, but never for buildings.

That gap is behind several of the stuck-unit bugs on this page and on [Harvesters](harvesters.md).

## Vehicles jam head-on

Each cell a unit might enter is rated a `MoveType`, from easiest to hardest: `MOVE_OK`, `MOVE_CLOAK` (a cloaked
enemy), `MOVE_MOVING_BLOCK` (an ally that's moving), `MOVE_DESTROYABLE` (an enemy), `MOVE_TEMP` (an ally standing
still), `MOVE_NO` (impassable). `Basic_Path` (`FOOT.CPP`) searches at the strictest threshold first and raises it one
step at a time, up to `MOVE_TEMP`, until a path turns up. Allied buildings, and a standing ally in another zone,
rate `MOVE_NO`.

`UnitClass::Can_Enter_Cell` (`UNIT.CPP`) treats an allied vehicle facing exactly the opposite way, within about
1.25 cells (`0x1FF` leptons), as `MOVE_NO`: the one blocked state a unit never escalates past. So two columns of
vehicles meeting in a one-cell-wide gap jam nose to nose for good. Infantry have no such rule, and several share a
cell, so they slip past.

## Group moves aim every unit at one cell

When the player orders a group to move, `DisplayClass::Mouse_Left_Release` (`DISPLAY.CPP`) gives every selected unit
the clicked cell, unless it's a formation move (all in one control group with formation offsets set). The
edge-follower hides this: the first unit takes the cell and the rest settle beside it. A search that gives up on
an occupied destination close by can't: CFE's A\* returns no path when the destination is impassable within 3 cells,
so every unit behind the first re-paths each tick and the group jams round one cell.

## Units that never give up

When a unit's path fails, it retries. Infantry abort their destination only if it's in a **different zone**
(`INFANTRY.CPP`'s give-up branch: "Only perform the abort of the target is in a different zone"). A destination
walled in by buildings is in the same zone, and so is the unit's own cell, so the unit asks for the same failing
path forever. Stock vehicles don't: `DriveClass` counts down `TryTryAgain` from `PATH_RETRY` (10) and then drops the
destination, and a vehicle whose target is out of reach gets `IsScanLimited`, so its next target scan stays in
range (`DRIVE.CPP`, `FOOT.CPP`). A mod that resets that count while traffic blocks the way (waiting its turn at a
pinch) brings the endless loop back to vehicles in a busy base, unless it also gives up on no progress.

## What Tiberian Factions ships

Each of these is a DLL change, and each can be switched off for EA's stock behaviour (see
[A player settings page](../structuring/player-settings-page.md)).

### A* first, the edge-follower as fallback

`Find_Path` tries an **A\*** search first, and runs EA's edge-follower only when A\* finds no route. The A\* comes from
**cfehunter's CFE Patch**, as carried in CFE Patch Redux. It retries with weaker threat-avoidance in stages before it
gives up. As DontCryJustDie pointed out, that A\* wasn't written with performance in mind, and most mods that use it
take it as it is. CFE also uses the search to keep infantry out of Tiberium: see
[Porting CFE Patch Redux](../engine/cfe-patch-ports.md).

Take CFE 1.8's version or later. `Basic_Path` hands the search a 200-step buffer (`workpath1[200]`), and before 1.8
a path longer than that was trimmed to 200 steps with its end marker written one past the buffer, which crashed the
game on long routes.

Three changes made it affordable:

- **A budget.** A search stops after `ASTAR_MAX_EXPANSIONS` (4096) nodes. Without it, a search for an unreachable
  destination floods the whole connected area, up to about 16,000 cells, and a capped miss falls to the
  edge-follower. Raise the cap if you need to, but don't remove it.
- **A binary heap** for the open list. CFE's version inserts each node into a sorted vector (`std::lower_bound`),
  which costs more the longer the list grows.
- **A fixed per-cell table** for visited cells, marked per search. CFE's version builds a hash map
  (`std::unordered_map`) for every search.

On maps past 128 × 128, long orders need coarse routing over map sectors as well: see
[Bigger maps](../maps-and-lobby/bigger-maps.md).

### Give-way and corridor claims at chokepoints

Three layers stop vehicle columns jamming in one-cell gaps. All three are vehicles only. They need no care for
LAN games, since only the host simulates (see [LAN games](../engine/lan-games.md)):

- **Give way.** Before entering a narrow corridor on its *actual* path (not the straight line to its goal), a vehicle
  checks for an allied vehicle coming the other way. If one is already inside, it holds on open ground, or backs out
  to a free cell if it's caught inside. If both are still approaching, the lower object ID stands down. A distance
  tiebreak flapped every tick as the columns jostled.
- **Corridor claims.** The first column to commit, from 18 cells out, stamps the corridor's cells with its direction,
  and the opposing column reads the claim and holds. A claim expires 75 frames after its last stamp, and a unit
  re-stamps only when it enters a new cell, so a stalled unit's claim ages out. Re-stamping every tick kept one stuck
  unit's claim alive forever, and spread into gridlock across the map.
- **Deadlock breaker.** After 8 blocked cycles, a unit shoves an idle friendly infantryman out of its way, or
  scatters itself to a free neighbouring cell, and tries again. It counts only blocks by allied units, never bare
  terrain, or units would jiggle against cliffs.

When A\* fails and a fresh claim lies on the line to the destination, the search returns no path, so the unit waits
its turn instead of taking the edge-follower's long detour.

### Spreading group moves

When a group move isn't a formation move, give each unit its own free cell near the click, in the same zone as
the clicked cell, instead of the click itself. Do it where `Mouse_Left_Release` sets each unit's destination: that
destination travels in the unit's order event, so nothing in the simulation changes and LAN play needs no extra
care. In TF's play log, 252 of 325 A\* fallbacks in a match were units ordered onto the same cell; spreading
roughly halved the fallback rate.

### Giving up on a hopeless path

A unit that keeps failing to path **from the same cell** gives up: infantry after 8 seconds, vehicles after a minute.
Any movement or successful path starts the count again, so a queue that advances a cell at a time never trips it.

- **Key it on the source cell, not the destination.** A stuck AI unit's destination keeps changing as it re-picks
  among unreachable targets, so a count keyed on source *and* destination never builds up.
- **Abort from the caller, never from inside the pathfinder.** `Assign_Destination` is virtual (`FOOT.H`, `UNIT.H`,
  `DRIVE.H`), and the overrides run radio protocols and reassign missions. Called from inside `Basic_Path`, it can tear
  down a harvester's dock contact while the movement code is still running. In TF, that crashed the game
  on two machines within minutes.
- **Guard recursion in give-way.** `DriveClass::Assign_Destination` calls `Start_Of_Move` straight away when the unit
  isn't already driving (`DRIVE.CPP`), so a retreat decided inside `Start_Of_Move` starts a nested move, which can
  decide to retreat again. Unguarded, that recursed about 1,500 frames deep and overflowed the stack.

## How it was verified

- **The stock pathfinder:** EA's `FINDPATH.CPP` (`Find_Path`, `Follow_Edge`, `Unravel_Loop`, `Optimize_Moves`,
  `MAX_MLIST_SIZE`, `MAX_PATH_EDGE_FOLLOW`), with no A\* anywhere in EA's source (searched with `grep -a`).
- **Zones:** EA's `MZoneType` (`DEFINES.H`), `Zone_Span` (`MAP.CPP`, calling `Is_Clear_To_Move` with infantry and
  vehicles ignored), `Is_Clear_To_Move` (`CELL.CPP`: the `0xE0` and `0x5F` masks and the `IsWall` test), the
  occupancy bits in `CELL.H`, and every `Zone_Reset` caller; Vanilla Conquer's `cell.cpp` and Tiberian Factions' fork
  have the same mask, and TF's harvester notes trace its dead route to it.
- **The head-on rule and the give-up gate:** EA's `UNIT.CPP` (`face == techface && Distance <= 0x1FF`, `MOVE_NO`)
  and `INFANTRY.CPP` (the zone-mismatch abort). No such rule in `INFANTRY.CPP`'s own `Can_Enter_Cell`.
- **Vehicles give up:** EA's `DRIVE.CPP` (`TryTryAgain--`, then `Assign_Destination(TARGET_NONE)`; `IsScanLimited`),
  `PATH_RETRY=10` in `FOOT.H` and the limited scan in `FOOT.CPP`'s `Greatest_Threat`. The loop came back in TF,
  whose traffic wait reset the count; neither EA's source nor Vanilla Conquer's has that reset.
- **Move thresholds:** EA's `MoveType` (`DEFINES.H`), the ally ratings in `UnitClass::Can_Enter_Cell` and the
  escalation loop in `Basic_Path` (`FOOT.CPP`). TF's diagnostic log recorded thousands of head-on
  `MOVE_NO` ratings at the jammed pinch.
- **Group moves:** EA's `Mouse_Left_Release` (`DISPLAY.CPP`: `newmove = cell` unless `FormMove`); CFE's A\*
  (`impassableCloseEnough = 3`, return 0); TF's play log of its A\* fallbacks before and after spreading,
  and its spread code at the same hook.
- **The 200-step buffer:** EA's `workpath1[200]` in `Basic_Path`, CFE's 1.8 changelog ("a crash bug with A-Star
  pathfinding when the shortest path was more than 200 cells long") and its fix commit, which stops the trim one
  step short to leave room for the end marker.
- **The recursion:** EA's `DriveClass::Assign_Destination` (`if (!IsDriving ...) Start_Of_Move()`), TF's
  crash dump of the overflow, and its guard.
- **The fixes:** TF's design notes and code (`Find_Path_AStar` marked as a CFE Patch Redux port, the
  budget, `Give_Way_Decision`, the corridor claims, `Try_Deadlock_Scatter`, the no-progress detector), each checked
  in play: a 1-wide pinch on a snow map for the claims, and a live match for the livelock. None of them exists in
  EA's source.
- **The A\* source:** CFE Patch Redux's README lists A\* pathing among its features, and credits the original CFE
  Patch to cfehunter. Its source shows the sorted-vector open list and the per-search hash map.

**Credit:** the A\* search is cfehunter's, from the CFE Patch, carried in CFE Patch Redux (ChthonVII and others).
DontCryJustDie pointed out its cost.

> [!TIP]
> **In Tiberian Factions**
>
> TF runs A\*, give-way and its harvester changes as three switches on its settings page, all on by default. Turned
> off, units path with EA's stock edge-follower exactly. The chokepoint layers came from two columns of tanks jamming
> for good in a one-cell gap on a snow map.
>
> ![TF's pathfinding switches](img/settings-units.jpg)
>
> TF's UNITS switches: A* pathfinding, give-way and the harvester fixes, each with an off state that is stock Red Alert's. This shot has A* and give-way switched off.
