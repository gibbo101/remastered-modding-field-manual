---
title: Adding a faction
description: Red Alert's houses are a fixed enum, so a new playable side rides one of the lobby's eight country rows, either remapped to an existing house (GDI, Nod) or decoupled from its side; what that touches in the DLL and the launcher's data, and what the launcher still keys by Red Alert side.
tags: [engine, factions, houses, lobby, dll]
holds_for: Steam build 21590013
status: verified
unproven: [whether a genuinely new HousesType value could be made to work end to end; nobody has built one, new texture sets for a scene's existing tabs, cameo frame and power rail (only a new button's set is proven)]
---

> [!NOTE]
> EA has not endorsed and does not support this product.

# Adding a faction

**Holds for:** C&C Remastered Collection, Steam build 21590013. EA has stopped patching the game and archived the
source in January 2025, so this should hold.

## When you need this

When a Red Alert mod wants a new playable side in skirmish and multiplayer: its own tech tree, starting units, EVA
and lobby name, beside Allied and Soviet. It takes a custom DLL. A mod that only changes the existing sides' units,
or gives a country a stat bonus, doesn't need this page.

## Why you can't just add a house

Red Alert's sides are a compiled enum, `HousesType` (`DEFINES.H`): the eight countries (Spain, Greece, USSR,
England, Ukraine, Germany, France, Turkey), then `HOUSE_GOOD`, `HOUSE_BAD`, `HOUSE_NEUTRAL`, `HOUSE_JP`, and the
eight multiplayer houses. Side membership is a pair of bit masks: `HOUSEF_ALLIES` (the six Allied countries plus
`HOUSE_GOOD`) and `HOUSEF_SOVIET` (USSR, Ukraine and `HOUSE_BAD`). Side behaviour is tested against country
houses all through the game code, in 15 of Red Alert's source files. Then there's the launcher. Its lobby picker
lists exactly the eight countries, and the only identity it ever receives is a country house (see
[What the launcher owns](what-the-launcher-owns.md)).

No data file adds a side, and a new `HousesType` value would mean changing every one of those places, then
finding the launcher has no row, name or art for it. Instead, **a new faction rides one of the eight country
rows.**

## How a pick becomes a house

In skirmish and multiplayer, each player plays a multiplayer house (`HOUSE_MULTI1` plus their slot). The country
they picked in the lobby arrives in `CNC_Set_Multiplayer_Data` (`CNCPlayerInfoStruct::House`), and
`HouseClass::Init_Data` stores it as the house's `ActLike`. All side-specific code asks `ActLike`. So there are two
ways to turn a country row into a new faction:

1. **Remap the pick to an existing non-country house.** Red Alert already has `HOUSE_GOOD` and `HOUSE_BAD`. In
   `CNC_Set_Multiplayer_Data`, before the player list is used, rewrite the picked country: Spain becomes
   `HOUSE_GOOD`, say. Every `ActLike` test then sees GDI. Nothing in the enum changes.
2. **Decouple a country from its side.** Take one country out of `HOUSEF_ALLIES` (or `HOUSEF_SOVIET`) and give it
   a mask of its own, with one predicate (`Is_<faction>(house)`) that every faction branch asks. The row the
   player clicks *is* the house they play, so no remap is needed.

Either way, the faction's tech tree, starting units, AI and sounds are DLL work keyed on `ActLike` or the
predicate. That work is your mod's own design, and it's beyond this page.

## The launcher's data for the row

