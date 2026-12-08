---
title: Drawing units live from 3D models
description: Every HD picture the launcher draws comes from one tile lookup, CNC::TileMapClass::Get_Tile; redirect its fourteen call sites and point a unit's tile at a texture your DLL draws on the launcher's own D3D11 device, and the unit is drawn from its model at any pose. Extra poses (a tank tilted on a slope) get placeholder tiles whose .meta sets the rectangle the picture fills. Each tile is repainted once, at its first lookup, so the launcher's tile cache is the pose cache.
tags: [clientg, code-patch, hooks, art, 3d, d3d11, advanced]
holds_for: Steam build 21590013
clientg_version: 1.153 (745903)
clientg_sha256: d405ed389548be51c67740bb6309de10a5f02bdfc86324a10c9ad3b663c08897
status: verified
unproven: [Windows (verified under Proton on Linux and the Steam Deck only), many live units on screen at once, the 256 MiB of extra video memory ClientG reports once the GPU drawer starts]
---

> [!NOTE]
> EA has not endorsed and does not support this product.

# Drawing units live from 3D models

## When you need this

When a unit needs pictures that can't be pre-rendered as frames: Tiberian Sun's vehicles tilt to the slope they
stand on, and every slope direction as frames would multiply each vehicle's art many times over, all of it held in
video memory from start-up. Drawn live, the unit needs only its model. If a fixed set of frames will do, ship frames
([How the launcher draws sprites](../art/how-the-launcher-draws-sprites.md)); this is far more work and far more
fragile.

