# Map data structure

In SPS 439, each of the six towers has a `$1000`-byte map resource: a `$38`-byte header followed by `$FC8` bytes of two-byte map cells. A tower's object-placement resource immediately follows its map.

## SPS 439 resource locations

These are **file offsets in the original executable**, not runtime addresses. Runtime addresses in the original disassembly are file offsets plus `$384`.

| Tower | Original source label | Map file offset | Extracted resource |
|---|---|---:|---|
| The Keep | `MapData1` | `$EBBC` | `maps/mod0.map` |
| Serpent Tower | `MapData2` | `$FFBE` | `maps/serp.map` |
| Moon Tower | `MaoData3` | `$113C0` | `maps/moon.map` |
| Dragon Tower | `MapData4` | `$127C2` | `maps/drag.map` |
| Chaos Tower | `MapData5` | `$13BC4` | `maps/chaos.map` |
| Zendik's Tower | `MapData6` | `$14FC6` | `maps/zendik.map` |

`MaoData3` is the original source spelling; its existing relabel is `MapData3`. These offsets must not be reused for another executable profile.

## Header

All words are big-endian. Floor indices are zero-based, from 0 to 7.

| Offset | Size | Meaning |
|---|---:|---|
| `$00` | 8 bytes | Width of each floor |
| `$08` | 8 bytes | Height of each floor |
| `$10` | 8 words | Floor cell-data byte offsets, relative to the payload at map + `$38` |
| `$20` | 8 bytes | Floor X alignments |
| `$28` | 8 bytes | Floor Y alignments |
| `$30` | 1 word | Legacy/bootstrap width |
| `$32` | 1 word | Legacy/bootstrap height |
| `$34` | 1 word | Legacy floor-data offset copied by the AMOS “special floor” command |
| `$36` | 1 word | Index of the top floor; a top index of 5 describes six floors |
| `$38` | `$FC8` bytes | Map-cell payload, including unused capacity |

The AMOS Layout editor restricts dimensions and alignment to its 31-cell layout space. That editor restriction is distinct from the byte-sized fields and the engine's other limits.

For local coordinates `(x, y)` on floor `f`:

```text
cell byte offset = floor_data_offset[f] + 2 * (y * width[f] + x)
cell address     = map_base + $38 + cell byte offset
```

The floor-data offsets do not include the header. Each floor occupies `2 * width * height` bytes. The stock allocation accommodates at most 2,020 cells across all floors.

### Example: The Keep

The first six floor dimensions are 12×1, 21×21, 15×15, 31×31, 19×19 and 4×5. Their payload offsets are `$0000, $0018, $038A, $054C, $0CCE, $0FA0`. They consume exactly `$FC8` bytes. The header top-floor index is 5.

The bootstrap triplet is width 21, height 21, offset `$0018`: it duplicates floor 1. This duplication does not designate an entrance or a particular player.

## Alignment and floor changes

Alignment places local cells in a shared tower coordinate space:

```text
world_x = local_x + alignment_x[f]
world_y = local_y + alignment_y[f]

new_local_x = old_local_x + alignment_x[old_floor] - alignment_x[new_floor]
new_local_y = old_local_y + alignment_y[old_floor] - alignment_y[new_floor]
```

The coordinate-rebasing routine at original `adrCd0084BA` implements these differences. Its coordinate-component operations are byte-sized; valid map design must keep destinations in range rather than relying on arithmetic wraparound.

A pit fall preserves world X/Y and decreases the floor by one. A stair transition rebases the coordinates and then adds the travel vector twice. See [Stairs](Map-Location-Data-(4)-Stairs) and [Pads, Triggers & Holes](Map-Location-Data-(6)-Pads,-Triggers-&-Holes) for the distinction between ordinary alignment conventions and checks actually enforced by the game.

## Runtime header and the “special floor”

The tower selector at original `adrCd000B68` copies **fourteen longwords of header data**, not fourteen map pointers, to the working cache at `adrEA00EE40`. It stores the resulting cell-data pointer at `adrL_00EE78`.

