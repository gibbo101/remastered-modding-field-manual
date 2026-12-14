---
title: Cursors of your own
description: New mouse cursors from ClientG's unused pointers, retextured with loose MOUSEPOINTERS.XML files; patching the launcher's choice of superweapon targeting cursor and of a unit's action cursor; and an out-of-range cursor while a player aims, though aiming never reaches the simulation.
tags: [clientg, code-patch, cursors, superweapons, launcher-data, advanced]
holds_for: Steam build 21590013
clientg_version: 1.153 (745903)
clientg_sha256: d405ed389548be51c67740bb6309de10a5f02bdfc86324a10c9ad3b663c08897
status: verified
unproven: [new pointer names added to MOUSEPOINTERS.XML, which of the two pointer tables the launcher uses at which screen size, the per-cell answer in a LAN game played over the internet]
---

> [!NOTE]
> EA has not endorsed and does not support this product.

# Cursors of your own

## When you need this

When your mod needs a cursor the game doesn't have: a targeting cursor for a new superweapon, a different one for
a stock superweapon, a cursor for a new unit action, or one that shows where a weapon can't reach. The launcher
draws every cursor and picks it in its own code, so the DLL can't name one. A new cursor that only replaces a stock
cursor's art needs the data step alone, with no code patch.

> [!WARNING]
> **Fragile: the choices below patch the launcher's code.** Read
> [Patching the launcher's code from your DLL](patching-the-launchers-code.md) first. Its rules apply to every
> write here. The cursor art itself is data, and isn't fragile.
>
> - **Verified against:** `ClientG.exe` version 1.153 (745903), 34,797,928 bytes, SHA-256
>   `d405ed389548be51c67740bb6309de10a5f02bdfc86324a10c9ad3b663c08897` (Steam build 21590013).
> - **What it depends on:** the targeting choice's bytes, the cursor update's pointer store, the frame offsets the
>   hook reads, and free bytes in the code cave.
> - **How it fails if the client changes:** check every patch site's bytes before writing, and write nothing if
>   one differs. The launcher then shows its stock cursors.
> - **Keep it in the launcher.** The cursor changes only what one player sees, so it can't desync a LAN game.

**HD mode only.** This page describes the HD renderer. See [HD-only mods](../getting-started/hd-only-mods.md).

## The art: retexture an unused pointer

The launcher's pointers are a fixed list of names, each with a number in its code. `MOUSEPOINTERS.XML` and
`MOUSEPOINTERSX2.XML` in `CONFIG.MEG` give each name its art: a base texture name, the hotspot, and the delay
between frames. The X2 table holds the double-size art. A loose copy of either under `Data/XML/` replaces the stock
one (see [Overriding the launcher's data](../launcher-data/overriding-launcher-data.md)), so ship both.

The list carries pointers named for a role-playing game, which no Red Alert or TD screen shows: `POINTER_LOOT`,
`POINTER_VENDOR`, `POINTER_NPC_DIALOG`, `POINTER_CHAT`, `POINTER_OPEN_TREASURE` and their `_INACTIVE` twins. Point
their entries at your own textures and they are yours.

- **Textures:** DDS frames under `Data/ART/TEXTURES/SRGB/`, named from the base texture name in upper case with a
  frame number: `icon_my_cursor.tga` loads `ICON_MY_CURSOR_00.DDS`, `_01` and so on. Draw the X2 set at twice the
  size, named with `_X2` before the number.
- **Hotspot:** `HotX` and `HotY`, in the texture's pixels. A targeting cursor sits on its centre.

The launcher shows a pointer by its number, so a retextured pointer appears only where the launcher's code chooses
it. The two patches below choose it.

## Choosing a superweapon's targeting cursor

While a player aims a superweapon, the launcher picks the cursor from the superweapon type the DLL reported and the
game type:
- **TD:** its nuke, air strike and Ion Cannon types get their own cursors; every other type, the plain crosshair.
- **Red Alert:** its nuke and the two Chronosphere steps get their own; every other type, the plain crosshair. A
  TD Ion Cannon in a Red Alert mod shows the crosshair.

Replace Red Alert's comparisons with a jump to a cave that calls a function of your own, passing the type, the
player and the building under the cursor, and leave through the store with the pointer number it returns. The
launcher's aiming state also holds which special is aimed (its type and ID), so the function can tell your own
superweapons apart and give each its own cursor. Return the stock choices for everything else.

## Choosing a unit action's cursor

Outside aiming, the cursor update maps the DLL's per-object action (`DAT_*`) to a pointer through a jump table
indexed by the action less one. Several actions share a pointer, and every action past `DAT_CANT_REPAIR` falls to
the plain arrow, so a new action in the DLL can't name a new cursor. Hook just before the update stores its chosen
pointer: there you can read the selected object and swap the pointer, for example the "enter transport" pointer for
a cursor of your own when the selected unit is of your type.

## A cursor that depends on the simulation: out of range

Aiming never reaches the simulation: the DLL hears nothing until the click (see
[Launcher key commands and superweapon clicks](launcher-key-commands-and-clicks.md)). So a cursor that needs the
game's state, such as whether any of the player's cannons reaches the cell, needs both sides:

1. **The launcher tells the host.** Each launcher reads its own input mode in the cursor update hook. When the
   player starts or stops aiming your superweapon, it sends that on one of EA's mod commands (see
   [Mod hotkey commands](../launcher-data/mod-hotkey-commands.md)), with a marker value no key press sends.
2. **The host answers per cell.** While that player aims, the DLL fills the player's per-cell action array
   (`CNCPlayerInfoStruct::ActionWithSelected`), which it already exports each frame, with `DAT_ATTACK` where the
   weapon reaches and `DAT_ATTACK_OUT_OF_RANGE` elsewhere.
3. **The launcher reads the cell under the cursor.** In the same hook, read the player's copy of that array at the
   cursor's cell and swap the targeting pointer for its out-of-range twin.

## Addresses in this client

| What | Address | Bytes there on disk |
|---|---|---|
| Targeting choice (TD and Red Alert) | `0x168D8B4` | |
| Red Alert's comparisons (patch site, 15 bytes) | `0x168D8C5` | `83 E8 02 74 49 83 E8 04 74 19 83 E8 06 74 0A` |
| The choice's leave: shows the pointer in `esi`, wants `ecx = [ebp-0x8]` | `0x168DA59` | |
| At the patch site | | `eax` the type, `edi` the player, `[ebp-0x10]` the building under the cursor |
| Action pointer jump table (by action less one) | `0x168DA78` | |
| The pointer store (hook site) | `0x168DA5B` | `89 B1 8C 00 00 00 B9 70 8C 0E 02` |
| In the update | | `esi` the pointer, `[ebp+0x8]` the selected object, `[ebp-0x8]` the input |
| The cell under the cursor | `[ebp-0x2C]`, `[ebp-0x28]` | map at `[ebp-0x1C]`: width `+0x54`, left `+0x5C`, top `+0x60` |
| The player's per-cell actions | player `+0xAC` | begin and end pointers |
| The aimed special's type and ID | input `+0x1C`, `+0x20` | |

The unused pointers' numbers: `POINTER_LOOT` 0x5F, `POINTER_LOOT_INACTIVE` 0x60, `POINTER_VENDOR` 0x61,
`POINTER_VENDOR_INACTIVE` 0x62, `POINTER_NPC_DIALOG` 0x65, `POINTER_NPC_DIALOG_INACTIVE` 0x66, `POINTER_CHAT` 0x67,
`POINTER_OPEN_TREASURE` 0x68, `POINTER_OPEN_TREASURE_INACTIVE` 0x69.

The stock superweapon pointers: `POINTER_PLAYER_SUPERWEAPON` 0x73 (the plain crosshair),
`POINTER_PLAYER_SUPERWEAPON_SELECT` 0x74, `POINTER_PLAYER_SUPERWEAPON_AIRSTRIKE` 0x75,
`POINTER_PLAYER_SUPERWEAPON_IONCANNON` 0x76, `POINTER_PLAYER_SUPERWEAPON_NUKE` 0x77, "enter transport" 0x78 and
`POINTER_RALLY` 0x7C. In a Red Alert match the aim shows the nuke's own pointer for the nuke, `_SELECT` for the
Chronosphere's first step, `POINTER_RALLY` for its second (where the unit goes), and the plain crosshair for every
other weapon. The air strike's and Ion Cannon's pointers show only in a TD match.

## Traps

- **The order in the XML isn't the numbering.** The numbers come from a table in `ClientG.exe`, not from the
  entries' order in `MOUSEPOINTERS.XML`. Read them from the table.
- **Install it in every launcher.** Patch at the DLL's start-up load inside ClientG, so a LAN joiner sees the
  cursors too.
- **Ask no simulation state from the launcher.** In a LAN game the simulation runs in another process. Anything the
  cursor needs from the game comes the way the out-of-range answer does.
- **Bounds-check the array.** A cursor off the map's edge gives a cell outside it: check the index against the
  array's end before reading.

## How it was verified

- **The pointers:** the names and numbers read from ClientG's pointer table; the stock XML entries read from
  `CONFIG.MEG`. Nine retextured unused pointers drew as designed in play.
- **The choice and the action table:** disassembled from `ClientG.exe` on disk for this page, the patch sites'
  bytes included. In play, each new superweapon showed its own cursor and the stock ones theirs.
- **Out of range:** in play, the cursor turned to its out-of-range twin past the last cannon's reach, and back
  inside it, in skirmish on Linux under Proton.

> [!TIP]
> **In Tiberian Factions**
>
> TF's Tiberian Sun factions aim with Tiberian Sun's own cursors, redrawn in HD: the power toggle's bolt, the EMP
> Cannon's pulse and its out-of-range twin past its 40-cell reach, the Multi-Missile, the Ion Cannon and Drop Pods,
> and a Radar Scan sweep. A Carryall over a vehicle it can lift shows Tiberian Sun's tote.
