---
title: How the launcher draws sprites
description: The rules the HD renderer applies to unit, building, effect and beam art (canvas-centre anchoring and how EA centres its vehicles, a unit's box sized from its reach and walkers centred for it, height drawn as a shift north, the 128-shape limit on second draws, no rotation, draw scale about each draw's anchor, an alpha cutoff near half, baked shadows, beam frames 0 to 4, a beam taller than the screen from a short frame scaled up, a range ring laid from straight pieces), each one learned from a build that drew wrong.
tags: [art, sprites, hd, tilesets, launcher]
holds_for: Steam build 21590013
status: verified
unproven: [the exact alpha cutoff (observed near 128), why second draws drop shapes from 128 up, whether SHAPE_GHOST darkens an effect, why a draw scale leaves the selection box and health bar unscaled, whether the vortex's exported size changes what the launcher draws]
---

> [!NOTE]
> EA has not endorsed and does not support this product.

# How the launcher draws sprites

**Holds for:** C&C Remastered Collection, Steam build 21590013. EA has stopped patching the game and archived the
source in January 2025, so this should hold.

**HD mode only.** This page describes the HD renderer. See [HD-only mods](../getting-started/hd-only-mods.md).

## When you need this

Before you ship any new HD art for a unit, building, effect or beam. Each rule here cost at least one build that
drew wrong, and most of them fail silently. Art copied straight from EA's own ZIPs already follows them.

## The frame and its `.meta`

An HD frame is a TGA in a ZIP, with a `.meta` beside it. EA's Medium Tank, frame 0:

```json
{"size":[192,192],"crop":[59,57,134,152]}
```

`size` is a virtual canvas. `crop` is the box on that canvas, left, top, right and bottom, where the TGA sits, so
the TGA is exactly 75 × 95 pixels. The launcher places the **centre of the canvas** at the object's draw position.
The crop only says where on the canvas the pixels go.

**So compose every frame with its visual centre at the canvas centre.** Art placed low on the canvas draws low on
the map. Shots then hit the real, undrawn spot, and the selection box floats above the art. Fix it by placing the
art, not by changing the crop. EA's own HD vehicles centre their hulls on the canvas. Measured over 27 of them
from both games (the 32 hull frames, counting pixels of alpha 200 and up so the soft baked shadow stays out), the
middle of the hull's opaque box sits within about 1.5 classic pixels of the canvas centre. The Mammoth Tanks are
the exception, about 2.5 pixels high. Turrets and barrels stick up past the centre, and the hull's lowest pixels sit
6 to 14 classic pixels below it, further for bigger vehicles, so check a ground line against several of EA's
vehicles, never the Mammoths alone.

**The ground line.** Because the canvas centre is the anchor, how far the art's lowest opaque pixels sit below the
canvas centre is the object's ground line. Measure it in full canvas space (add the `.meta` crop's offset) and
divide by the canvas's scale to get classic pixels. Two stances of one object, or a unit and the building it
deploys into, must share a ground line, or the sprite hops north or south when one replaces the other.

Selection boxes follow the same logic: the launcher centres a unit's box on the unit and a building's on its plot,
and takes only the size from the DLL. See [Building selection boxes](building-selection-boxes.md).

**Size a unit's box from its reach.** The launcher centres a unit's box on the unit and draws the health bar above
it, so make the box the art's width by twice the farther of its top and bottom from the canvas centre, or the bar
cuts into the art. That makes centring matter most for tall units: a walker drawn with its feet at the canvas centre
gets a box twice its height, half of it empty below its feet. Centre a walker's legs and body on the canvas the way a
vehicle's hull is centred, its turret sticking up.

## Height is a shift north

The DLL draws an object off the ground by moving it up the screen. EA's draw code subtracts the object's height from
its screen y (`y -= Lepton_To_Pixel(Height)` in `AircraftClass::Draw_It`, `BulletClass::Draw_It` and
`TechnoClass`), and the position the DLL exports is that shifted point. Screen-up is map-north, so a raised object
draws exactly where an object on the ground that far north would.

- **Anything drawn at a raised object goes north by its height.** EA's bullet code marks the cells a flying shot
  covers at `Coord_Move(Coord, DIR_N, Height)`; put a trail puff or a flash at the same point.
- **Height and north-south movement look the same on screen.** A fall reads as a slanting fall only when the
  object also moves east or west. One moving north while it drops can hang still on screen.

## Rules

