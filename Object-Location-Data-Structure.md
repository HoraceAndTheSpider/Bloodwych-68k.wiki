The data for the on-map location of objects is stored for each tower/dungeon immediately after its map data, in a 1024-byte ($400) block. In the PC version this is contained in the tower's `.ob` file. The block begins with a two-byte count of the bytes used by the placement records.

These 1026 byte blocks, are found at the following locations;

[$0FC7C] The Keep
[$1107E] The Serpent Tower
[$12480] The Moon Tower
[$13882] The Dragon Tower
[$14C84] The Chaos Tower
[$16086] Zendik's Tower


The data for the objects is stored in such a way that there is no fixed length for each entry within the data table. This is to allow for only one entry when items are placed on top of one another in the same location.

The first two bytes of data represents the amount of data used for item-placements listed within the data table, and is then followed by the data itself.

In the case of the Keep [$FBBC] (PC: mod0.ob) this is a value of 03 3F.


This is then followed by a minimum of 5 bytes, with an additional 2 bytes added for each extra item in this location.


This can be represented as the following;

       AB CD EF GH IJ  ...  KL MN ... etc



A = The position of the items in the location (four positions for a standard floor, and two accessible levels for a shelf)

      This has one of four options;

`$0` - North-west floor corner; north-facing lower shelf; west-facing upper shelf
`$4` - North-east floor corner; east-facing lower shelf; north-facing upper shelf
`$8` - South-west floor corner; west-facing lower shelf; south-facing upper shelf
`$C` (decimal 12) - South-east floor corner; south-facing lower shelf; east-facing upper shelf

The shelf meanings are deliberately orientation-dependent. A record describes a stored corner/mini-space, not an absolute screen side. A shelf has two levels, but their pair of stored mini-spaces changes with the face on which the shelf is mounted.


BCD = The index number for the location.

       This is a map-data byte offset, rather than an independent x/y/z coordinate. The SPS 439 `CoordToMap` path calculates it from the tower floor, row and column and addresses the two-byte map cell at that offset. It is consequently equivalent to counting map cells in map order and multiplying by two: `$0000` is the first cell on the lowest floor, and the following cell is `$0002`.

EF = The number of items in the given location, minus 1.

       Where there is only one item stored in the location, this has a value of 00. Where there are two items, a value of 01 and so on. This is an important piece of information as with no "termination" byte, it is this which is used to tell us how many bytes of data will need to be read for the object data for this location.

GH - This is the object code for the first item in the location. This is a representation of the item, based on the object lookup table, which will need to be referenced in order to determine which items are in the location.

IJ - This is the number of item GH to be "stacked" at this point. Whilst this is commonly used for Coinage and Common Keys, which are usually place in multiple numbers, this can also be used to stack multiple numbers of any item, to a maximum number of 255.

KL - This is identical to GH, in those situations where EF is greater than zero. It gives the object code for the next item stored at a given location.

LM - Again, this is identical to IJ, in those situations where EF is greater than zero, and gives the number of the item represented bu KL to be stored at the location.



In order to aid the understanding of the object data structure, here is an example piece of code, from the first item stored for the Keep.

        C8 0E 00 07 01

This data would represent:
     1 item on the location (00 on EF.)
     1 (01 on IJ)  x Apple (07 on GH)  at index postion 8 0E (8 OE on B CD), in the C position (C on A.)


The next set of data in the list is:

         88 0E 00 07 01

This data would represent;
    1 item on the location.
    1 x Apple  at index position 8 0E, in the 8 position of the location.


And skipping through to the fourth piece of data we see the following;

         88 8E 02 50 01 30 01 02 05

Which represents;
    3 items on the location
    1 x Bronze Key , 1 x Dagger, 5 x Common Keys  at index position 8 8E in the 8 position of the location.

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
