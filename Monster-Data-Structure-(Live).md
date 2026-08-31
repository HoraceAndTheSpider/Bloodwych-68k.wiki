# Monster Data Structure (Live)

At the start of each dungeon/tower, the game expands the tower's packed monster data described on [Monster Data Structure](https://github.com/HoraceAndTheSpider/Bloodwych-68k/wiki/Monster-Data-Structure) into a live workspace. This is the form used by movement, combat, AI, trading, and rendering routines.

## Location and capacity

For SPS 439, live records begin at `$16B7E` (`UnpackedMonsters`). A word immediately before the workspace, at `$16B7C`, stores the number of unpacked records for the current tower. The workspace is cleared as 512 longwords (`$800` bytes), so it can hold 128 records of 16 bytes each. The per-tower counts in the packed data remain the authoritative number of records to unpack; 128 is the allocated workspace capacity, not a claim that every tower contains that many monsters.

The corresponding BEXT live base is `$14EE6`. The offsets below are common to the SPS 439 unpacking code; variant-specific addresses should be verified separately. The count word is a `DBRA` terminal index: a non-negative value represents that value plus one records, while `$FFFF` represents none.

## Record layout

Each record begins 16 bytes after the preceding record. A raw first record may look like:

```text
0D 12 12 E9 03 00 00 00 00 19 00 69 FF FF FF FF
```

| Offset | Name | Meaning |
| ---: | --- | --- |
| `$00` | X position | Starting or current X coordinate. |
| `$01` | Y position | Starting or current Y coordinate. |
| `$02` | Rotation/space state | Runtime orientation and/or occupied-space state; cleared during unpacking. |
| `$03` | Action countdown | Level-derived initial countdown, subsequently used by runtime behavior. |
| `$04` | Floor | Zero-based floor value after unpacking. |
| `$05` | Action/status state | Cleared during unpacking and used later for runtime flags/state. Individual bits are not fully documented yet. |
| `$06` | Current level | Initially copied from the packed level; later code can use this as the current/status-adjusted level. |
| `$07` | Base level | The packed monster level. |
| `$08`–`$09` | Hit points | Starting/current hit points as a word. The unpacker calculates the initial value from level and monster type. |
| `$0A` | Monster type | Type nibble from the packed record. |
| `$0B` | Monster form | Form/look index from the packed record. |
| `$0C` | Carried/traded object | Object code used by monster trading/drop behavior. In the original SPS 439 data, form `$40` is reserved for Zendik and is assigned `Object_AceOfSwords` (`$37`) here. |
| `$0D` | Team group index | Packed team-data group number for a monster with a valid starting position. |
| `$0E`–`$0F` | Unresolved/reserved | Not populated by the tower unpacker; their later uses still need definition. |

The original notes record seeing `$85` in byte `$06` during paralysis. That
observation is retained here, but the precise status encoding is still
unresolved; it should not be read as a confirmed level of 133.

Values shown as zero in a sample dump are therefore not all permanent meanings. Some fields are deliberately initialized and acquire runtime state later.

## How the unpacking works

The unpacking routine reads one six-byte packed record at a time:

1. The first packed byte is decremented, then split into two nibbles. The high nibble becomes live byte `$0A` (monster type); the low nibble becomes live byte `$04` (zero-based floor).
2. The next two bytes become live bytes `$00` and `$01`. A coordinate marker can suppress the initial map-cell mark; the exact marker semantics remain a separate source investigation.
3. The level byte is copied to live `$06` and `$07`. Live `$03` is derived from the level, and live `$08` is calculated using the monster-level multiplier table and a type-dependent default multiplier before adding `$19`.
4. The form byte becomes live `$0B`. In the original game data, form `$40` is reserved for Zendik and occurs once for this purpose. It causes live `$0C` to receive `$37`, the existing `Object_AceOfSwords` object code. Other `$40` checks provide Zendik-specific behavior, including his identity response and special standing/centre behavior. The form could technically be reused by another monster, but the original programmers avoided doing so.
5. The final packed byte is used to build the team index table described below.

When a tower is left, surviving live records are packed back into the tower data. Re-entering a tower can therefore reconstruct some values and reset runtime-only statistics such as hit points.

## Team groups

The unpacker clears a table at `$17390` (`MonsterTeamIndexTable`). A word at `$1738E` stores the number of groups currently used. The table has 25 four-byte groups, giving 100 member slots in this source allocation. Each table byte contains the live-record index for one member; an empty slot is represented by `$FF` in the initialized table.

For packed team-data byte `KL`:

```text
member slot = KL & $03
group index  = KL >> 2
```

The unpacker stores the live record index in `table[KL]`. For a record with a valid, non-negative starting X position it also stores `KL >> 2` in live byte `$0D` and increments the group count. Later team routines use that live group index to retrieve the four possible member slots. The source therefore has capacity for 25 team groups and 128 live records, but those are allocation limits rather than verified gameplay limits.

Packed value `$FF` means that the record has no team-data entry. The `$FF` X-coordinate convention for later members of a team is separate: it indicates that the member shares the preceding team's starting position rather than supplying a new position.

## Remaining uncertainties

The source behavior is clear for the fields populated during unpacking, but the following meanings should not yet be treated as fully settled:

* the individual bits of live byte `$05`;
* the exact distinction between current level `$06` and base level `$07` after status effects;
* the meaning of live bytes `$0E`–`$0F`;
* the complete meaning of the coordinate marker used when deciding whether to mark a map cell.