The lobby row itself is the launcher's, and it's data in `CONFIG.MEG` (see
[Overriding the launcher's data](../launcher-data/overriding-launcher-data.md)):

- **The name** is three strings per country in `MASTERTEXTFILE_<lang>.LOC`: `TEXT_FACTION_NAME_FACTION_<n>`
  (the lobby name), `TEXT_FACTION_BONUS_<COUNTRY>` (the overlay shown on hover and select) and
  `TEXT_FACTION_REDALERT_<COUNTRY>` (the in-match name). Relabel all three.
- **The entries:** `FACTIONS.XML` holds eleven `ObjectTypeClass` entries. `Faction1` is TD's GDI and `Faction2`
  TD's Nod. `Faction3` to `Faction10` are the eight countries in `HousesType` order: Spain, Greece, USSR, England,
  Ukraine, Germany, France, Turkey. The eleventh, `Faction_Funpark`, is the Jurassic bonus campaign's.
- **The emblem** is `EncyclopediaComponent` > `DefaultIcons` > `SmallIconName` in each entry, pointing at a
  preloaded player-slot icon (`UI_Multiplayer_PlayerSlot_Faction_<nn>`). GDI uses `_00` and Nod `_01`, the
  countries `_03` to `_10` in the same order, and `Faction_Funpark` reuses `_00`. There is no `_02`. Repaint those
  icons in the UI atlas.
- **The colours:** each entry's `TeamColorSettings` holds one entry per player colour (team 0 sky blue, team 1 red,
  and on, then one for outposts), each with its own `UIColor`, `ParticleColor` and `RadarIconColor`. So a
  faction's UI tint is set per team, not once for the faction.
- **The HUD scene:** each faction entry in `FACTIONS.XML` names both TD's scene (`Art/GUI/Tactical_UI.bui`, in
  `TopLevelGUIList`) and Red Alert's (`Art/GUI/RA_Tactical_UI.bui`, in `TopLevelGUIListAlt`). Red Alert reads
  the alternate list, so swapping the two in a faction's entry gives that faction TD's whole sidebar.
