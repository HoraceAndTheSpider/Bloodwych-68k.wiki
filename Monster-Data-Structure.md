# Monster Data Structure

In the game binary, monster information is stored in batches by tower in a packed form. At tower entry, this data is expanded into the 16-byte live records described on [Monster Data Structure (Live)](https://github.com/HoraceAndTheSpider/Bloodwych-68k/wiki/Monster-Data-Structure-%28Live%29).

## Per-tower storage

For SPS 439, six words at `$171F4` store the final zero-based monster-record
index for each tower. The tower-entry and tower-exit loops use `DBRA`, so a
non-negative word `n` expands or writes `n + 1` records; `$FFFF` means that
the tower has no records. They are followed by six `$300`-byte blocks, each
containing 128 possible six-byte slots:

```text
$17200  The Keep
$17500  The Serpent Tower
$17800  The Moon Tower
$17B00  The Dragon Tower
$17E00  The Chaos Tower
$18100  Zendik's Tower
```

`$300` is hexadecimal, or 768 decimal bytes. The final block therefore
occupies `$18100`–`$183FF` in SPS 439. The terminal-index word, rather than
the unused tail of a block, determines how many records are expanded for a
tower. For example, The Keep's `$0048` expands records `$00` through `$48`:
73 records, including the final `$66` form at floor 4, X `$0B`, Y `$0A`.

## Six-byte record

The packed records are six bytes long. The first eight records in The Keep are:

```text
04 0B 0F 00 15 FF
04 16 1A 00 16 FF
05 02 00 04 15 FF
04 0F 0F 00 2F FF
14 03 09 00 11 FF
04 06 00 01 14 FF
04 06 01 00 14 FF
04 06 03 01 14 FF
```

The bytes can be written as:

```text
AB CD EF GH IJ KL
```

### A — monster type

In Bloodwych, the high nibble identifies the broad monster type:

* `0` — normal fighting monster
* `1` — spell-casting monster
* `2` — normal fighting drone
* `3` — spell-casting drone
* `4` — arc-bolt machine

Extended Levels also uses `5` for a standing NPC.

The SPS 439 unpacker decrements the first byte before splitting it. Its high nibble becomes the live record's type byte `$0A`; its low nibble becomes the live record's zero-based floor byte `$04`. This explains the apparent one-based floor values in the packed bytes.

### B — starting floor

The low nibble of the decremented first byte is the floor on which the monster starts. The packed representation is one-based at this point in the source data; the live representation is zero-based after the decrement.

### CD and EF — starting coordinates

`CD` contains the X-coordinate and `EF` contains the Y-coordinate. If two to four monsters start as a team at the same location, the X-coordinate is left void and is stored as `$FF` for the second through fourth members. The unpacker preserves these coordinate bytes in live `$00` and `$01`; the marker also controls whether the initial map-cell occupancy mark is made.

### GH — monster level

`GH` is the monster level. It determines strength, speed, available spells, and, for non-humanoid monsters, the colour grade. In Extended Levels it also acts as a seed used when generating the monster's name.

The unpacker copies this value to both live bytes `$06` and `$07`. It derives the initial action countdown and hit points from the level and monster type. The live record can subsequently distinguish a current/status-adjusted level from the original base level.

### IJ — monster form

`IJ` selects the monster's form/look from the monster lookup data. The unpacker stores it in live byte `$0B`.

One special form is significant: in the original SPS 439 data, form `$40` is reserved for Zendik and occurs once. The unpacker puts object code `$37` (`Object_AceOfSwords`) into live byte `$0C`. Other `$40` checks provide Zendik-specific behavior, including his identity response and special standing/centre behavior. The packed record itself does not contain the object code directly. Although the form could technically be reused, the original programmers avoided doing so.

### KL — team data

Most records contain `$FF` in `KL`, meaning no team-index entry. Otherwise, the value addresses a slot in the runtime team index table:

```text
member slot = KL & $03
group index  = KL >> 2
```

The low two bits select one of four member slots. The remaining bits select the team group. The unpacker stores the live-record index at `MonsterTeamIndexTable[KL]`; for a valid team position it also stores the group index in live byte `$0D`. Later team routines use the four table slots to find the members of a group.

The table allocation contains 25 groups (100 member slots), and the live workspace contains 128 records. These are source-level capacity limits, not yet verified maximum numbers used by authored tower data. The six per-tower counts at `$171F4` should remain within the 128-record live capacity.

## Runtime expansion

At tower entry the game clears the 25-group team table and the `$800`-byte live workspace, selects the current tower's `$300`-byte packed block, and expands the number of records from that tower's count word. Each six-byte packed record therefore becomes one 16-byte live record. The live form contains fields needed during play—calculated hit points, countdown/state, carried object, and team lookup—that are not present as separate fields in the packed six-byte representation.

When the tower is exited, surviving monsters are packed back into the per-tower data. Re-entering a tower consequently reconstructs some live values from the original packed fields and can reset runtime-only statistics.

## Address note

The original disassembly contains `adrL_0186A0` inside the apparent Zendik allocation. Its only apparent reference is `move.l #adrL_0186A0,d1` in a disk-read wait loop, where the value is decremented as a timeout counter. The value `$000186A0` is therefore a timeout literal that happens to equal a data address, not evidence of another monster-data boundary. It should be represented as a timeout constant in cleaned source.
