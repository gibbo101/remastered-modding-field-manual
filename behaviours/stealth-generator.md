---
title: A stealth generator
description: A building that cloaks friendly buildings and units around it, driven through Red Alert's existing cloak system; the one missing line that lets buildings cloak, which types detect (Sensors=, all infantry and ships), the re-cloak delay hiding under SubmergeDelay, the reveals already built in, detectors that reveal stationary objects, armed buildings that uncloak to fire, bibs, drawing cloaked art see-through for its owner, and the traps that left a base cloaked forever. Cloaking a factory cancels its build unless the building takes only the base detach.
tags: [behaviours, stealth, cloak, buildings, tiberian-sun, dll]
holds_for: Steam build 21590013
status: verified
unproven: [whether a cloaked factory can start a new build, why a cloaked armed building failed to fire in play although EA's BuildingClass::Mission_Attack handles FIRE_CLOAKED]
---

> [!NOTE]
> EA has not endorsed and does not support this product.

# A stealth generator

**Holds for:** C&C Remastered Collection, Steam build 21590013. EA has stopped patching the game and archived the
source in January 2025, so this should hold.

## When you need this

When your mod wants a building that hides its side's base, like Tiberian Sun's Nod Stealth Generator. Red Alert
cloaks only units of a cloaking type (the submarine, and units given `Cloakable=yes`). Its gap generator shrouds
the map, but nothing cloaks buildings. A mod without area cloaking doesn't need this page.

## The method: drive the cloak system you already have

Red Alert's `TechnoClass` has a full cloak machine: `Cloak` runs through uncloaked, cloaking, cloaked and uncloaking,
`Do_Cloak`, `Do_Uncloak` and `Do_Shimmer` move it, and `Cloaking_AI` re-cloaks an object a while after it's ready.
A generator only has to decide **who may cloak**. The machine does the rest.

1. **Each frame,** gather the house's powered, active generators.
2. **Cover:** for each friendly building, unit, infantryman and aircraft within range, set its `IsCloakable` true.
   Skip the generator itself (it stays visible), and units that cloak natively.
3. **Don't force the cloak.** Let `Cloaking_AI` cloak each object when it's ready. Calling `Do_Cloak` every frame
   fights the machine (see Traps).
4. **Restore:** an object that has left coverage, or whose generators are gone, gets `IsCloakable` false and is
   uncloaked.
5. **Detectors:** for each object you cloaked, if an enemy detector (`IsScanner`) is within reveal range, shimmer it
   (`Do_Shimmer`). It re-cloaks by itself when the detector leaves.
6. **Armed buildings ambush:** when a cloaked armed building has a legal target in range, uncloak it so it can fire.
   It re-cloaks after the threat has gone.

Hidden objects stay hidden from the AI too, since `Is_Cloaked` hides them from every non-ally, players and AI alike.
And when an object starts to cloak, `Do_Cloak` calls `Detach_All(false)`, so everything already targeting it loses
it. `Cloaking_AI` makes the same call again once the object is fully hidden. That reaches friends too: `FootClass::Detach` also clears any unit's destination (`NavCom`) on the object.
Radio contact survives, since only `Detach_All(true)` breaks it.

## What the engine gives you

- **The detector flag is `IsScanner`,** set by `Sensors=` in a type's `rules.ini` section. Every infantry type
  and every vessel type has it on from its constructor, so infantry and ships detect with no work. A vehicle
  detector needs `Sensors=yes`.
- **The re-cloak delay is read from `SubmergeDelay`.** `Rule.CloakDelay` comes from `[General]` `SubmergeDelay`
  (in minutes; the stock `rules.ini` says .02, and calls it the submarine's surface time), and it applies to every
  cloaker: after uncloaking, `Cloaking_AI` won't cloak an object again until it runs out. Tune that key to change
  how long revealed buildings stay visible.
- **Some reveals are built in.** A cloaked object shimmers when it takes damage (`TechnoClass::Take_Damage`), when
  a vehicle's move is blocked by it (`MOVE_CLOAK` in `DRIVE.CPP` shimmers the cell, so units walking into a hidden
  base seem to detect it), and while it carries a captured flag.
- **`Visual_Character` tells the viewers apart.** For a settled cloak, `TechnoClass::Visual_Character` returns
  `VISUAL_SHADOWY` when the player being drawn for owns the object, and `VISUAL_HIDDEN` for everyone else. It picks
  how `Techno_Draw_Object` draws each shape, so it's the test to use for anything tied to a cloaked object that
  only some players should see, such as its bib. The object export also carries the raw `Cloak` state.
- **Both transitions need the flag.** `Do_Cloak` acts only on an object that's `IsCloakable` and uncloaked or
  uncloaking; `Do_Uncloak` only on one that's `IsCloakable` and cloaked or cloaking. Clear `IsCloakable` before the
  uncloak has finished and the object stays as it is.

## Drawing cloaked art see-through

The launcher draws a cloaked object two ways only: RA's shimmer, or not at all. It has no half-alpha mode for
object art. To draw it see-through as Tiberian Sun does, export each cloaked entry uncloaked with
`SHAPE_FADING | SHAPE_GHOST`, visible only to houses allied both ways with its owner, under its asset name with a
marker in front. In ClientG, redirect the tile lookup ([Drawing units live from 3D models](../clientg-ram/drawing-units-live-from-models.md))
so the marked name resolves to a copy of the real tile, whose texture is the original drawn once at alpha 136/255,
just above the launcher's alpha cutoff. No art ships, and every faction's sprites work. This is a ClientG RAM patch,
so it holds for the one client build that page names.

## The engine gaps you have to fill

- **Buildings never copy `IsCloakable`.** EA's unit, infantry and vessel constructors copy their type's cloak flag
  (`IsCloakable = Class->IsCloakable;`), but the building constructor doesn't. Add that line, or no building can
  enter the cloak machine.
- **Detection only runs one way.** EA's `FootClass::Per_Cell_Process` shimmers a cloaked object when *it* moves next
  to an enemy scanner. Nothing reveals a stationary cloaked building, or an idle unit a scanner walks up to. So the
  generator needs the reverse scan (step 5).
- **Bibs are stamped into cells,** not drawn with the building, so cloaking a building leaves its bib showing.
  Hide the bib at draw time while its building is hidden. Don't remove the bib smudge: it also blocks building
  placement, so removing it would let an enemy build into the cloaked base.

## Traps

- **Forcing `Do_Cloak` every frame** fought `Cloaking_AI` and the uncloak-to-fire sequence. Units flickered, fired
  without doing damage, and the cloak state went inconsistent, so reveal and restore stopped working. Only set
  `IsCloakable`, and let the machine cloak.
- **A whole base stayed cloaked after the generator died.** The restore pass ran for one frame, but `Do_Uncloak` only
  *starts* a transition over several frames. The objects never reached "uncloaked", their flag was never reset, and
  `Cloaking_AI` cloaked them again. Keep restoring until a full pass finds nothing left, and clear `IsCloakable` only
  once an object is uncloaked, since `Do_Uncloak` does nothing without it.
- **A helipad never cloaked.** It's always in radio contact with its parked helicopter, and a "don't cloak while in
  radio contact" rule held it visible. Block cloaking only while the partner is actually moving. Aircraft need their
  own cover pass too. The rule is still needed for a partner on its way in: a building that starts to cloak clears
  the destination of a harvester or aircraft heading to it (above), stranding it.
- **Cloaking a factory cancels what it's building.** `Do_Cloak` calls the virtual `Detach_All` when a building starts
  to cloak, and `Cloaking_AI` calls it again when the cloak completes. For a building, that reaches
  `BuildingClass::Detach_All`, which is written for capture and death. It abandons the building's own `Factory`,
  which is where an AI factory's build lives. If no other building can make the house's item in progress, it abandons
  that too and refunds what was spent. Seen in play: a Medium Tank 14% built was abandoned within a frame of its only
  war factory starting to cloak. Fix: at both call sites, run `TechnoClass::Detach_All(false)` for a building, so
  anything targeting it still loses it and its production carries on. Whether a cloaked factory can start a new
  build is untested.
- **Copy a launcher block at its full size.** ClientG's allocator keeps a magic word and the block size just before
  each block. A shorter copy lets the launcher write past it into the next block's header, which crashes the next
  free.
- **Freed addresses come back as different art.** A tile or texture freed at a match's end can return at the same
  address holding other art. Refresh a tile copy's art fields on every lookup, and rebuild a texture copy when its
  source view changes.
- **Footprints with holes.** Finding which building owns a bib has to walk the building's real footprint, holes and
  all, or some bibs float uncovered.

## How it was verified

- **The cloak machine and its gaps:** EA's `TECHNO.CPP` (the cloak states, `Do_Cloak` and `Do_Uncloak` with their
  guards and `Detach_All`, `Cloaking_AI`, the `CloakDelay` wait, the shimmer in `Take_Damage`), the `IsCloakable`
  copy in `UNIT.CPP`, `INFANTRY.CPP` and `VESSEL.CPP` but not `BUILDING.CPP`, and the one-way scanner shimmer in
  `FOOT.CPP`; Vanilla Conquer's copies match.
