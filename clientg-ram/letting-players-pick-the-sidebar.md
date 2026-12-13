---
title: Letting the player pick each faction's sidebar
description: The launcher copies each faction's HUD scene name from FACTIONS.XML into a string on its heap and loads the scene from that string at every match start; give each entry's name its own letter case, find the strings from your DLL and rewrite the scene in place, so any faction can play on any sidebar.
tags: [clientg, ram-patch, sidebar, factions, advanced]
holds_for: Steam build 21590013
clientg_version: 1.153 (745903)
clientg_sha256: d405ed389548be51c67740bb6309de10a5f02bdfc86324a10c9ad3b663c08897
status: verified
unproven: [a rewrite made during a match, Tiberian Dawn's own lists (only Red Alert's alternate list was tried)]
---

> [!NOTE]
> EA has not endorsed and does not support this product.

# Letting the player pick each faction's sidebar

## When you need this

When the player, not the mod, chooses which sidebar a faction plays on: a settings option that puts any faction on
any side's sidebar, or themed sidebars to swap between. If each faction always gets the same sidebar, name its scene
in `FACTIONS.XML` ([Adding a faction](../engine/adding-a-faction.md)) and skip this page: that is data.

> [!WARNING]
> **Fragile: this rewrites strings in the running launcher's heap.**
>
> - **Verified against:** `ClientG.exe` version 1.153 (745903), SHA-256
>   `d405ed389548be51c67740bb6309de10a5f02bdfc86324a10c9ad3b663c08897` (Steam build 21590013).
> - **What it depends on:** the launcher keeping each faction's scene name as a heap string it reads at every match
>   start, and looking up scene files without regard to case.
> - **How it fails if the client changes:** done as below, the search finds no tagged names, writes nothing, and
>   each faction keeps the scene `FACTIONS.XML` names.
> - **Rules:** match the whole name, terminator included. Never write a longer name. Scan only committed, private,
>   read-write memory, on a worker thread, and cache what you find. Re-read a cached address before writing to it.
> - **Keep it cosmetic.** Each launcher draws its own sidebar, so each player's choice stays their own and a LAN
>   game can't desync.

## What the launcher does

- About ten seconds after start-up, ClientG reads `FACTIONS.XML` and copies each faction entry's scene names into
  strings on its heap, one per entry and list. They keep their addresses for the session.
- Each match start loads the HUD scene named by the local player's faction's string. A string rewritten in the
  menus changes the next match's sidebar. Red Alert reads the `TopLevelGUIListAlt` names.
- Scene files are looked up without regard to case: `art/gui/TN_Tactical.bui` loads
  `Data/ART/GUI/TN_TACTICAL.BUI`.

## The method

1. **Tag each entry's name with its own letter case** in the folder part: `ART/GUI/` for one faction, `aRT/GUI/`
   for the next, and so on. Every spelling loads the same file, no stock string matches any of them, and each
   string says whose it is. Countries of the same faction can share a spelling.
2. **Make every name the same length,** so any can be written over any other. Red Alert's `RA_Tactical_UI.bui` is
   three characters longer than TD's `Tactical_UI.bui`: ship a loose copy of Red Alert's scene as
   `Data/ART/GUI/RA_TACTICAL.BUI`, and pad the shortened entries with spaces after the closing tag so `FACTIONS.XML`
   keeps its size in `CONFIG.MEG`.
3. **Find the strings** from the DLL the launcher loads
   ([Patching the launcher's code from your DLL](patching-the-launchers-code.md)): scan once the launcher has read
   the file, and remember each match's address and faction.
4. **Write the chosen scene's file name** over the part after the folder, at start-up and whenever the player
   changes the choice. If a cached address no longer holds a tagged name, scan again.

## What doesn't follow the scene

- **The radar crest.** Each scene draws its own side's logos, so a faction on another side's scene shows that
  side's crest until you re-point those logos too ([Re-pointing launcher UI art in memory](repointing-atlas-regions.md#traps)).
- **The tab icons.** The launcher builds their names in code, by game, not from the scene. Switch their prefix
  with the scene ([Rewriting launcher strings in memory](rewriting-launcher-strings.md)).

## How it was verified

On a Steam Deck under Proton, ClientG 1.153: a faction riding a Red Alert country, set to Red Alert's sidebar in the
menus, drew Red Alert's scene in the next skirmish, and an Allied country set to a Tiberian Sun scene drew that
scene. A probe logged the strings' addresses, which held from about ten seconds after start-up for the whole session.

> [!TIP]
> **In Tiberian Factions**
>
> GENERAL > SIDEBAR STYLE lets each player put any faction on Red Alert's, Tiberian Dawn's, Tiberian Sun GDI's or
> Tiberian Sun Nod's sidebar; each faction starts on its own. The crest follows the faction, the tab icons the sidebar.
>
> ![TS Nod on Red Alert's sidebar](img/ts-nod-on-ra-sidebar.jpg)
>
> Tiberian Sun Nod on Red Alert's sidebar, with its own crest in the radar slot.
