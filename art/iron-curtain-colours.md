---
title: The Iron Curtain in another colour
description: "How a Red Alert mod shows the Iron Curtain in blue, green, gold, purple or any colour in HD, with the launcher's own effect doing the shading. The launcher tints IsIronCurtain objects a fixed red, then applies the house colour. So the DLL leaves the flag on, draws the sprite a second time as a house nobody plays (override_owner in CC_Draw_Shape), and that house's entry in a loose CNCRATEAMCOLORS.XML turns the red into the new colour. Includes the code, a colour table, the limits and what each mistake looks like."
tags: [art, iron-curtain, superweapons, team-colours, dll, launcher, hd]
holds_for: Steam build 21590013
status: verified
unproven: [ships and aircraft, campaign missions, LAN, Tiberian Dawn, the code built from EA's own source rather than Vanilla Conquer]
---

> [!NOTE]
> EA has not endorsed and does not support this product.

# The Iron Curtain in another colour

**Holds for:** C&C Remastered Collection, Steam build 21590013. EA has stopped patching the game and archived the
source in January 2025, so this should hold.

**HD graphics only.** For classic, see [Classic graphics](#classic-graphics) below.

## When you need this

When your mod has an Iron Curtain, a force shield or a similar effect that should be any colour but red. It needs a
DLL mod. If red suits you, setting `IsIronCurtain` is all you need.

![Four Mammoth Tanks and an APC: normal, red, blue and green](img/iron-curtain-colours.jpg)

*In EA's client: a normal Mammoth Tank, the stock Iron Curtain, a normal APC, then the same effect in blue and green.*

## How the red works

In HD the DLL never sends a colour. It sends one yes/no, `CNCObjectStruct::IsIronCurtain`, and the launcher does the
rest:

1. It keeps only the red in the picture. Painted panels, which are green in the art, go dark. Bare metal stays bright.
   That's what gives the effect its look.
2. It then applies the house colour. Stock houses recolour only green, and there's none left, so the red stays.

No data file sets that red. `DisplayClass::FadingRed`, which the DLL's own draw code picks for the effect, colours
classic graphics only.

**The way in is the second step.** A house colour that acts on red instead of green turns the finished effect blue,
green or anything else, with the launcher's shading kept. House colours are
[data your mod can replace](../launcher-data/overriding-launcher-data.md#example-team-colours).

So: leave the flag on, and draw the sprite a second time, exactly on top, as a house nobody plays. No new art is needed.

## What you need

- A Red Alert DLL mod built from EA's released source or Vanilla Conquer. The code below is laid out for EA's source.
  Vanilla Conquer has the same functions, in files with lower-case names.
- The stock `CNCRATEAMCOLORS.XML`, from `DATA\XML\` in the game's `Data\CONFIG.MEG` (see
  [MEG and MIX archives](../formats/meg-and-mix-archives.md)).
- One spare house for each colour.

## Step 1: pick a spare house

- **`JP`** (`HOUSE_JP`, the Special house) is the first choice, unless your mod already uses it, for example for
  [grey neutral buildings](hd-tilesets-and-zips.md).
- **The countries, `GOOD` and `BAD`** are spare in skirmish and multiplayer, where players are `MULTI1` to `MULTI8`.
  Campaign missions do use them.
- **Not `NEUTRAL`:** the launcher never recolours it.

## Step 2: change the DLL

**1. Say which colour goes on what.** Add this to `TECHNO.CPP`, above `TechnoClass::Techno_Draw_Object`. Here vehicles
get blue and everything else keeps the red:

```cpp
// The house whose colour covers this object while the Iron Curtain is on it. HOUSE_NONE keeps the stock red.
static HousesType Curtain_Colour_House(TechnoClass const * techno)
{
	if (techno->IronCurtainCountDown > 0 && techno->What_Am_I() == RTTI_UNIT) {
		return(HOUSE_JP);
	}
	return(HOUSE_NONE);
}
```

To choose by unit type, side or superweapon, return a different house for each.

**2. Draw the second copy.** In `TechnoClass::Techno_Draw_Object`, add this as the last thing inside the
`if (shapefile != NULL)` braces. In EA's source that's just after the `#endif` that ends the `switch (visual)` block. In
Vanilla Conquer it's after the whole `if (What_Am_I() != RTTI_VESSEL)` and `else` block:

```cpp
		HousesType colour = (window == WINDOW_VIRTUAL) ? Curtain_Colour_House(this) : HOUSE_NONE;
		if (colour != HOUSE_NONE && visual == VISUAL_NORMAL) {
			CC_Draw_Shape(this, (char const *)NULL, shapefile, shapenum, x, y, window, SHAPE_CENTER|SHAPE_WIN_REL|SHAPE_FADING|SHAPE_GHOST, remap, shadow, rotation, scale, colour);
		}
```

The last argument is `override_owner`. EA uses it to draw a captured flag in its own team's colour. `WINDOW_VIRTUAL` is
the draw that goes to the launcher, so classic graphics are left alone. A body and its turret both go through this
function, so both are covered.

**Leave `IsIronCurtain` as it is.** The second copy carries the flag too, and that's what makes the launcher shade it.

## Step 3: give the house its colour

Put the stock `CNCRATEAMCOLORS.XML` in your mod at `Data/XML/CNCRATEAMCOLORS.XML`. Keep the whole file, because it
replaces the game's. Then replace the spare house's entry with this one:

```xml
	<TeamColorTypeClass Name="JP">
		<LowerBounds><R>1</R><G>0</G><B>0</B></LowerBounds>
		<UpperBounds><R>1</R><G>0</G><B>0.02</B></UpperBounds>
		<Fudge>-0.4985</Fudge>
		<HSVShift><X>0.667</X><Y>0</Y><Z>0</Z></HSVShift>
		<InputLevels><X>0</X><Y>1</Y><Z>1</Z></InputLevels>
		<OutputLevels><X>0</X><Y>1</Y></OutputLevels>
		<OverallInputLevels><X>0</X><Y>1</Y><Z>1</Z></OverallInputLevels>
		<OverallOutputLevels><X>0</X><Y>1</Y></OverallOutputLevels>
		<RadarMapColor><R>0.160</R><G>0.339</G><B>0.800</B></RadarMapColor>
	</TeamColorTypeClass>
```

**`X` in `HSVShift` picks the colour,** from 0 to 1 round the colour wheel. All four of these were seen in play:

| Colour | `X` |
|---|---|
| Green | 0.333 |
| Blue | 0.667 |
| Purple | 0.78 |
| Gold | 0.13 |

The bounds pick out red, and the levels pass the launcher's shading through unchanged.

![A purple construction yard and a gold rifleman](img/iron-curtain-gold-purple.jpg)

*Buildings and infantry work too: purple on a construction yard, gold on a rifleman.*

## Step 4: check it

Start a skirmish in HD, put the effect on a vehicle, and compare it with the stock red.

| What you see | What's wrong |
|---|---|
| The red's own pattern of light and dark, in your colour | Nothing. It works. |
| Flat, bright colour all over, like a house colour | `IsIronCurtain` is off, so your colour is painting the plain picture. |
| Stock red | The second copy isn't drawn, the shape number is 128 or more, or the launcher isn't using your XML. |
| The right colour, but the pointer says "Enemy Vehicle" | The object's own `Owner` was changed. Change it on the second copy only, with `override_owner`. |

## Limits

- **Shape numbers 0 to 127 only.** The launcher draws nothing for a
  [second draw](how-the-launcher-draws-sprites.md#rules) from 128 up. A vehicle's 32 body and 32 turret shapes fit.
  Infantry standing and walking fit too, but any of their later shapes would show stock red.
- **The shadow is a little darker.** It's part of the sprite, so it's drawn twice.
- **A building showed thin red edges while it unfolded,** and none once it stood.
- **It doesn't pulse,** because the stock effect doesn't: ten seconds of the red tank showed no change.
- **Ships' turrets and the war factory's door** are drawn by `Techno_Draw_Object_Virtual`, so add the same block there,
  with `shape_name` instead of `(char const *)NULL`. **Unproven:** ships and aircraft haven't been tried.

## Replacing the shader

The launcher also reads a mod's own copies of its shaders, loose under `Data/ART/SHADERSHDR/DX11/ENGINE/`. With the
stock `PRIM_UI_CNC_OPAQUE_LOD_0.PGSO` and `PRIM_UI_CNC_TRANSPARENT_LOD_0.PGSO` put in place of the two
`PRIM_UI_CNC_COLORIZE_...` files, every unit lost its house colour and showed the art's raw green. Taking them out put
it back.

So a mod could write a new effect of its own, such as a pulse. **Unproven:** nobody has yet written a new shader and
run it. You don't need this for a colour change.

## Classic graphics

The DLL draws classic graphics itself, so there the colour is yours to change. `DisplayClass::Init_Theater`
(`DISPLAY.CPP`) builds the red table with `Build_Fading_Table(GamePalette.Get_Data(), FadingRed, RED, 140)`. Build your
own the same way with another palette colour, and use it for `remap` where `Techno_Draw_Object` picks `FadingRed`.

## Tiberian Dawn

**Unproven.** Its `CC_Draw_Shape` ends in the same `override_owner` argument, and its colours are in
`CNCTDTEAMCOLORS.XML`, but its DLL never sets `IsIronCurtain`.

## How it was verified

- **In play, in EA's client:** a Red Alert DLL built from Vanilla Conquer, with the second draw above. Four Mammoth
  Tanks side by side in a skirmish: normal, stock red, blue and green, standing, turning, driving and selected. Then
  gold infantry and a purple construction yard.
- **The mistakes in the table:** the flat colour and "Enemy Vehicle" were both seen in earlier versions of the test.
- **The shaders:** the swap above, in the same skirmish.
- **The flag and the second draw:** EA's `DLLInterface.cpp`, `CONQUER.CPP`, `UNIT.CPP` and `TECHNO.CPP`.

**Credit:** NightFalcon101, author of Falcon's Nuclear Warfare, raised the question and found that changing the fading
tables recolours classic graphics only.

> [!TIP]
> **In Tiberian Factions**
>
> TF keeps the stock red for its Iron Curtain. It uses the spare `JP` house for another job: a grey for neutral
> buildings, which the launcher would otherwise leave in raw house green.