| Rule | What goes wrong otherwise |
|---|---|
| **Second draws use shape numbers 0 to 127 only.** A turret, radar dish or overlay is a second draw on the same object, and shapes from 128 up draw nothing. | The turret silently vanishes. A body drawn in the first draw can use shapes up to 255. A second draw can also take another house's colour: see [The Iron Curtain in another colour](iron-curtain-colours.md). |
| **Sprites can't be rotated.** In play, an export with `CNCObjectStruct::Rotation` set drew flat: as an effect, as a unit-typed export, and either one drawn fading. | Anything that must follow an angle can't be one sprite. Build it from round pieces laid along the line, or use the beam line below. |
| **Pixels below about half alpha are discarded.** | A soft, low-alpha shadow or glow draws as nothing. |
| **Every animation stage needs a tile.** Declare as many tiles as the animation has stages. | A stage with no tile draws as a white box. |
| **An effect with HD art only still needs `ImageData`.** An animation with no classic image gets a null `ImageData`. | It draws as a green placeholder. Give it another animation's `ImageData` (a donor), and its HD tile is then found by name. |
| **Write straight (unpremultiplied) alpha.** | Colour pasted through a mask onto a transparent canvas comes out darkened, and the launcher draws it darkened. |
| **A free animation is always its own object.** The export walks every map layer and starts a new root object for each one (`CurrentDrawCount = 0` before each `Draw_It`, EA's `DLLInterface.cpp`). | An animation placed on a unit never becomes part of that unit's draw, however close it sits. |
| **A draw scale scales each draw about its own anchor.** The `scale` argument of `Techno_Draw_Object` (`0x0100` is 1:1, `TECHNO.H`) reaches the launcher as `CNCObjectStruct::Scale`, and the launcher honours it: EA draws its atom blast animation at `0x300`. | A scaled unit's turret, a separate draw, slides off its hull, and its selection box and health bar keep the classic shape's size. Size a unit with its classic shape instead (see [HD tilesets and ZIPs](hd-tilesets-and-zips.md#size-comes-from-the-classic-shape)). |
| **A delayed animation is drawn while it waits.** `AnimClass`'s `timedelay` holds back `Start()` until the delay runs out, but the check that would keep it off screen meanwhile (`if (Delay) return(false);` in `AnimClass::Render`) is compiled out (`#ifdef VIC`). | It shows, unstarted, for the whole delay. Leave the delay at 0 for art that must not show early. |

## Shadows are baked in

The game draws a separate shadow only for things in the air: a bullet with `Height > 0` whose type has `Shadow`
set (`BULLET.CPP`), and aircraft in flight. On the ground, a shadow is part of the object's own art. A classic
shape carries shadow pixels, which `TechnoClass::Techno_Draw_Object` darkens through a shadow table (`TECHNO.CPP`,
which switches to the air table when `Height > 0`). An HD frame carries its shadow baked in. Every ground shadow is part of the
sprite, EA's included. EA's Medium Tank frame above carries its shadow as pure black at alpha 191.

So bake the shadow into each frame as an offset copy of the object's silhouette, pure black at around alpha 191,
under the sprite. Keep it above the alpha cutoff after any resize. A shadow anchored to the bottom of a diagonal
hull's bounding box collapses into a detached blob at the diagonal facings. An offset of the whole silhouette hugs
the hull at every facing.

## Worked example: a beam the launcher can't draw

Tiberian Sun's Disruptor fires a sonic wave: a shimmering band from the tank to its target. TS draws it by
displacing screen pixels along the line (OpenTS's `wave.cpp`), and ships no art for it. The Remastered launcher has
no per-pixel effect a mod can use for that, so the band has to be built from sprites. It took Tiberian Factions
weeks of builds, and it's a good map of the limits above:

| Tried | Result |
|---|---|
| One long band sprite, rotated to the target | Rotation is ignored (above), so the band only lined up at one angle. |
| A thin bar, rotated | Drew unrotated in play. |
| A chain of round discs along the line | **Works.** Round pieces don't need rotating. Discs 32 leptons apart read as a band; at 64 they showed as beads. |
| The discs owned by the firing player | The launcher tints an owned effect in its house colour, which turned the band gold. The discs carry no owner. |
| `Cloak` on the discs, for a shimmer | Ignored, on an effect and on discs exported as units alike. |
| `SHAPE_PREDATOR` (the stealth shimmer) | Draws nothing, and warps nothing. |
| `FlashingFlags` | A strobe, not a shimmer. |
| A lit window sliding down the band, like TS's pulse | Works as a mechanism, but TS's pulse is smaller than one disc, so it can't read like TS. |
| TS's brightness ladder as a pale overlay | TS multiplies the colours beneath. An overlay can only add, so it never looks the same. |
| The chronal vortex | The only true screen warp the launcher offers, and the DLL can place it anywhere through the map export's `VortexActive` and `VortexX/Y`. But it always draws Red Alert's whole chronosphere whirlpool, about 350 px across where EA's export sends a fixed 64 px size, anchored at the coordinate's top-left rather than its centre, and churning for as long as the flag stays on. EA fills the fields straight from the one `ChronalVortex`, so a real chronosphere vortex takes the slot over. |
| `SHAPE_FADING` plus a small, repeating change of scale (12%, every 6 stages) | **Shipped.** The only motion that read like TS's shimmer. |

Two things this shows for any effect along a line:

- **A chain of overlapping sprites can't give a hard edge, or keep a texture.** Discs overlapping several deep fade
  out at the band's edge whatever the disc's own edge does, and they smear any mottling in the art. If you need a
  hard edge, the beam line (below) is the only primitive that follows an angle.
- **Make the effect the weapon.** Once the band was a chain of discs, its damage could ride the discs too: each
  cell's disc damages what stands in it, so the band hurts what it visibly crosses.

## Worked example: a range ring

A ring round a tower can't be one sprite: sprites can't be rotated (see Rules), and a ring drawn for one range is
wrong for every other. Build it from short straight pieces instead.

- **One frame per step.** Draw a thin line for each whole-pixel step the outline uses, such as (1, 2) and (2, 1),
  centred on its own canvas, in a few lengths of each (1, 2, 4 up to 32 steps) so a long edge takes few pieces.
  Give every frame its own tile, or it draws as a white box.
- **Lay the pieces end to end on whole pixels.** The launcher centres a sprite on a whole classic pixel, so each
  piece has to start exactly where the last one ended. Where two pieces overlap, the ring shows a bright spot.
- **Shape it the way the game measures.** A weapon's reach is the octagon `Distance` measures (the longer axis plus
  half the shorter), so its ring has corners at (3m, 0) and (2m, 2m) and is laid in (1, 2) steps. A field or sensor
  that measures true distance gets a circle: one eighth laid in a few steps, mirrored eight ways. Red Alert's Gap
  Generator jams every cell within that octagon (`Jam_From`), so its ring is one too.
- **Centre a weapon's ring on its fire point.** `In_Range` measures from the fire point, out to the weapon's range
  plus its `PrimaryOffset`. A ring round the building's centre sits off from where the tower really reaches.
- **Centre a reach measured from a cell on that cell.** The Gap Generator jams from `Coord_Cell(Center_Coord())`,
  the centre of the cell it stands on, which for a 1x2 building is half a cell below its middle.
- **Make each piece its own object entry.** Export it carried by the building, unselectable, with `VisibleFlags` set
  to the owner's bit so only the owner sees it, and a `SortOrder` above the layer's objects. It takes no extra shape
  numbers, so the only limit is how many shapes one frame can hold. Keep to a few hundred: EA's rally-line code
  notes that too many shapes in one frame crash the client.
- **Paint it house green and export it with its owner.** The launcher then draws it in the owner's team colour.

**Only the outer edge.** Select several towers of a type and their rings overlap into a tangle of lines. Draw only
the outline of all of them together: before laying each step, test its midpoint against every other ring of the
same player, and skip the step if it falls inside one. Test in half pixels, so a midpoint between two whole pixels
is exact. Use the same measure as the ring's shape: `max + min / 2` against the reach for an octagon, `dx² + dy²`
against the reach squared for a circle. The steps left over form stretches; lay each stretch with the fewest
pieces, longest first. Overlapping rings then read as one boundary, the ground every one of those towers covers,
and the pieces skipped inside are pieces saved from the frame's budget.

**Round a building being placed.** Placing never reaches the simulation: the DLL hears nothing until the click, so
each launcher has to report it. In a hook on the launcher's cursor update, read the input mode (`0x20F1C90`, 1 while
placing) and the ghost's top-left cell from the placement view (call `0x70C680`, cdecl, no arguments; x at `+0x664`,
y at `+0x668`). Send them to the host on one of EA's mod commands (see
[Mod hotkey commands](../launcher-data/mod-hotkey-commands.md)), with a marker value no key press sends, and only
when they change. The cell counts from the visible map's corner with its one-cell border, the same cell the place
click sends, so the host finds the plot as `DLLExportClass::Place` does and draws that building's ring there for
that player only.

