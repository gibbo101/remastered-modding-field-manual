---
title: In-match HUD buttons
description: Add a button of your own to the in-match sidebar's Repair, Sell and Map row, bind its click from the launcher, grey it out from a flag the DLL already sends, and have it aim at the map as a superweapon does, with the aim kept up between clicks. Also, rescaling the sidebar's power meter, which fills against a fixed 1,500.
tags: [clientg, code-patch, hud, sidebar, bui, buttons, power, advanced]
holds_for: Steam build 21590013
clientg_version: 1.153 (745903)
clientg_sha256: d405ed389548be51c67740bb6309de10a5f02bdfc86324a10c9ad3b663c08897
status: verified
unproven: [a loose GUITEXTURESETS.XML in place of a same-size one inside a replacement CONFIG.MEG, a button that hides without leaving its gap in the row, a second new button in the same row]
---

> [!NOTE]
> EA has not endorsed and does not support this product.

# In-match HUD buttons

## When you need this

When your mod needs a control the player clicks during a match, beside Repair, Sell and the map toggle: a power
toggle, a waypoint mode, a mode of your own. A key is simpler if a key will do: see
[Mod hotkey commands](../launcher-data/mod-hotkey-commands.md). Also when the sidebar's power meter should show
how much of the power made is in use, rather than filling against a fixed 1,500.

