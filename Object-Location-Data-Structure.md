# Object location data

Each SPS 439 tower's map is followed immediately by a `$402`-byte object-placement resource: a two-byte used-length word plus `$400` bytes of allocated record space. The allocation size and the used record length are different quantities.

## SPS 439 resource locations

These are original-executable **file offsets**, not runtime addresses.

| Tower | Original source label | File offset | Extracted resource |
|---|---|---:|---|
| The Keep | `ObjectData_1` | `$FBBC` | `maps/mod0.obj` |
| Serpent Tower | `ObjectData_2` | `$10FBE` | `maps/serp.obj` |
| Moon Tower | `ObjectData_3` | `$123C0` | `maps/moon.obj` |
| Dragon Tower | `ObjectData_4` | `$137C2` | `maps/drag.obj` |
| Chaos Tower | `ObjectData_5` | `$14BC4` | `maps/chaos.obj` |
| Zendik's Tower | `ObjectData_6` | `$15FC6` | `maps/zendik.obj` |

The first word is the big-endian number of used **payload bytes**, excluding the length word itself. The Keep starts with `$033F`. Unused capacity follows the records; it is not another record or a terminator.

## Variable-length records

A record holds all object entries at one map cell and one mini-space:

| Record offset | Size | Meaning |
|---|---:|---|
| +0 | 2 bytes | Packed mini-space and map-cell byte offset |
| +2 | 1 byte | Number of object/quantity pairs minus one |
| +3 | 2 bytes per pair | Object code, then quantity |

For count-minus-one `n`, there are `n + 1` pairs and the record occupies `5 + 2 * n` bytes. Successive records are packed with no alignment padding. A length-aware parser must reject records that run beyond the used payload or the resource allocation.

### Packed location

The location word is:

```text
location = (mini_space << 14) | map_byte_offset
mini_space      = location >> 14
map_byte_offset = location & $3FFF
```

The offset is **14 bits**, not 12. The four familiar high-nibble values `$0/$4/$8/$C` arise when the stock map's offsets fit in the low 12 bits; the low two bits of that high nibble still belong to the offset.

The map offset addresses a byte in the cell payload after the `$38`-byte map header. It is neither a standalone cell index nor an X/Y coordinate:

```text
map_byte_offset = floor_data_offset + 2 * (y * floor_width + x)
```

Valid map-cell offsets are even. The 14-bit encoding does not by itself permit larger maps: the existing resource size and other engine bounds still apply.

### Mini-spaces

| Mini-space | Packed contribution | Floor position |
|---:|---:|---|
| 0 | `$0000` | North-west |
| 1 | `$4000` | North-east |
| 2 | `$8000` | South-west |
| 3 | `$C000` | South-east |

Shelf positions are orientation-dependent. Stored mini-space 0 is a north-facing lower shelf or west-facing upper shelf; 1 is an east-facing lower shelf or north-facing upper shelf; 2 is a west-facing lower shelf or south-facing upper shelf; 3 is a south-facing lower shelf or east-facing upper shelf. A record describes a stored mini-space, not an absolute screen side.

For example, `C8 0E 00 07 01` describes mini-space 3, map byte offset `$080E`, one pair, object code `$07`, quantity 1. The location is `$080E`, not `$C80E`.

## Runtime scanning and insertion

Original `adrCd000960` scans the used records and sets second-byte bit 6 in their map cells. These are **object-presence markers**, not trap markers. `adrCd005F5C` searches for a stack by comparing the packed location, advancing each record by `5 + 2 * count_minus_one`.

Both paths locate the object payload from the current map-cell base using `$0FCA`:

```text
object records = cell-data base + ($1000 - $38 + 2)
length word    = object records - 2
```

The insertion path at `adrCd005EAC` grows the used length by two for another object/quantity pair. The new-stack path at `adrCd005F04` grows it by five. Neither path compares the new length against a `$400` or `$402` allocation limit before writing. Editors must enforce capacity themselves.

There is no total-object-allocation operand in these scan/append paths that could simply be set to “the longest object file.” The stock `$402` size is an allocation boundary, while the routines consume the resource's used-length word.

The 16-byte table at original `adrB_005F3E` converts a player-relative drop corner into a stored mini-space. Its four facing rows are `0,1,2,3`; `1,3,0,2`; `3,2,1,0`; and `2,0,3,1`. The lookup index is `facing * 4 + relative_corner`. This is placement logic, separate from first-person object projection.

## Enlarged resources

Changing object allocation length shifts later tower resources. The assembled map-offset differences account for those shifts only while their signed-word range remains valid. The relationship between each map and its following object header must also remain correct.

An enlarged resource requires a source-build route and verification of dependent addressing, save layout and runtime capacity. It must not be patched over the next resource in an original executable. File length alone does not prove that additional live object insertions are safe.

See [Map Data Structure](Map-Data-Structure) for the map allocation and relocation constraints. The structures and routines above are verified against the [original SPS 439 disassembly](https://github.com/HoraceAndTheSpider/Bloodwych-68k/blob/master/asm/Bloodwych439.asm) and its original map/object bytes.

## SPS 439 renderer verification

The first-person renderer scans all nineteen player-relative view cells. This includes view cell 18, the player's standing square. `Draw_DungeonCellFloorObjects` then walks the four stored mini-spaces and invokes `Draw_ObjectOnFloor` for every object record linked to a visible mini-space. The current square is therefore not a special “no objects” case.

Floor-object placement is source-table driven. `GFX_ObjectsOnFloor_SubpositionRotation` converts the stored `$0/$4/$8/$C` mini-space to the viewer-relative one; the X-position, special X-position, base Y and shape-Y-adjustment tables then select the final projection. `$80` in an X-position table is the explicit hidden-position sentinel. Wide object shapes use a separate graphics bank and width selector.

Shelves are drawn by the main-wall overlay path, not as free-standing floor objects. `Draw_Main_Shelf_Overlay` checks the selected wall face's visibility before `Draw_Main_Shelf_Visible` selects and places shelf records. Consequently a shelf's contents belong to its face-on wall feature and must not be shown from a view where that face is absent or occluded.

The companion data has the following logical boundaries in SPS 439:

| Source label | Purpose | Suggested extracted resource |
|---|---|---|
| `adrB_009682` | Combined mini-space rotation, depth and Y-adjustment layout | `gfx-data/ObjectsOnFloor_Projection.layout` |
| `adrB_0097B6` | Projection widths | `gfx-data/ObjectsOnFloor_Widths.widths` |
| `adrEA0097BC` | Ordinary projected X positions | `gfx-data/ObjectsOnFloor_XPositions.positions` |
| `adrEA009808` | Shelf/special projected X positions | `gfx-data/ObjectsOnFloor_SpecialXPositions.positions` |
| `adrEA00981C` | Object-shape Y adjustments | `gfx-data/ObjectsOnFloor_YAdjustments.positions` |