> ![Two overlapping range rings drawn as one outline](img/range-rings-outer-outline.jpg)
>
> Two overlapping weapon rings, as their owner sees them: one octagon's edge stops where it enters the other, so
> the pair draws as a single outline with a notch where they meet.

## Worked example: a beam taller than the screen

An orbital strike such as Tiberian Sun's Ion Cannon is a column that comes down from above the top of the screen onto
one cell. How tall it must be depends on the zoom: at 1080 high the launcher draws a cell 64 px times the zoom
factor, so at the widest of CFE's zoom factors (0.246875, see [CFE Patch Redux ports](../engine/cfe-patch-ports.md))
about 68 rows are on screen at any resolution, and at stock Red Alert's widest (1.0) about 17. A beam of 70 cells
reaches the top from any target at either. Four things make it draw:

1. **A short classic frame, scaled up.** The launcher fits the HD art to the classic frame, and draws a frame taller
   than about 10 cells shrunk to about that height
   ([size comes from the classic shape](hd-tilesets-and-zips.md#size-comes-from-the-classic-shape)). An animation's
   `VirtualScale` is applied after that, so keep the frame at 240 classic pixels or less and scale it up: a 2 × 240
   frame at `0x700` (seven times) draws 14 × 1680, 70 cells high and a little over half a cell wide. The scale
   widens the beam as much as it lengthens it, so the frame's width is the beam's width divided by the scale.
2. **A canvas the same shape as the drawn box.** The canvas is fitted to the box whatever its own shape, so give it
   the box's proportions or the art stretches: 60 × 7200 for the 14 × 1680 box, about 4.3 canvas pixels per classic
   pixel.
3. **The art tiled before it ships.** Tiberian Sun's `IONBEAM.SHP` is a 29 × 120 segment that its engine repeats up
   to the sky (`art.ini` `Tiled=yes`). The launcher can't repeat an animation, so stack the segment into the canvas
   at pack time: ×2 and thirty copies make 60 × 7200.
4. **Drawn from its base.** `AnimClass::Draw_It` draws with `SHAPE_CENTER`, which puts half the beam below the target.
   Add `SHAPE_BOTTOM` for the beam's type so its foot sits on the cell and all of it rises north.

Tiberian Dawn's own Ion Cannon (`IONSFX`) draws the same way, a 72 × 191 frame at `VirtualScale` `0x200` from its
base: about 16 cells, short of the top at a wide zoom.

## Beams

A beam weapon such as the Obelisk's is drawn by the launcher as lines, not as a sprite. Each object exports at most
3 lines (`MAX_OBJECT_LINES` in `DLLInterface.h`), and each line has an animation `Frame`. `MAX_OBJECT_LINES` sizes
an array inside `CNCObjectStruct`, the packed struct the launcher reads, so a mod can't raise it.

**Only Tiberian Dawn's DLL exports lines.** In EA's TD source, `CC_Draw_Line` hands each line to
`DLL_Draw_Line_Intercept`, which adds it to the object being drawn, with `TechnoClass::LineFrame` as its frame, and
drops any past the third. EA's Red Alert DLL has none of this: it sets `NumLines` to 0 and never adds one, and Red
Alert's `TechnoClass` has no `LineFrame`. A Red Alert mod that wants a beam ports TD's `CC_Draw_Line`, the
intercept and the two `LineFrame` / `LineMaxFrames` fields.

**Use frames 0 to 4 only.** From frame 5 up, the launcher draws a giant square at each end of the line, in the
line's colour. TD's Obelisk never hits this: its `LineMaxFrames` is 5. Lines can go at any angle, unlike sprites.

## How it was verified

- **The `.meta` format and the baked shadow:** read from the base game's own `MTNK.ZIP`.
- **EA's vehicle centring:** measured on the hull frames of 14 Red Alert and 13 Tiberian Dawn vehicles from
  `TEXTURES_RA_SRGB.MEG` and `TEXTURES_TD_SRGB.MEG`, at 128/24 canvas pixels per classic pixel, matching
  Tiberian Factions' earlier measurement of 21 of them, which its centring tool for voxel vehicles is built on.
- **Shadows only in the air, and three lines per object:** EA's released source (`BULLET.CPP`, `TECHNO.CPP`,
  `DLLInterface.h`). The Obelisk's 5 line frames are
  in EA's TD source.
- **Lines in each game:** EA's TD `CONQUER.CPP` (`CC_Draw_Line`), `TECHNO.CPP` (`LineFrame`, `LineMaxFrames`) and
  TD's `DLLInterface.cpp` (the intercept); in EA's Red Alert source the only `NumLines` writes set it to 0, and no
  `LineFrame` exists. TF's Red Alert DLL ports the TD path and draws TD's Obelisk beam with it.
- **Free and delayed animations:** EA's export loop (`DLLInterface.cpp`, the layer loop around `Draw_It`) and
  `ANIM.CPP` (the `#ifdef VIC` check in `Render`, `Start()` deferred in `AI`); `VIC` is defined nowhere in the
  released source. TF saw delayed animations drawn before they started, and stopped using the delay.
- **Height as a shift north:** EA's `AIRCRAFT.CPP`, `BULLET.CPP` and `TECHNO.CPP` (the `Lepton_To_Pixel(Height)`
  subtractions, and `BulletClass`'s `Coord_Move(Coord, DIR_N, Height)`), and the export, which sends the drawn
  position. TF draws its missile trails north by the missile's height, and its drop pods fall in from
  the side because a fall from the south didn't read as one.
- **The draw scale:** the `scale` default in EA's `TECHNO.H`, the `Scale` field the export fills
  (`DLLInterface.cpp`) and the atom blast's `0x300` in `ADATA.CPP`. The sheared turret and the unscaled box are
  observed: TF scaled a unit this way and dropped it for a classic shape of the right size.
- **The ground line:** TF's walker and its deployed building drew a hop until their art's lowest pixels
  matched, measured as above.
- **Box size and tall units:** TF sizes every HD unit's box this way (`UnitTypeClass::Dimensions`). Its C&C3
  Juggernaut and Avatar, packed with their feet at the canvas centre, drew boxes twice their height in game, with the
  bar over empty ground. Centred as above, their boxes measure 39 × 55 and 32 × 40 classic pixels, the proportions of
  its Tiberian Sun walkers' boxes (the Titan's 29 × 49), which sit right in game.
