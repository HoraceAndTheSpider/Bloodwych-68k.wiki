The champion data block gives us lots of information regarding our live Champion information. There are 16 ($10) entries here, each of length $40.

During the recruitment of monsters during the game, unused entries may be swapped.

Bloodwyn Stats - SPS43 addresses
File Location: [$____] - Bloodwyn Stats
Memory Location: ($F586)
 


**Example Data:**
01 00 23 11 0D 0D 00 46 00 46 1F 1F 06 06 05 7F
80 00 00 00 C6 00 00 FF 00 00 FF FF 00 E9 04 00 
04 FF 00 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00

**Detail:**
Each byte of data sets out differing information for the champion, defined as follows:

-   Byte 00 = Character Level
-   Byte 01 = Character Form / Image
-   Byte 02 = Strength
-   Byte 03 = Agility
-   Byte 04 = Intelligence
-   Byte 05 = Charisma
-   Word 06/07 = Current HP
-   Word 08/09 = Max HP
-   Byte 0A = Current Vitality (max $C7)
-   Byte 0B = Max Vitality (max $C7)
-   Byte 0C = Current Spell Points (max $63)
-   Byte 0D = Max Spell Points
-   Byte 0E = Armour Level ($00 +10 to $6D -99)
-   Byte 0F = ????

-   Byte 10 = Spells Page 1 (one bit per spell)
-   Byte 11 = Spells Page 2
-   Byte 12 = Spells Page 3
-   Byte 13 = Spells Page 4
-   Byte 14 = Food Level (max C7)
-   Byte 15 = Current Worn Spell (08 = Amour etc..)
-   Byte 16 = Current Worn Hand Amour
-   Byte 17 = Number of the Spell that the player attempts to cast
-   Byte 18 = Spell power boost gained by spending additional mana
-   Byte 19 = Spell Cool Down Timer
-   Byte 1A = X position
-   Byte 17 = Y Position
-   Byte 18 = bits 4-5 (left) Floor position  |  bits 0-1 (right) direction faced
-   Byte 19 = Character speed
-   Byte 1A = Floor
-   Byte 1B = Attack cool down (counts down from 07 to 00, also used for attack sequence)
-   Byte 1C = Levelling Value (change to FF to level, 11 = level 1, 24 = level 2)
-   Byte 1D = XP to next level (Starts at 255 and then as you hit monsters this is reduced down to 00 and Byte 1C is changed to FF)
-   Byte 1E = Amount of spells to buy from the fairy
-   Byte 1F = ?


$???? (Long) - player 1 items held quantity , item
$???? (Long) - player 1 x/y coord
$???? (Word) - player 1 floor

$???? (Long) - player 2 items held quantity , item
$???? (Long) - player 2 x/y coord
$???? (Word) - player 2 floor

