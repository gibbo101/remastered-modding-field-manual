---
title: Sprite memory and DDS
description: "The launcher keeps every texture of every enabled mod in video memory from start-up, uncompressed for ZIP frames; DDS cuts that by about three quarters but has rules (loose files only, whole canvas, no crop) and DXT rounds greys toward green, so ship terrain, the UI atlas and cameos as DDS and sprites as ZIPs; a DLL can hand the graphics card a BC7 copy of each ZIP frame instead, at about a byte a pixel and without DXT's colour shift."
tags: [art, video-memory, dds, zip, performance, hd]
holds_for: Steam build 21590013
status: verified
unproven: [the numbers on cards other than the ones measured, BC7's memory and start-up figures on Windows (played, not measured)]
---

> [!NOTE]
> EA has not endorsed and does not support this product.

# Sprite memory and DDS

**Holds for:** C&C Remastered Collection, Steam build 21590013. EA has stopped patching the game and archived the
source in January 2025, so this should hold.

**HD mode only.** This page describes the HD renderer. See [HD-only mods](../getting-started/hd-only-mods.md).

## When you need this

When your mod carries a lot of art: many new units and buildings, asset packs, or HD art at a finer canvas than
EA's. The launcher keeps everything it might draw in video memory, so a big mod can outgrow a 4 GB card, and the
Steam Deck shares its memory with the system. A mod with a handful of new types doesn't need this page.

## Everything loads at start-up

At start-up the launcher uploads every texture of every enabled mod (the "splash preload"), whatever a match will
use. It never unloads unit, building or effect art within a session. Measured on one desktop with Tiberian Factions and
one of its asset packs:

| Build | Main menu | In play |
|---|---|---|
| Base game, no mods | | 2,258 MB |
| The mod, frames in ZIPs | 4,758 MB | 4,796 MB |
| The same art, whole-canvas DDS frames | 4,246 MB | 4,284 MB |
| DDS frames, preload off | 534 MB | 700 MB |

**Mounting a ZIP unzips all of it.** When the launcher mounts an art ZIP it unzips every `.tga` member into memory
at once, before any frame is asked for. With the preload on, every ZIP is mounted at start-up, so the time spent
unzipping grows with the total size of a mod's art. In one measurement, unzipping was about two thirds of the art
load (see [Start-up time](../engine/start-up-time.md)). Reading a frame later costs nothing extra.

Terrain is the exception: a map's terrain tiles load during its loading screen, and only the tiles it uses (see
[Adding a theatre of your own](../maps-and-lobby/custom-theatres.md#video-memory-per-tile-used)).

The launch option `NOSPLASHPRELOAD` turns the preload off, and each tile then loads when it's first drawn. **But a
tile then opens only the ZIP that carries its own name.** A tile whose frames sit in another tile's ZIP draws as
the missing-texture frog: shared art, and the opener tiles that draw
[TD art from the base game](../using-what-the-player-owns/td-art-from-the-base-game.md). A mod that relies on
either needs the preload.

## What a ZIP frame costs

The launcher holds a ZIP's frames uncompressed: four bytes a pixel of each frame's crop. Each frame becomes its own
texture, 8-bit RGBA in sRGB with no mipmaps, created on the launcher's main thread: the TGA is turned top-down and
its BGRA bytes become RGBA. A 300 × 300 frame costs 360 KB of video memory, whatever its compression in the ZIP. Cropping each frame to its
visible pixels (its `.meta` `crop`, see [How the launcher draws sprites](how-the-launcher-draws-sprites.md)) is the
first saving. A finer canvas costs the square: art packed at 8 canvas pixels per classic pixel holds about 2.25
times the pixels of EA's 5.33.

**Share art where you can.** Two types with `Image=` naming the same art hold it once. Identical frames in one
ZIP, or identical ZIPs, can name one copy in the tileset. See [HD tilesets and ZIPs](hd-tilesets-and-zips.md).

## DDS frames, and their rules

A sprite's frames can also ship as loose files in a folder named like its ZIP, and a `.dds` there answers to the
`.tga` name the tileset uses. DXT5 with mips costs about one byte a pixel of the canvas, roughly a quarter of an
uncompressed frame, and in that test whole-canvas DDS frames saved about 250 MB in play. The rules:

- **Loose files only.** A DDS inside a ZIP never loads: named `.dds` it draws as the missing-texture frog, named
  `.tga` nothing draws.
- **Whole canvas, no crop.** A loose frame is stretched over the object's whole draw box, and its `.meta` crop is
  ignored. Save each frame on its full canvas, margins clear. A frame cut smaller is drawn stretched.
- **DXT changes colours.** DXT keeps two colours for each 4 × 4 block, in 5:6:5 bits, so it loses fine detail and
  rounds greys toward green, and green is the team colour. In one test, a third of a construction yard's grey pixels
  leaned green once encoded (1% in its TGA), and in game they drew as team-colour speckle over its concrete.

**Where DDS works well:** terrain tiles (see
[Adding a theatre of your own](../maps-and-lobby/custom-theatres.md)), the UI atlas (see
[The UI atlas](../front-end/the-ui-atlas.md)) and sidebar cameos (see [Sidebar cameos](sidebar-cameos.md)). All
of them are big, flat or drawn small, and none carries team colour. **Unit and building sprites are better left as
ZIPs.**

## BC7 frames from your DLL

A third way keeps the ZIPs and hands the graphics card a BC7 copy of each frame. BC7 costs about a byte a pixel, like
DXT5, but keeps colours far closer, so team colour comes through clean. It is a launcher code patch, made from the copy
of your DLL the launcher loads at start-up (see
[Patching the launcher's code from your DLL](../clientg-ram/patching-the-launchers-code.md)):

- **A pack of BC7 frames** beside the ZIPs. Each frame is the RGBA the launcher would upload (top-down, red first),
  padded with transparent pixels to a multiple of 4 on a side its canvas has room for, since Direct3D 11 takes BC7 only
  in whole 4 × 4 blocks, with its padded crop stored beside it. A frame with no room stays out. Key each frame by its
  path and its ZIP member's CRC, so a ZIP newer than the pack loads as before.
- **At the mount,** where the launcher unzips each member, skip the unzip of a `.tga` the pack holds with the same CRC
  and size: hand back a TGA header with the padded size and a marker, and rewrite the frame's `.meta` crop to the
  padded one.
- **At the load,** a marked header loads header-only, and the texture made from it takes the pack's blocks.
- **On the device,** hook texture and view creation. The launcher names RGBA8 for every sprite's view, so a BC7
  texture's view has to name BC7 too. Make a 4 × 4 BC7 texture and view first, and hook nothing if the device refuses
  them; if it refuses one frame, decode that frame and make it as RGBA.

With a large HD pack and a mod's own art, measured on the same setups each time:

| | ZIP frames | BC7 copies |
|---|---|---|
| Desktop, video memory at the menu (1080p) | 5.47 GB | 3.44 GB |
| Desktop, click to front end | 28.5 s | 23.7 s |
| Steam Deck, graphics memory in a match | 4.8 GB | 3.4 GB |
| Steam Deck, click to front end | 40 s | 34 s |

For the HD pack's frames alone, video memory fell by about 60%. Frame times in play are the same (a played Deck match,
90 fps). Every frame was compared with its source, a median error of 1.2 in 255, and with an encoder that penalises a
grey leaning toward team green, no frame drew team-colour speckle. A player couldn't tell the two builds apart blind.

## How it was verified

- **The preload:** the `NOSPLASHPRELOAD` option is in `ClientG.exe`; Tiberian Factions' art dropped to the frog
  without it, and its memory fell as in the table. The test the launcher makes before the preload was read from
  `ClientG.exe` on disk.
- **The unzip at mount and the texture format:** the launcher's code, and a DLL hook on the mount and on texture
  creation that logged each ZIP's members and each texture's size and format as it was made.
- **The memory figures:** measured by TF on one desktop (an RTX 5070) on the same map and start each
  time. They show proportions; other cards and drivers will differ.
- **The DDS rules:** TF's frames in each form, and its shipped loose DDS terrain frames, UI atlas and
  cameos. The green shift was measured on the encoded frames before it was seen in game.
- **BC7 copies:** measured on a Linux desktop under Proton and on a Steam Deck, and played on Windows without a
  fault; shipped in Tiberian Factions. Windows was played, not measured.

> [!TIP]
> **In Tiberian Factions**
>
> TF keeps the preload on whatever the player's launch options say, since its shared art and base-game TD art
> depend on it: a launcher patch skips the option's test (`ClientG.exe` 1.153 (745903), `cmp byte [0x1F7F455], 0` at `0x7AE14B`,
> the byte the option clears). TF ships
> its UI atlas as a 62 MB DDS instead of a 176 MB TGA, and 552 cameos as DDS (about 33 MB instead of 176 MB). Its
> unit and building sprites stay in ZIPs, after the DDS trial speckled its construction yards, and a 383 MB pack of BC7
> copies (its own art and Tiberian Sun HD Assets') goes to the graphics card instead.