> [!WARNING]
> **Fragile: this rewrites the running launcher's machine code and reaches into its renderer.**
>
> - **Verified against:** `ClientG.exe` version 1.153 (745903), SHA-256
>   `d405ed389548be51c67740bb6309de10a5f02bdfc86324a10c9ad3b663c08897` (Steam build 21590013).
> - **What it depends on:** the lookup's address and its fourteen call sites, the tile's layout, the texture function,
>   and the global that holds the launcher's D3D11 device. All of it belongs to this one build.
> - **How it fails if the client changes:** done as described here, the hook compares the lookup's first bytes and
>   every call site's offset before writing, and leaves the launcher stock on any mismatch: units draw as sprites.
> - **Rules:** everything on [Patching the launcher's code from your DLL](patching-the-launchers-code.md), and:
>   - Never repaint the shared fallback tile (below).
>   - Draw on a deferred context, never on the launcher's immediate context's state.
>   - Never wait for the GPU inside a lookup: submit the draw and let the card do it with the frame.

**Holds for:** the client in the box above.

## One lookup for every picture

The launcher is built on a 3D engine (its `SHADERS.MEG` holds mesh, skinned-mesh and terrain shaders), but C&C's
objects never use its models. Every one is a sprite found by name and shape: the tilesets map each `AssetName` and
`ShapeIndex` to a frame ([HD tilesets and ZIPs](../art/hd-tilesets-and-zips.md)).

Every picture the HD renderer draws, from terrain to infantry to effects, comes from one function:
`CNC::TileMapClass::Get_Tile` at `0x174F4E0` (`__thiscall`; a pointer to an interned name, the shape, a report flag;
returns the tile). Fourteen call sites reach it:

```
0x15191E7 0x15192A5 0x15193AA 0x1519445 0x1519538 0x1519708 0x1519749
0x15198E7 0x1519B84 0x151A50D 0x151AAA1 0x174F4AB 0x174FBDA 0x174FC3E
```

Redirect all fourteen ([Redirect a call](patching-the-launchers-code.md#three-hook-shapes)) to a `__fastcall`
stand-in with the same arguments, which calls the stock function and returns its tile. The lookup is cheap: about
2,500 calls a frame in a 1080p skirmish, together about 0.5 ms.

Names arrive interned. `0x96D820` (`__cdecl`) interns a name and returns its entry; it takes an MSVC `std::string`,
not a C string. `0x6F06F0` (`__thiscall` on the name reference) returns an entry's characters. Intern your unit's
asset name once and compare entries, not strings.

Handing back another name's tile from the stand-in draws that art in the unit's place for the whole match.

## A tile's texture

A tile is 0x1C bytes (vtable `0x1DEA0E0`): its frame set at `+0x08`, an animation at `+0x0C`, the frame's index at
`+0x14`. `0x1749570` (`__thiscall` on the tile) returns the frame's launcher texture, loading it on first use. That
texture holds a D3D11 shader view. Find it without trusting an offset: make a 1x1 texture and view of your own to
learn the shader view's vtable, then scan the launcher texture's first 48 words, and one pointer level below each,
for an object with that vtable.

Point that slot at a view of your own and the launcher draws your texture in the unit's place, at the unit's
position and facing, with house colour: the launcher's remap works on the house green the art paints its team areas
in, so a picture with its team areas in that green takes the owner's colour. Use `DXGI_FORMAT_R8G8B8A8_UNORM_SRGB`,
straight alpha, as the frames are. HD frames load as BC7 when the mod packs them so, so make a new texture rather
than writing into the launcher's.

The launcher draws a frame in the rectangle its `.meta` gives (`size` is the canvas, `crop` the rectangle within it),
not at the texture's own size: a texture larger than the frame's TGA fills the same rectangle.

**Repaint each tile once.** The launcher keeps a tile for the session, so a picture set at the tile's first lookup
stays: the launcher's tile cache is your pose cache. Repaint only tiles you haven't seen yet.

**Never repaint the fallback tile.** A shape with no frame returns the launcher's fallback tile, the same one for
every missing shape, so repainting it would put your picture on every one. Before repainting, call the stock lookup
again with the report flag off and check it returns the same tile you were given. Never return NULL from the
stand-in: the callers don't check for it.

## Poses with no frame

A pose the art never had (a tank tilted on a slope) has no tile. Give it one:

1. **Pick the shape in the DLL.** The DLL chooses the shape each object exports, so encode the pose in it: for
   example the flat shape plus the unit's frame count times the slope type.
2. **Add placeholder frames.** Add a frame per extra shape to a unit ZIP of your own mod's, each a transparent 4x4
   TGA, with a `.meta` whose `crop` is the rectangle the live picture will fill. The launcher never opens a ZIP that no
   object type's art comes from, so put them in one that is in use.
3. **List them in the tileset.** Add a tile per extra shape to your copy of `RA_UNITS.XML`
   ([HD tilesets and ZIPs](../art/hd-tilesets-and-zips.md)). The launcher loads its tileset files by name.

The stand-in sees the extra shape's lookup like any other, and paints the placeholder's view with the posed picture.
A 4x4 placeholder costs nothing in video memory until it is painted.

## Drawing on the launcher's device

The launcher's `ID3D11Device` is at `0x2005120`. Draw on it, on a deferred context of your own:

- Record each picture on the deferred context, finish it with `FinishCommandList(FALSE, ...)`, and run it on the
  immediate context with `ExecuteCommandList(list, TRUE)`, which restores the launcher's state afterwards.
- Don't wait for the card. A submitted draw costs 0.1 to 0.4 ms and the card draws it with the frame; waiting for it
  inside the lookup stalls about a whole frame behind the launcher's own queued work.
- The first draw of a session takes 12 to 34 ms while the driver builds its pipeline.
- Compile shaders at start-up with `d3dcompiler_47.dll`: Proton ships it, and Windows has it as part of the system.

The launcher is limited by its CPU, not the GPU: on a desktop PC a 1080p skirmish runs at 42 to 46 fps with the GPU at about 4% and
ClientG using about 1.2 cores. A unit's poses drawn on the GPU and kept cost nothing measurable a frame: the same
match held 41.9 fps with sprites and 42.1 drawn live.

## How it was verified

- **The lookup and its call sites:** read from `ClientG.exe`'s code; with all fourteen redirected, a skirmish's
  terrain, overlays, smudges, infantry, vehicles, buildings and their build-ups and effects all pass through the
  stand-in, counted per call site.
- **A swap and a texture of your own:** a unit's name swapped for another's for a whole match; a magenta box, then a
  model drawn on the CPU, then on the GPU, in a unit's place, moving and turning with it.
- **House colour:** a model's team areas in house green took each owner's colour.
- **Placeholder tiles:** units drawn tilted on Tiberian Sun slopes in skirmishes on Linux under Proton and on the
  Steam Deck, each picture filling its placeholder's `.meta` rectangle; a ZIP no object type uses was never opened,
  and a tileset file under another name was ignored.
- **The fallback tile:** two different missing shapes returned the same tile.
- **Unproven:** Windows; dozens of live units turning on screen at once; and why ClientG's reported video memory
  rises by 256 MiB once the GPU drawer starts, when the textures it draws come to a few MB.

> [!TIP]
> **In Tiberian Factions**
>
> A dev-only probe draws nine Tiberian Sun GDI ground units from their HD models, tilted on Tiberian Sun ramps,
> with their turrets carried round on the tilted hull. Each model is textured from its sprite art's own renderer, so
> live and sprite match to within a few levels of colour, baked shadow included. Aircraft and walkers stay sprites,
> as Tiberian Sun never tilts them.
