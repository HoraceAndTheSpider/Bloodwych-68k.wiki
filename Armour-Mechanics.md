# Armour Mechanics

Armour is represented by several related object groups rather than by one
single armour value. Body armour, gloves, and shields each have their own
equipment rules and can contribute differently to a champion's protection.

## Confirmed rules

* Armour effectiveness follows the order of the armour entries in the object
  table. Higher-ranked armour is not merely a different picture; it can change
  the protection applied when it is worn.
* Large shields cannot be worn by Wizards or Cutpurses. Warriors and
  Adventurers are the professions able to use them.
* The Chaos gloves have no normal armour effect. They do, however, have a
  special interaction with the Ace of Swords and allow it to be wielded
  effectively.
* The game can be made to accept invalid armour combinations if its equipment
  checks are bypassed or altered. The renderer and the equipment rules should
  therefore be treated separately: displaying a worn item does not prove that
  the original game permits the combination.

## Supporting data

The following extracted resources describe parts of the armour system:

* `data/characters-armour-material.palette` — colour/material selections used
  when rendering worn character components.
* `data/Character_WornArmour_RenderOverrides.lookup` — per-character or
  per-equipment rendering overrides used when assembling the visible body.
* `data/Shield_ArmourBonuses.lookup` — the shield protection values used by
  the combat/equipment data.

These are parallel data tables. The object definitions still determine which
object code represents each armour, glove, or shield, while the tables above
provide rendering or protection information for the selected equipment.

## Open points

The exact numerical calculation for body-armour ranking, the complete glove
special-case rules, and the interaction between shield protection and other
combat modifiers still require confirmation against every relevant routine.
Until that work is complete, the extracted tables should be treated as
authoritative source data but not as a complete editable armour model.