- **A scene of the faction's own:** the alternate list can name a new scene too. A loose `.BUI` under a new name
  (`Art/GUI/TS_Tactical.bui`, shipped as `Data/ART/GUI/TS_TACTICAL.BUI`) loads like a stock one. Start from TD's
  scene, so every widget the launcher binds by name still works, and point its quads at loose textures of your own:
  each quad names its texture. In a replacement `CONFIG.MEG`, keep the new name as long as the one it replaces, so
  `FACTIONS.XML` keeps its size. Buttons, tabs, the cameo frame and the power rail draw from texture sets that
  every scene shares (see [BUI screens](../front-end/bui-screens.md#traps)). Restyling those per faction takes
  either sets of its own, as [a new HUD button](../clientg-ram/in-match-hud-buttons.md) adds (unproven for these
  pieces), or [re-pointing their atlas regions](../clientg-ram/repointing-atlas-regions.md). To let the player
  choose a faction's sidebar instead, see
  [Letting the player pick each faction's sidebar](../clientg-ram/letting-players-pick-the-sidebar.md).

## What the launcher still keys by side

A faction riding a country is Allied or Soviet to the launcher: Spain, Greece and Germany are all Allied. So these
need the DLL or a launcher patch:

- **Side-keyed HUD art** (radar crest, waypoint and rally markers):
  [Re-pointing launcher UI art in memory](../clientg-ram/repointing-atlas-regions.md).
- **TD's HUD scene picks its logo by Red Alert side,** so a TD-scene faction on the Allied side shows TD's GDI
  eagle until it's re-pointed.
- **EVA voice lines the launcher plays itself** ("Mission accomplished", "Low power" and others) follow the side,
  not the faction.
- **Sounds and EVA the DLL sends** follow whatever name the DLL chooses, so pick them by `ActLike`:
  [TD sounds from the base game](../using-what-the-player-owns/td-sounds-from-the-base-game.md).

## Choosing the picker's rows

The launcher fills each lobby slot's faction combo box once, in `0x677C80`, and only while it is empty. For each
country it adds a row:

- the country's icon (`0x1555F00(std::string* out, int faction)`), added with the combo's add-item (`0xF9FB70`);
- a tooltip, `TEXT_FACTION_BONUS_<COUNTRY>`: a 0x18-byte object built by `0xF92BC0` and set with
  `0xFA0720(row, tooltip)`;
- the country's value, set on the combo's list at `+0x1C` with `0xF74A60(row, value)`. Values run from Spain 2 to
  Turkey 9, and Random is 42.

The slot then calls `0x677950`, which selects the row holding the slot's value. Hook that call, clear the list with
`0x675920`, and add the rows you want the same way, in any order. Build each string with the launcher's own
`std::string` calls, so that it frees them itself. Picks, AI slots and the lobby's saved settings all work by value,
so they need nothing else. The drop-down's height is `Combo_Listbox` in `BUTTONFACTIONCOMBOBOX.BUI`.

The addresses are ClientG 1.153.745903's. Check each call's first bytes before you use it, and leave the list as the
launcher built it when they differ: a different client puts this code elsewhere.

## Traps

- **`PlayerPtr` is every house in turn.** In the Remastered DLL, `HouseClass::AI` calls
  `Logic_Switch_Player_Context(this)` first, so inside it `this == PlayerPtr` is always true. Test `IsHuman`, or
  the DLL's current local player index, instead.
- **Eight rows, fixed in the data.** The picker lists the eight countries in the launcher's own order. Reordering
  `FACTIONS.XML` changes nothing, a commented-out entry leaves a blank row that still selects its country, and
  changing an entry's `CampaignType` crashes the launcher at boot (observed). So the data gives eight rows, Allied
  and Soviet included. To list fewer, or in another order, refill the list from the DLL
  ([Choosing the picker's rows](#choosing-the-pickers-rows)).
- **A decoupled country must never unlock its old side.** If a building grants the new faction's tree, give it the
  faction's own mask, never the country's bit, or the country's old side tree comes with it.
- **The launcher's preloaded icons only.** Pointing `SmallIconName` at any other atlas region crashes the launcher
  at boot (observed).

## How it was verified

- **EA's source:** the `HousesType` enum and both side masks, `CNC_Set_Multiplayer_Data` handing the picked house
  over, `HouseClass::Init_Data` setting `ActLike`, and `HouseClass::AI` switching the player context.
- **The game's files:** the stock `FACTIONS.XML` (the countries' entries, preloaded icons and both scene lists),
  and the three name strings per country in `MASTERTEXTFILE_EN-US.LOC`. The eleven entries, their icon numbers
  and their `TeamColorSettings` (ten player colours and an outpost neutral) were read from the stock file; the
  countries' order matches `HousesType` in EA's `DEFINES.H`, and Tiberian Factions' same-size `FACTIONS.XML` edit
  finds each entry's icon at that path.
- **TF** uses both routes: Spain and Greece remapped to `HOUSE_GOOD` and `HOUSE_BAD`, Germany
  decoupled into a side of its own. All of it played in skirmish and LAN, under Proton on Linux and on the Steam
  Deck.
- **Refilling the list** was played in skirmish on the Steam Deck: Allies, moved to the third row, started its match
  as Allies.
- **A scene of the faction's own:** a TF test build loading a scene under a new name for each Tiberian Sun side, TD's
  scene with three panels retextured. Both drew their own panels under Proton on Linux; on TS GDI's, building from
  the sidebar, Sell and the tabs worked.
- Observed only: the picker's fixed order and the two boot crashes.

> [!TIP]
> **In Tiberian Factions**
>
> TF plays six factions on the countries: Spain is TD's GDI and Greece TD's Nod (both remapped), Germany is
> Tiberian Sun's GDI and France Tiberian Sun's Nod (both decoupled), England stays Allied and the USSR Soviet. Its
> picker lists each once: GDI, Nod, Allies, Soviet, then Tiberian Sun's GDI and Nod while the HD pack is loaded,
> and Random. Ukraine and Turkey stay in the data, unlisted, and they're where TF's next factions go. GDI, Nod,
> TS GDI and TS Nod load TD's sidebar scene.
>
> ![The lobby faction picker](img/lobby-faction-picker.jpg)
>
> The lobby picker, one row per faction: GDI's silver coin, Nod's scorpion, the Allied and Soviet crests, TS GDI's gold coin, then random. The player's name is blanked.
