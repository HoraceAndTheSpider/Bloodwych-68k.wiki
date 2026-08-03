The intention of this section is to provide a reference for all the information known about the Bloodwych data structure.

I have attempted to compile as much knowledge about how the game binary can be modified and where possible show where this data is  shared within save games. It is my hope, that with this, more life can be breathed into the game and I have the goal of hopefully one day creating a completely new set of dungeons for Bloodwych.


This research has all been done using the Amiga version of the game, although where known, reference will be made to where data is shared between other 16-bit versions (PC and Atari) , and is in no way complete.

Where reference to memory locations is given, ($EAD4) will represent a memory location, which (unless stated) is the location in the memory of an Amiga 500 512k with kickstart 1.3 booting from the Bloodwych_103.ipf or Bloodwych_1927.ipf SPS release. It should be stated which is used.  BloodwychDataDisksVol.1 _43 is used for the Extended Levels.

A location given as [$656] refers to the location of the data within the Bloodwych binary itself, found in the 'c/' folder of the original disk.

A location given as [name] will denote a label used within the 'RELABELLED' source code from this project.

Bloodwych is referred to as BW for short-hand, and The Extended Levels Volume 1 is referred to as BEXT .

The game binaries are included [in this archive](https://github.com/HoraceAndTheSpider/Bloodwych-68k/tree/master/bin)

The resource is broken down into the following sections;

[**Map-Data Structure**](https://github.com/HoraceAndTheSpider/Bloodwych-68k/wiki/Map-Data-Structure)
* [Map-Location Data - (0) Spaces](https://github.com/HoraceAndTheSpider/Bloodwych-68k/wiki/Map-Location-Data---(0)-Spaces)
* [Map-Location Data - (1) Stone Walls](https://github.com/HoraceAndTheSpider/Bloodwych-68k/wiki/Map-Location-Data---(1)-Stone-Walls)
* [Map-Location Data - (2) Wooden Walls](https://github.com/HoraceAndTheSpider/Bloodwych-68k/wiki/Map-Location-Data---(2)-Wooden-Walls)
* [Map-Location Data - (3) Misc.](https://github.com/HoraceAndTheSpider/Bloodwych-68k/wiki/Map-Location-Data-(3)-Misc)
* [Map-Location Data - (4) Stairs](https://github.com/HoraceAndTheSpider/Bloodwych-68k/wiki/Map-Location-Data-(4)-Stairs)
* [Map-Location Data - (5) Metal Doors](https://github.com/HoraceAndTheSpider/Bloodwych-68k/wiki/Map-Location-Data-(5)-Metal-Doors)
* [Map-Location Data - (6) Pads, Triggers & Holes](https://github.com/HoraceAndTheSpider/Bloodwych-68k/wiki/Map-Location-Data-(6)-Pads,-Triggers-&-Holes)
* [Map-Location Data - (7) Magic Locations](https://github.com/HoraceAndTheSpider/Bloodwych-68k/wiki/Map-Location-Data-(7)-Magic-Locations)

**Map Based Objects**
* [Map-Location Data Table]()
* [Pad / Floor Traps & Triggers]()
* [Switches](https://github.com/HoraceAndTheSpider/Bloodwych-68k/wiki/Wall-Switches)
* [Teleportation Gems](https://github.com/HoraceAndTheSpider/Bloodwych-68k/wiki/Teleportation-Gems)
* [Tower Entrance / Exit Locations](https://github.com/HoraceAndTheSpider/Bloodwych-68k/wiki/Tower-&-Dungeon-Entrances-and-Exits)
* [Wall Scrolls](https://github.com/HoraceAndTheSpider/Bloodwych-68k/wiki/Wall-Scrolls)

**Objects**
* [Object Location Data Structure](https://github.com/HoraceAndTheSpider/Bloodwych-68k/wiki/Object-Location-Data-Structure)
* [BW Object Lookup Table](https://github.com/HoraceAndTheSpider/Bloodwych-68k/wiki/Object-Lookup-Table-(Bloodwych))
* [BEXT Object Lookup Table](https://github.com/HoraceAndTheSpider/Bloodwych-68k/wiki/Object-Lookup-Table-(Extended-Levels))
* [Object Definitions](https://github.com/HoraceAndTheSpider/Bloodwych-68k/wiki/Object-Definitions)

**Combat & Magic**
* [Fighting Mechanics](https://github.com/HoraceAndTheSpider/Bloodwych-68k/wiki/Fighting-Mechanics)
* [Spell Casting Mechanics]()
* [Monster Spell List]()

**Heroes**
* [BW Champion Data Structure](https://github.com/HoraceAndTheSpider/Bloodwych-68k/wiki/Bloodwych-Champion-Data-Structure)
* [BEXT Champion Data Structure](https://github.com/HoraceAndTheSpider/Bloodwych-68k/wiki/Bloodwych-Extended-Levels-Champion-Data-Structure)
* [BW Pockets Data Structure](https://github.com/HoraceAndTheSpider/Bloodwych-68k/wiki/Bloodwych-Pockets-Data-Structure)
* [BEXT Pockets Data Structure]()

**Monsters**
* [Monster Data Structure](https://github.com/HoraceAndTheSpider/Bloodwych-68k/wiki/Monster-Data-Structure)
* [Monster Data Structure (Live)](https://github.com/HoraceAndTheSpider/Bloodwych-68k/wiki/Monster-Data-Structure-(Live))
* [Monster Lookup Table](https://github.com/HoraceAndTheSpider/Bloodwych-68k/wiki/Monster-Lookup-Table)

**Graphics**
* [Atari ST Raw Data Format](https://github.com/HoraceAndTheSpider/Bloodwych-68k/wiki/Atari-ST-Raw-Data-Format)
* [Character Definitions](https://github.com/HoraceAndTheSpider/Bloodwych-68k/wiki/Character-Definitions)
* [Colouring Monster Graphics](https://github.com/HoraceAndTheSpider/Bloodwych-68k/wiki/Colouring-Large-Monsters)

**General**
* [Menu Layout]()
* [Keyboard Reading Routines](https://github.com/HoraceAndTheSpider/Bloodwych-68k/wiki/Keyboard-Reading-Routines)
* [Keyboard Controls](https://github.com/HoraceAndTheSpider/Bloodwych-68k/wiki/Keyboard-Controls)
* [Joystick / Mouse Control]()
* [Quickstart Defaults]()
