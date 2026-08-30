# Stairs

A staircase has cell type 4: `second_byte & 7 == 4`. Occupancy flags in the same byte do not change that type.

## Detail byte

| Bits | Meaning |
|---|---|
| 0 | 0 = up one floor; 1 = down one floor |
| 1–2 | Stored facing: 0 north, 1 east, 2 south, 3 west |

The travel direction used by the SPS 439 transition is the opposite of the stored facing: `(detail_byte >> 1) XOR 2`. The source does not mask away upper detail bits before using that result; ordinary stair data should keep unused upper bits clear.

## Landing coordinates

From the **source stair cell**, the transition:

1. Chooses the adjacent floor using detail bit 0.
2. Adds the source floor's alignment and subtracts the destination floor's alignment.
3. Adds the travel direction's X and Y deltas **twice**.
4. Checks the destination cell's occupied flag.
5. Commits the new floor and coordinates, and takes the new facing from the destination cell's first byte shifted right by one.

For example, a stair at local `(5, 8)` with source alignment `(2, 3)` has world coordinate `(7, 11)`. Travelling north lands at world `(7, 9)`. If the destination alignment is `(4, 1)`, its local landing is `(3, 8)`.

For a conventional reciprocal pair, the opposite-floor stair occupies that landing cell, has the opposite up/down bit, and reverses travel direction. In shared tower coordinates, the stair cells are two cells apart along the travel direction, with one intervening cell.

## What the game actually checks

The landing check in original `adrCd006EE8` tests second-byte bit 7. If occupied, it restores the previous floor geometry and the source cell's occupied flag without committing the move.

It does **not** require a corresponding stair type or a reciprocal direction at the destination. Nonstandard stair tricks can therefore be intentional. A red alignment warning or a missing pair in an editor is useful authoring guidance, not proof that the game rejects the transition.

The facing update still reads the destination detail byte even when that destination is not a stair. Invalid coordinates or unexpected detail bits can consequently produce unintended behaviour.

The player-movement path also distinguishes attempting to traverse a stair in its permitted direction from ordinary movement around it. Surrounding walls are a design convention, not a property enforced merely by assigning cell type 4.

## Source evidence

The [original SPS 439 source](https://github.com/HoraceAndTheSpider/Bloodwych-68k/blob/master/asm/Bloodwych439.asm) implements stair-direction selection in `adrCd006DFC` and `adrCd006EA8`, floor selection in `adrCd006ED0`, coordinate rebasing/two-step movement in `adrCd006EE8`, and the accepted landing in `adrCd006F24`.

See [Map Data Structure](Map-Data-Structure) for header alignment and the movement-delta table, and [Pads, Triggers & Holes](Map-Location-Data-(6)-Pads,-Triggers-&-Holes) for vertical pit falls.