The copied width and height at header +`$30` and +`$32` initially occupy the active geometry words. Normal floor selection at `adrCd0084D6` / `adrCd0084DA` subsequently loads width, height and data offset from the eight-floor arrays. The active data-offset word at `adrW_00EE76` overwrites the cached copy of the header's top-floor word.

The AMOS `_EDITKEYS5` “special floor” action copies the viewed floor's width, height and offset into header +`$30`, +`$32`, and +`$34`. No direct SPS 439 instruction reader of the copied +`$34` offset was identified. The complete header is still copied, so these bytes should be preserved; absence of a discovered reader is not a reason to delete them.

This triplet is not the active player's floor and is not an entrance/exit coordinate. Each player has a separate floor word at player-record +`$58`. The action loop loads the first player's geometry and then the second player's geometry separately. The players can therefore be on different floors while sharing one working geometry cache. See [Player Location Data](Player-Location-Data).

## Map-cell words

Each cell contains a detail byte followed by a type/flags byte. The cell type is **the low three bits of the second byte**, not its whole low hexadecimal digit.

| Type | Cell |
|---:|---|
| 0 | Space |
| 1 | Stone wall |
| 2 | Wooden walls |
| 3 | Miscellaneous wall feature |
| 4 | Stairs |
| 5 | Metal door |
| 6 | Spell-fizzle tile, pit, or trigger pad; optional ceiling hole |
| 7 | Magic location |

The remaining bits have type-dependent and occupancy meanings. In the movement/object paths, second-byte bit 6 marks object presence and bit 7 is the occupied-cell flag. Preserve flags and unknown detail bits when editing.

## Allocation and relocation

Two original object-access paths use the displacement `$0FCA` from the cell-data base:

```text
$0FCA = $1000 map allocation - $38 header + $02 object-length word
```

Thus the map allocation is encoded in instructions even though those instructions do not spell it as `$1000`. Changing it requires both access paths to agree.

`LevelDataOffsets` contains six assembled **word differences from MapData1**. It should remain symbolic assembly, not an editable binary table of addresses. The selector adds a signed word displacement; the stock last-tower displacement is `$640A`. An enlarged layout must still fit that addressing mode or deliberately replace it.

The initial cell-data pointer at `adrL_00EE78` is `MapData1 + $38` (original value `$0000EF78`). Symbolic assembly of that expression preserves the stock bytes while allowing the pointer to follow relocated map data.

Larger maps or object allocations are not fixed-size binary patches. A source rebuild must also account for the 14-bit object-location byte offset, word-sized map offsets, coordinate limits, other signed/short addressing, save-data layout, and any dependent working buffers. Replacing one size constant does not establish that all these constraints have been satisfied. See [Object Location Data Structure](Object-Location-Data-Structure).

## Movement lookup

The 16 bytes at original `adrEA005794` (existing relabel `MovementOffsetTable`) contain eight signed X deltas followed by eight signed Y deltas:

| Direction index | Direction | X | Y |
|---:|---|---:|---:|
| 0 | North | 0 | -1 |
| 1 | East | 1 | 0 |
| 2 | South | 0 | 1 |
| 3 | West | -1 | 0 |
| 4 | North-east | 1 | -1 |
| 5 | South-east | 1 | 1 |
| 6 | South-west | -1 | 1 |
| 7 | North-west | -1 | -1 |

The coordinate-step and stair routines use the cardinal entries. Stair travel applies the chosen X and Y delta twice.

## Source evidence

The SPS 439 definitions above are grounded in the [original disassembly](https://github.com/HoraceAndTheSpider/Bloodwych-68k/blob/master/asm/Bloodwych439.asm): tower/header selection at `adrCd000B68`, coordinate conversion and floor selection at `CoordToMap` and `adrCd0084BA`–`adrCd00850C`, stairs at `adrCd006ED0`–`adrCd006F38`, pits at `adrCd004CB2`, and object access at `adrCd000960` and `adrCd005F5C`. The AMOS source documents the original Layout controls but does not override the game instruction behaviour.