- **Viewers and destinations:** EA's `TECHNO.CPP` (`Visual_Character`'s `CLOAKED` branch on `Is_Owned_By_Player`,
  and `Techno_Draw_Object` switching on it; `Do_Cloak` calling `Detach_All(false)`; `TechnoClass::Detach` sending
  `RADIO_OVER_OUT` only when `all` is set), `FOOT.CPP` (`FootClass::Detach` clearing a matching `NavCom`),
  `TRACKER.CPP` (`Detach_This_From_All` walking every house's objects) and `DLLInterface.cpp` (the export copying
  `Cloak`); the same in Vanilla Conquer; and Tiberian Factions, which hides a cloaked building's bib when
  `Visual_Character` is `VISUAL_HIDDEN`, and holds a building's cloak while its radio partner has a `NavCom`.
- **Detectors and the delay:** EA's `TECHNO.CPP` (`Sensors=` read into `IsScanner`), `IDATA.CPP` and `VDATA.CPP`
  (`IsScanner = true` for every infantry and vessel type), `RULES.CPP` (`CloakDelay` read from `SubmergeDelay`) and
  `DRIVE.CPP` (`MOVE_CLOAK` shimmering the cell); the stock `rules.ini`'s `SubmergeDelay=.02`. TF gives
  its Radar Jammer `Sensors=yes`, and saw units walking into a hidden base shimmer it.
