At the start of each dungeon/tower the Monster data is 'unpacked' from it's original per-Tower Data as described under the section [Monster Data Structure](https://github.com/HoraceAndTheSpider/Bloodwych-68k/wiki/Monster-Data-Structure)

There are 16 digits in BW which mark the number of monsters per tower at [$16B86] [UnpackedMonsters:]

As raw data the first line can be found as:

            0D 12 12 E9 03 00 00 00 00 19 00 69 FF FF FF FF

>      Offset X Coordinate
>      Offset Y Coordinate
>      Offset Rotation / Space Occupied
>      Offset          / Action Countdown

>      Offset Floor
>      Offset 0
>      Offset (Matcbes Level Below)
>      Offset Level

>      Offset HitPoints (Word Length) 
>      n/a
>      Offset Type of Monster (Attack, Magic, Drone, Arc-Bolt)
>      Offset Monster Form

>      Offset 0
>      Offset 0
>      Offset 0
>      Offset 0