- **Each rule:** found in TF's art, where a build drew wrong and the fix was confirmed in game. The
  canvas-centre anchor was also tested against the competing idea that the crop's centre is the anchor. A tall
  sprite placed by its content centre sank into its own platform, and placing it by the canvas centre fixed it.
- **The beam example:** the attempts and their results recorded in TF's notes and history, OpenTS's
  `wave.cpp` (TS's per-pixel displacement), and the vortex fields (`VortexActive`, `VortexX/Y`, `VortexWidth/Height`)
  in EA's `DLLInterface.h`, which EA's `DLLInterface.cpp` fills from `ChronalVortex` with the size fixed at
  `Pixel_To_Lepton(64)`. Each result was seen in play. The vortex was only ever sent EA's 64 px size, so whether
  another size changes what the launcher draws is untested.
- **The tall beam:** EA's TD source draws `ANIM_ION_CANNON` with `SHAPE_BOTTOM` in the virtual window (`ANIM.CPP`)
  and `VirtualScale` `0x200` (`ADATA.CPP`). `Tiled=yes` is in Tiberian Sun's own `ART.INI`. TF's TS beam, built as
  above, came down from the top of the screen onto a target near its bottom edge at TF's widest zoom, without
  stretching, in a played skirmish on Linux under Proton; the cell sizes are measured off the screen recordings.
  The zoom arithmetic is TF's measurement of the launcher's grid at each zoom factor.
- **Observed only, not read from code:** the 128-shape limit on second draws, the ignored rotation, the alpha
  cutoff, the white box, the green placeholder and the squares at frame 5. Each was seen in play and worked around.
  The cause behind each one is inside the launcher.
- **The placing report:** the ghost's cell read on every cursor update, and the ring followed the ghost cell for
  cell, in skirmish on Linux under Proton.
- **The range ring:** drawn in play round towers, fields and a building being placed, seen by its owner only and
  in team colour; overlapping rings drew as one outline, in skirmish on Linux under Proton.
- **The ignored rotation:** the DLL logged the `Rotation` it exported, and every form drew flat. An earlier test that
  seemed to show a rotated sprite cut to its unrotated frame hadn't recorded which way the art itself faced.

> [!TIP]
> **In Tiberian Factions**
>
> TF's Tiberian Sun walkers taught most of these rules. The Titan ships exactly 128 shapes: 8 facings × 12 walk
> frames, plus 32 turret frames. The Mammoth Mk. II's railgun beam drew giant squares in its line colour until
> its frame count dropped to 5. Its Tiberian Sun Ion Cannon is the tall beam above: `scripts/ts_pack_ion.py`
> tiles the art, `scripts/build_tfassets.sh` makes the 2 × 240 stub, and `redalert/adata.cpp` and
> `redalert/anim.cpp` set the scale and the bottom anchor. Every TF vehicle is centred on its canvas after packing, and given a baked shadow
> fitted to EA's Mammoth tanks.
>
> ![A TS Titan, selected](img/ts-titan-selected.jpg)
>
> TF's Titan, a Tiberian Sun walker, selected: the box brackets the hull, the turret is a second draw, and the shadow is baked into the art.