- **The cancelled build:** EA's `BUILDING.CPP` (`BuildingClass::Detach_All` abandoning its own `Factory`, then
  the house's `Abandon_Production` when `Who_Can_Build_Me` finds no other builder) and the same code in Vanilla
  Conquer; a skirmish in TF placing a generator beside its only war factory mid-build, its log showing
  the Medium Tank abandoned and its cost refunded; and a build in TF calling the base detach for buildings at both
  sites, where a tank under construction finished and rolled out as its factory cloaked.
- **TF:** the generator in its release, played under Proton on Linux and on the Steam Deck. The traps
  above were each hit there, and all but the cancelled build fixed.
- **See-through drawing:** TF's release, where every faction's cloaked buildings, vehicles, infantry and aircraft
  draw see-through for their owner and hidden for everyone else. Both traps above crashed or drew the wrong art in
  play before they were fixed.
- **Unproven:** in play, a cloaked armed building (an Obelisk) charged and failed to fire, which is why the ambush
  step exists. But EA's `BuildingClass::Mission_Attack` does handle the "cloaked" fire result by uncloaking, so the
  reason it didn't fire wasn't traced.

> [!TIP]
> **In Tiberian Factions**
>
> Nod's Stealth Generator, behind the Temple of Nod, hides friendly buildings and units around it. Infantry,
> ships and the Radar Jammer detect it close up, and its armed defences ambush. The generator stays visible as
> a weak point, and costs little power in exchange. The Nod AI builds one once it has the Temple.
> Tiberian Sun Nod builds Tiberian Sun's Stealth Generator, which hides itself as well as the base, as in TS, and
> its AI builds one too.
>
> ![A cloaked Nod base](img/stealth-generator-cloak.jpg)
>
> A Nod base under its Stealth Generator, as its owner sees it: the Temple, Hand of Nod, refinery and airstrip are faint outlines over their bibs, and the generator stays solid.
