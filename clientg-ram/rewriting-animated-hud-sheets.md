---
title: Rewriting the launcher's animated HUD sheets
description: The radar's switch-on sheet plays only under their stock names, and the launcher's texture lookup can't see them in a match; find the sheet's Direct3D texture by its vtable and size in an off-thread read of the launcher's memory, then write over it on the UI thread, keeping the stock pixels to put back.
tags: [clientg, ram-patch, d3d11, hud, advanced]
holds_for: Steam build 21590013
clientg_version: 1.153 (745903)
clientg_sha256: d405ed389548be51c67740bb6309de10a5f02bdfc86324a10c9ad3b663c08897
status: verified
unproven: [Windows' own d3d11.dll (only DXVK under Proton was tested), the Steam Deck, LAN joiners, other ANIM_ sheets such as the radar's static loop]
---

> [!NOTE]
> EA has not endorsed and does not support this product.

# Rewriting the launcher's animated HUD sheets

## When you need this

When one faction, and only that faction, should see different art in a sheet the launcher animates by itself, such
as the radar's switch-on (`ANIM_RADARON.DDS`, a 4 × 4 grid of 830 × 720 frames on a 3320 × 2880 sheet). The
launcher finds its quad, `RadarMapAnimate_Quad`, by name and steps through the grid itself.

If every player should see the change, you don't need this page: ship the sheet loose under its stock name, the same
size and layout, and it replaces the stock one for everyone.

> [!WARNING]
> **Fragile: this writes into the running launcher's textures.**
>
> - **Verified against:** `ClientG.exe` version 1.153 (745903), SHA-256
>   `d405ed389548be51c67740bb6309de10a5f02bdfc86324a10c9ad3b663c08897` (Steam build 21590013), under Proton's
>   Direct3D 11.
> - **What it depends on:** the sheet staying the only texture of its size, loaded before a match starts and kept
>   for the session, in a format the method can write. None of this is a public interface.
> - **How it fails if the client changes:** the scan finds no texture of the sheet's size and format, writes
>   nothing, and the stock art plays. The failure is silent and harmless as long as you only write on a full match.
> - **Scanning rules:**
>   - Scan on a worker thread, never the game thread, and stop once the sheet is found. Keep its address.
>   - Read memory with `ReadProcessMemory` or after `VirtualQuery`, never by testing pointers with `IsBadReadPtr`.
>   - Before every write, check the kept address still holds the texture vtable and the sheet's size.
> - **Keep it cosmetic.** This changes only what one player's launcher draws. The simulation never sees it, so it
>   can't desync a LAN game.

**Holds for:** the client in the box above.

## What doesn't work

- **A new sheet name in the scene.** A HUD scene whose radar quads name a sheet of your own draws them solid black,
  and the radar panel stops working: no map once the radar is up, only the faction logo. A plain quad takes a new
  texture name without trouble (a sidebar background, say). The animated quads don't. A sheet in the stock's own
  uncompressed layout failed the same way. A scene that is a plain copy of the stock one, stock names kept, works.
- **Pointing the quad at its own sheet by name.** The set-texture call (`0xF604C0`) on `RadarMapAnimate_Quad`, with
  the stock name, breaks the panel the same way.
- **Looking the sheet up by name.** The GUI manager's find-texture call (`0xF301F0`, see
  [The faction encyclopedia](../front-end/faction-encyclopedia.md)) returns nothing during a match for any name, even
  for a texture on screen at the time. It works on the front end.
- **Walking pointers out from the quad.** Three levels and 1,024 objects out from `RadarMapAnimate_Quad` reached
  17 HUD textures (cameos and buttons), not the sheet.

## The method

1. **Get the texture vtable.** Every texture from the process's `d3d11.dll` shares one vtable. Create a 1 × 1
   texture and read its first four bytes. The launcher's own device is at `0x2005120` (see
   [Drawing units live from 3D models](drawing-units-live-from-models.md)); a throwaway device from
   `D3D11CreateDevice` gives the same vtable.
2. **Find the sheet, off the game thread.** Walk the launcher's committed, private, read-write memory with
   `VirtualQuery`. Read it in chunks with `ReadProcessMemory` on your own process, which fails cleanly where another
   thread freed the memory. For each four bytes equal to the vtable, check the object is still readable, then ask
   its size with `GetDesc`. The switch-on sheet is the only 3320 × 2880 texture. One scan took about 0.1 s and
   met about 36,000 vtable values.
3. **Write on the UI thread.** The sheet is `B8G8R8A8_UNORM_SRGB`, one mip level, bound as a shader resource, and
   created `IMMUTABLE`. Under Proton it is written in place; Windows' own Direct3D is untested. For each rectangle
   you change, copy the stock pixels into a texture of your own with `CopySubresourceRegion`, then write yours with
   `UpdateSubresource`. Swap red and blue if your art is RGBA.
4. **Put it back for everyone else.** In the same session, a player of another faction gets the stock frames copied
   back from your texture.

The sheet is loaded by the time a match starts: a scan run then finds it, before any radar is built.

## Traps

- **Never test memory with `IsBadReadPtr`.** A pointer walk that tested each address with it crashed ClientG; the
  same walk with `VirtualQuery` ran clean.
- **Never scan on the game thread.** The scan reads hundreds of megabytes; run it on a worker thread and do only
  the write on the UI thread. The write needs the immediate context, which isn't thread-safe.
- **ClientG is large-address-aware:** scan to the top of its 4 GB, not 2 GB.
- **Match the sheet's whole description, not just its size,** and write nothing when two textures match.
- **Only the frames you change.** The launcher plays the switch-on fast, in about half a second. Art in two or three
  frames goes unseen; to be noticed, it needs every frame of the effect.

## How it was verified

- **The failures:** each tried in a skirmish on a Linux desktop under Proton: the new-name scene, compressed and
  uncompressed, beside a plain copy of the stock scene that worked; the set-texture call on the radar quad; the
  find-texture call; and the pointer walk.
- **The method:** run in skirmishes on a Linux desktop under Proton, in one session: the faction that gets the art,
  then another, then the first again. A dev log recorded the scan (the sheet found about 0.3 s after the first call),
  each write and restore, and the thread: every write ran on the thread that owns the game window. The art showed
  in the switch-on for that faction only.
- **The sheet:** `ANIM_RADARON.DDS` from the stock textures, read for its size, format and grid.

> [!TIP]
> **In Tiberian Factions**
>
> TS Nod's radar static carries CABAL. His face, from a Firestorm briefing, sits blue under the noise of every static
> frame of the switch-on, so he flickers through the static as the radar comes up and goes down. Only a TS Nod player
> sees him, on whichever sidebar style they play. Each player's launcher makes the change for itself, from the
> message the host sends at match start to say which faction each player is.