> [!WARNING]
> **Fragile: this patches the launcher's code.** Read
> [Patching the launcher's code from your DLL](patching-the-launchers-code.md) first. Its rules apply to every
> write here.
>
> - **Verified against:** `ClientG.exe` version 1.153 (745903), 34,797,928 bytes, SHA-256
>   `d405ed389548be51c67740bb6309de10a5f02bdfc86324a10c9ad3b663c08897` (Steam build 21590013).
> - **What it depends on:** the HUD's bind and sync functions at the two hook sites, the aim functions, the two
>   calls that end an aim, the meter's scale load, and free bytes in the code cave.
> - **How it fails if the client changes:** check every patch site's bytes before writing, and write nothing if
>   one differs. The button then shows but does nothing, and the meter fills as stock.
> - **Keep it in the launcher.** The button only changes what one launcher sends. The DLL still decides what each
>   click does, so it can't desync a LAN game.

**HD mode only.** This page describes the HD renderer. See [HD-only mods](../getting-started/hd-only-mods.md).

## The button: a cloned widget in the HUD scene

The in-match sidebar is a `.BUI` scene like the front end's: `RA_TACTICAL_UI.BUI` for Red Alert's HUD and
`TACTICAL_UI.BUI` for TD's, chosen per faction in `FACTIONS.XML`. A loose copy under `Data/ART/GUI/` replaces the
stock one at any size (see [BUI screens](../front-end/bui-screens.md)).

1. **Clone the map button** (`BtnMap`) and its disabled quad inside `RepairSellButton_Group`, give both new names,
   and move the row's buttons to make room. TD's row of three plates has to narrow to fit four.
2. **Give it its own look.** A button draws with a texture set named in `GUITEXTURESETS.XML` (on, hover, pressed,
   toggled). Add a set for the new button, with its own textures, and name it in the clone. Tiberian Factions
   ships the file inside its replacement `CONFIG.MEG` at the stock size (see
   [Overriding the launcher's data](../launcher-data/overriding-launcher-data.md)). A loose copy is untried.
3. **Give it a tooltip.** Point the clone's tooltip at a new text ID in `Data/ModText.csv` (see
   [New text strings](../launcher-data/new-text-strings.md)).

The scene loads before the DLL can read any setting, so the button's place in the row is fixed. A switch that
turns the button off can hide it, but its gap stays.

## Binding its click

The HUD binds its buttons by name when the scene opens, through a bind function that takes the menu, the event,
the widget and a handler. Hook just after it binds the map button, find your clone by name in the same menu, and
bind its click event (`0x21`) to a handler of your own, called as a member function (`__thiscall`).

## Enabled and lit with the stock buttons

Each frame the HUD syncs its buttons from the DLL's `CNCSidebarStruct`: Repair from `RepairBtnEnabled`, Sell
from `SellBtnEnabled`. Hook the sync after Sell's and set your button the same way. A button that acts on the
player's buildings should follow `SellBtnEnabled`, so it greys out with Repair and Sell when the player has no
buildings. Show the cloned disabled quad while the button is disabled, and set the button's toggled state to light
it while its mode is on. Set the enabled state only when it changes: the sync runs every frame.

## Aiming at the map from the button

The handler can open the launcher's superweapon targeting, so the next click on the map reaches the DLL with a
cell, as a superweapon's would. Call the function that opens the targeting cursor with an entry of the cameo's
shape (name, type, ID, superweapon type; see
[Launcher key commands and superweapon clicks](launcher-key-commands-and-clicks.md)). Use a superweapon ID your
DLL never grants, so no cameo shows, and handle its place request in the DLL. The input mode reads 4 while the
button aims. Clicking the button while it aims should put the aim away, with the launcher's cancel function.

**Keeping the aim up.** After the map click sends its order, the launcher calls its cancel function, so each
click needs the button again. Two calls do it, one per click path. Point both at a function of your own that
cancels for every other aim and skips the cancel for your button's. The aim then lasts until a right click or the
button. The cursor that shows while it aims is chosen in code too: see
[Cursors of your own](cursors-of-your-own.md).

## The power meter's scale

The power meter fills each bar against a fixed 1,500: green to the power made, yellow to the power used (capped
at the power made), red to the power used. So a base making 3,000 shows a full bar with no headroom left to read.
The meter's update multiplies by a stored 1/1,500 and clamps at 1.0. Replace that one load with a jump to a cave
that loads 1/max(power made, power used, 1) instead. The full bar is then the power made, and in low power it is
the power used, so the shortfall shows red above the yellow.

## Addresses in this client

| What | Address | Bytes there on disk |
|---|---|---|
| HUD bind, after the map button's (hook site) | `0x7409E8` | `6A 0B 68 50 22 C2 01` |
| Bind an event to a widget | `0x738370` | |
| HUD button sync, after Sell's (hook site) | `0x74479F` | `83 BF C4 00 00 00 00` |
| The DLL's sidebar struct, in the sync | `[ebp-0xD4]` | `+0x44` Repair, `+0x45` Sell enabled |
| Set a button's toggled state | `0xF80920` | |
| The input list, and the current input's index | `0x5EB100`, `0x1F827E0` | |
| Open the targeting cursor | `0x1689200` | `55 8B EC 83 EC 08 56` |
| Cancel the aim | `0x168A0D0` | |
| The two calls that end an aim after its order | `0x168AE9D`, `0x168BB7E` | `E8` to `0x168A0D0` |
| The input mode | `0x20F1C90` | 0 idle, 1 placing a building, 4 aiming |
| The meter's scale load (patch site) | `0x6FF360` | `F3 0F 10 0D BC E5 C1 01` |
| The stored 1/1,500, and the 1.0 clamp | `0x1C1E5BC`, `0x1C01F54` | |
| The meter's player, power made, power used | `edi`, `ebx`, `[edi+0x4C]` | |

Widgets are enabled through their vtable's `+0x6C`. The input mode takes 2, 3 and 5 too, set in nearby functions;
what those modes are hasn't been checked.

## Traps

- **Install it in every launcher.** Patch at the DLL's start-up load inside ClientG, so a LAN joiner's HUD has the
  button too.
- **The handler runs in the launcher, not the simulation.** Read nothing of the simulation's state there: in a LAN
  game it lives in another process. The aim's map click is what reaches the DLL.
- **Rebind on every scene.** The HUD rebinds its buttons each time the scene opens, so find the widget again in the
  bind hook every time. Don't keep a widget pointer from an earlier match.

## How it was verified

- **The scene and binding:** the clone written into both loose scenes, and its click bound from the hook, in
  Tiberian Factions; every patch site's bytes read from `ClientG.exe` on disk.
- **The sync:** `+0x44` and `+0x45` line up with `RepairBtnEnabled` and `SellBtnEnabled` in EA's
  `CNCSidebarStruct` (`DLLInterface.h`). In play the button greyed out with Repair and Sell with no buildings
  left, and lit again with the first.
- **The aim:** both calls to the cancel function after an order's send disassembled for this page. In play the
  aim stayed up across several buildings and went away on a right click and on the button.
- **The input mode:** every immediate write to `0x20F1C90` listed from `ClientG.exe` on disk; 1 is placing, seen
  in play as range rings following a building's ghost while it was placed.
- **The meter:** the update's reads of the power made and used, the 1/1,500 constant and the 1.0 clamp
  disassembled for this page. In play the bar filled to the share in use, and showed red in low power.
- On Linux under Proton, in skirmish.

> [!TIP]
> **In Tiberian Factions**
>
> A Power button sits between Sell and the map on every faction's sidebar: click it, then click your buildings
> one after another to power them down or up, as in Tiberian Sun. The power meter's switch on TF's settings page
> makes the full bar the power made. On a development branch (built, not yet in a release).
