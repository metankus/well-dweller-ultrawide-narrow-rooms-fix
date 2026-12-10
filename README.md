# Well Dweller Ultrawide Narrow Rooms Fix

[![Download](https://img.shields.io/github/v/release/metankus/well-dweller-ultrawide-narrow-rooms-fix?label=download&style=flat-square)](https://github.com/metankus/well-dweller-ultrawide-narrow-rooms-fix/releases/latest) [![Downloads](https://img.shields.io/github/downloads/metankus/well-dweller-ultrawide-narrow-rooms-fix/total?style=flat-square)](https://github.com/metankus/well-dweller-ultrawide-narrow-rooms-fix/releases)

An add-on for the **Well Dweller ultrawide fix** (SUWSF). On 21:9 screens that fix has two problems in rooms narrower than the view: the camera stays put while you climb in vertical time trials, and campfire / dialogue scenes are pushed to one side. This add-on fixes both; the picture stays as wide as the ultrawide fix makes it.

**[Download the latest version](https://github.com/metankus/well-dweller-ultrawide-narrow-rooms-fix/releases/latest)** (the `.zip` under Assets) and extract it into the game folder. Details below.

## What it fixes

An add-on for the "Well Dweller Ultrawide" fix (SUWSF: `version.dll` + `SUWSF.asi`).
It does not replace that fix; it repairs two problems it has in rooms that are
narrower than the ultrawide view:

- **Vertical time trials** (climbing challenges): the camera no longer stays put
  while you climb; it follows you up as in the original game.
- **Campfire / dialogue scenes** (2560 px wide rooms): the scene is centred again
  instead of being pushed to one side, and speech bubbles sit over the speaker.

How it works: the game's camera decides "one-screen room or not" with the game's
own 2560 width again, and when the view is wider than the room the camera is
centred on the room (the original clamp pushed it to the room's right edge).
The picture stays exactly as wide as the ultrawide fix makes it.

## Installation

Copy `WellDwellerNarrowRooms.asi` and `WellDwellerNarrowRooms.ini` into the game
folder, next to `SUWSF.asi` (the ultrawide fix must be installed).

## Configuration (WellDwellerNarrowRooms.ini)

```
[Settings]
Enabled=1    1 = on, 0 = off (plain ultrawide fix behaviour)
Log=1        1 = write WellDwellerNarrowRooms.log next to the ini

[Debug]
Debug=0      1 = test keys (numpad: room jumps, Numpad0 = toggle). Leave at 0.
```

## Uninstall

Delete `WellDwellerNarrowRooms.asi` and `WellDwellerNarrowRooms.ini`
(and `WellDwellerNarrowRooms.log` if present), or set `Enabled=0` in the ini.

## Compatibility

Steam build 25633433 of Well Dweller with the SUWSF ultrawide fix. If the game
or the fix changes, the add-on checks the code it patches and does nothing
when it does not match (see `WellDwellerNarrowRooms.log`). Saves are never
touched.

## Building

Run `build.bat` (Visual Studio 2022 Build Tools, C++ x64); the result is
`build\WellDwellerNarrowRooms.asi`.

## More mods

Other ultrawide fixes and mods: [metankus/Mods](https://github.com/metankus/Mods).
