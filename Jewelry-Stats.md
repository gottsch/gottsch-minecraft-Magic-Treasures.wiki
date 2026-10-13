# Jewelry Stats

How a piece of jewelry's stats are worked out from its **material**, **style** and **gem**. Named jewelry (see [Named Jewelry](Named-Jewelry)) sets some of these directly instead.

*From 2.0.0* these numbers are JSON in the mod, and a datapack can change them or add its own materials, gems and styles: see [Jewelry Datapacks](Jewelry-Datapacks). The tables below are the built-in values.

## Formulas

| Stat | How it's calculated |
|---|---|
| Durability (uses) | material uses × style uses multiplier |
| Max mana | (material mana + gem mana) × style mana multiplier |
| Spell max level | material max level + style bonus |
| Repairs | material repairs + style repairs |
| Recharges | gem recharges (no gem = no recharges) |
| Spell modifiers | material modifier × gem modifier |

## Materials

| Material | Uses | Mana | Repairs | Spell max level | Spell modifiers |
|---|---|---|---|---|---|
| Wood | 40 | 20 | 0 | 2 | - |
| Iron | 200 | 50 | 3 | 3 | Duration ×1.25 |
| Copper | 75 | 50 | 1 | 4 | Cooldown ×0.95 |
| Silver | 150 | 75 | 2 | 5 | Mana cost ×0.95 |
| Gold | 150 | 100 | 2 | 6 | Mana cost ×0.925, Cooldown ×0.96 |
| Bone | 200 | 50 | 0 | 7 | Mana cost ×1.05, Effect ×1.25 |
| Blood | 250 | 100 | 2 | 8 | Mana cost ×0.9 |
| Shadow | 275 | 125 | 3 | 9 | Mana cost ×1.1, Effect ×1.5 |
| Atium | 325 | 200 | 3 | 10 | Mana cost ×0.9, Effect ×1.12, Duration ×1.5, Cooldown ×0.9, Range ×1.1 |

Shadow and Atium are only used by special jewelry. For spell modifiers, below 1 is better for mana cost and cooldown (cheaper, faster); above 1 is better for effect, duration and range.

## Styles

| Style | Uses × | Mana × | Spell max level | Repairs |
|---|---|---|---|---|
| Regular | ×1 | ×1 | +0 | +0 |
| Great | ×2 | ×1.5 | +1 | +1 |
| Lord's | ×3 | ×2 | +2 | +2 |
| Fine *(from 2.0.0)* | ×1 | ×1.25 | +1 | +0 |
| Carved *(from 2.0.0)* | ×1 | ×1.25 | +1 | +0 |
| Wreathed *(from 2.0.0)* | ×1 | ×1.25 | +1 | +0 |

Fine, Carved and Wreathed are ring styles, each for one family of materials: Fine for the metals, Carved for wood and bone, and Wreathed for shadow. They exist for rings only.

## Gems

| Tier | Gems | Mana | Recharges | Spell modifiers |
|---|---|---|---|---|
| 1 | Topaz | +25 | 1 | - |
| 2 | Onyx | +50 | 1 | - |
| 3 | Diamond | +75 | 2 | Mana cost ×0.98, Cooldown ×0.98 |
| 4 | Jadeite | +100 | 2 | Mana cost ×0.96, Effect ×1.03, Cooldown ×0.96 |
| 5 | Ruby, White Pearl | +125 | 3 | Mana cost ×0.94, Effect ×1.06, Cooldown ×0.94, Range ×1.03 |
| 6 | Sapphire, Black Pearl | +150 | 4 | Mana cost ×0.92, Effect ×1.1, Cooldown ×0.92, Range ×1.06 |

Treasure2's Topaz, Onyx, Ruby, Sapphire, White Pearl and Black Pearl count as the same gems.

## All standard jewelry

Every material and style, with no gem and with each gem. Rings, necklaces and bracelets of the same material and style have the same stats.

### Wood

| Style | Gem | Uses | Mana | Max level | Repairs | Recharges |
|---|---|---|---|---|---|---|
| Regular | - | 40 | 20 | 2 | 0 | 0 |
| Regular | Topaz | 40 | 45 | 2 | 0 | 1 |
| Regular | Onyx | 40 | 70 | 2 | 0 | 1 |
| Regular | Diamond | 40 | 95 | 2 | 0 | 2 |
| Regular | Jadeite | 40 | 120 | 2 | 0 | 2 |
| Regular | Ruby | 40 | 145 | 2 | 0 | 3 |
| Regular | White Pearl | 40 | 145 | 2 | 0 | 3 |
| Regular | Sapphire | 40 | 170 | 2 | 0 | 4 |
| Regular | Black Pearl | 40 | 170 | 2 | 0 | 4 |
| Carved | - | 40 | 25 | 3 | 0 | 0 |
| Carved | Topaz | 40 | 56 | 3 | 0 | 1 |
| Carved | Onyx | 40 | 88 | 3 | 0 | 1 |
| Carved | Diamond | 40 | 119 | 3 | 0 | 2 |
| Carved | Jadeite | 40 | 150 | 3 | 0 | 2 |
| Carved | Ruby | 40 | 181 | 3 | 0 | 3 |
| Carved | White Pearl | 40 | 181 | 3 | 0 | 3 |
| Carved | Sapphire | 40 | 213 | 3 | 0 | 4 |
| Carved | Black Pearl | 40 | 213 | 3 | 0 | 4 |

### Iron

| Style | Gem | Uses | Mana | Max level | Repairs | Recharges |
|---|---|---|---|---|---|---|
| Regular | - | 200 | 50 | 3 | 3 | 0 |
| Regular | Topaz | 200 | 75 | 3 | 3 | 1 |
| Regular | Onyx | 200 | 100 | 3 | 3 | 1 |
| Regular | Diamond | 200 | 125 | 3 | 3 | 2 |
| Regular | Jadeite | 200 | 150 | 3 | 3 | 2 |
| Regular | Ruby | 200 | 175 | 3 | 3 | 3 |
| Regular | White Pearl | 200 | 175 | 3 | 3 | 3 |
| Regular | Sapphire | 200 | 200 | 3 | 3 | 4 |
| Regular | Black Pearl | 200 | 200 | 3 | 3 | 4 |
| Great | - | 400 | 75 | 4 | 4 | 0 |
| Great | Topaz | 400 | 112 | 4 | 4 | 1 |
| Great | Onyx | 400 | 150 | 4 | 4 | 1 |
| Great | Diamond | 400 | 188 | 4 | 4 | 2 |
| Great | Jadeite | 400 | 225 | 4 | 4 | 2 |
| Great | Ruby | 400 | 262 | 4 | 4 | 3 |
| Great | White Pearl | 400 | 262 | 4 | 4 | 3 |
| Great | Sapphire | 400 | 300 | 4 | 4 | 4 |
| Great | Black Pearl | 400 | 300 | 4 | 4 | 4 |
| Lord's | - | 600 | 100 | 5 | 5 | 0 |
| Lord's | Topaz | 600 | 150 | 5 | 5 | 1 |
| Lord's | Onyx | 600 | 200 | 5 | 5 | 1 |
| Lord's | Diamond | 600 | 250 | 5 | 5 | 2 |
| Lord's | Jadeite | 600 | 300 | 5 | 5 | 2 |
| Lord's | Ruby | 600 | 350 | 5 | 5 | 3 |
| Lord's | White Pearl | 600 | 350 | 5 | 5 | 3 |
| Lord's | Sapphire | 600 | 400 | 5 | 5 | 4 |
| Lord's | Black Pearl | 600 | 400 | 5 | 5 | 4 |
| Fine | - | 200 | 63 | 4 | 3 | 0 |
| Fine | Topaz | 200 | 94 | 4 | 3 | 1 |
| Fine | Onyx | 200 | 125 | 4 | 3 | 1 |
| Fine | Diamond | 200 | 156 | 4 | 3 | 2 |
| Fine | Jadeite | 200 | 188 | 4 | 3 | 2 |
| Fine | Ruby | 200 | 219 | 4 | 3 | 3 |
| Fine | White Pearl | 200 | 219 | 4 | 3 | 3 |
| Fine | Sapphire | 200 | 250 | 4 | 3 | 4 |
| Fine | Black Pearl | 200 | 250 | 4 | 3 | 4 |

### Copper

| Style | Gem | Uses | Mana | Max level | Repairs | Recharges |
|---|---|---|---|---|---|---|
| Regular | - | 75 | 50 | 4 | 1 | 0 |
| Regular | Topaz | 75 | 75 | 4 | 1 | 1 |
| Regular | Onyx | 75 | 100 | 4 | 1 | 1 |
| Regular | Diamond | 75 | 125 | 4 | 1 | 2 |
| Regular | Jadeite | 75 | 150 | 4 | 1 | 2 |
| Regular | Ruby | 75 | 175 | 4 | 1 | 3 |
| Regular | White Pearl | 75 | 175 | 4 | 1 | 3 |
| Regular | Sapphire | 75 | 200 | 4 | 1 | 4 |
| Regular | Black Pearl | 75 | 200 | 4 | 1 | 4 |
| Great | - | 150 | 75 | 5 | 2 | 0 |
| Great | Topaz | 150 | 112 | 5 | 2 | 1 |
| Great | Onyx | 150 | 150 | 5 | 2 | 1 |
| Great | Diamond | 150 | 188 | 5 | 2 | 2 |
| Great | Jadeite | 150 | 225 | 5 | 2 | 2 |
| Great | Ruby | 150 | 262 | 5 | 2 | 3 |
| Great | White Pearl | 150 | 262 | 5 | 2 | 3 |
| Great | Sapphire | 150 | 300 | 5 | 2 | 4 |
| Great | Black Pearl | 150 | 300 | 5 | 2 | 4 |
| Lord's | - | 225 | 100 | 6 | 3 | 0 |
| Lord's | Topaz | 225 | 150 | 6 | 3 | 1 |
| Lord's | Onyx | 225 | 200 | 6 | 3 | 1 |
| Lord's | Diamond | 225 | 250 | 6 | 3 | 2 |
| Lord's | Jadeite | 225 | 300 | 6 | 3 | 2 |
| Lord's | Ruby | 225 | 350 | 6 | 3 | 3 |
| Lord's | White Pearl | 225 | 350 | 6 | 3 | 3 |
| Lord's | Sapphire | 225 | 400 | 6 | 3 | 4 |
| Lord's | Black Pearl | 225 | 400 | 6 | 3 | 4 |
| Fine | - | 75 | 63 | 5 | 1 | 0 |
| Fine | Topaz | 75 | 94 | 5 | 1 | 1 |
| Fine | Onyx | 75 | 125 | 5 | 1 | 1 |
| Fine | Diamond | 75 | 156 | 5 | 1 | 2 |
| Fine | Jadeite | 75 | 188 | 5 | 1 | 2 |
| Fine | Ruby | 75 | 219 | 5 | 1 | 3 |
| Fine | White Pearl | 75 | 219 | 5 | 1 | 3 |
| Fine | Sapphire | 75 | 250 | 5 | 1 | 4 |
| Fine | Black Pearl | 75 | 250 | 5 | 1 | 4 |

### Silver

| Style | Gem | Uses | Mana | Max level | Repairs | Recharges |
|---|---|---|---|---|---|---|
| Regular | - | 150 | 75 | 5 | 2 | 0 |
| Regular | Topaz | 150 | 100 | 5 | 2 | 1 |
| Regular | Onyx | 150 | 125 | 5 | 2 | 1 |
| Regular | Diamond | 150 | 150 | 5 | 2 | 2 |
| Regular | Jadeite | 150 | 175 | 5 | 2 | 2 |
| Regular | Ruby | 150 | 200 | 5 | 2 | 3 |
| Regular | White Pearl | 150 | 200 | 5 | 2 | 3 |
| Regular | Sapphire | 150 | 225 | 5 | 2 | 4 |
| Regular | Black Pearl | 150 | 225 | 5 | 2 | 4 |
| Great | - | 300 | 112 | 6 | 3 | 0 |
| Great | Topaz | 300 | 150 | 6 | 3 | 1 |
| Great | Onyx | 300 | 188 | 6 | 3 | 1 |
| Great | Diamond | 300 | 225 | 6 | 3 | 2 |
| Great | Jadeite | 300 | 262 | 6 | 3 | 2 |
| Great | Ruby | 300 | 300 | 6 | 3 | 3 |
| Great | White Pearl | 300 | 300 | 6 | 3 | 3 |
| Great | Sapphire | 300 | 338 | 6 | 3 | 4 |
| Great | Black Pearl | 300 | 338 | 6 | 3 | 4 |
| Lord's | - | 450 | 150 | 7 | 4 | 0 |
| Lord's | Topaz | 450 | 200 | 7 | 4 | 1 |
| Lord's | Onyx | 450 | 250 | 7 | 4 | 1 |
| Lord's | Diamond | 450 | 300 | 7 | 4 | 2 |
| Lord's | Jadeite | 450 | 350 | 7 | 4 | 2 |
| Lord's | Ruby | 450 | 400 | 7 | 4 | 3 |
| Lord's | White Pearl | 450 | 400 | 7 | 4 | 3 |
| Lord's | Sapphire | 450 | 450 | 7 | 4 | 4 |
| Lord's | Black Pearl | 450 | 450 | 7 | 4 | 4 |
| Fine | - | 150 | 94 | 6 | 2 | 0 |
| Fine | Topaz | 150 | 125 | 6 | 2 | 1 |
| Fine | Onyx | 150 | 156 | 6 | 2 | 1 |
| Fine | Diamond | 150 | 188 | 6 | 2 | 2 |
| Fine | Jadeite | 150 | 219 | 6 | 2 | 2 |
| Fine | Ruby | 150 | 250 | 6 | 2 | 3 |
| Fine | White Pearl | 150 | 250 | 6 | 2 | 3 |
| Fine | Sapphire | 150 | 281 | 6 | 2 | 4 |
| Fine | Black Pearl | 150 | 281 | 6 | 2 | 4 |

### Gold

| Style | Gem | Uses | Mana | Max level | Repairs | Recharges |
|---|---|---|---|---|---|---|
| Regular | - | 150 | 100 | 6 | 2 | 0 |
| Regular | Topaz | 150 | 125 | 6 | 2 | 1 |
| Regular | Onyx | 150 | 150 | 6 | 2 | 1 |
| Regular | Diamond | 150 | 175 | 6 | 2 | 2 |
| Regular | Jadeite | 150 | 200 | 6 | 2 | 2 |
| Regular | Ruby | 150 | 225 | 6 | 2 | 3 |
| Regular | White Pearl | 150 | 225 | 6 | 2 | 3 |
| Regular | Sapphire | 150 | 250 | 6 | 2 | 4 |
| Regular | Black Pearl | 150 | 250 | 6 | 2 | 4 |
| Great | - | 300 | 150 | 7 | 3 | 0 |
| Great | Topaz | 300 | 188 | 7 | 3 | 1 |
| Great | Onyx | 300 | 225 | 7 | 3 | 1 |
| Great | Diamond | 300 | 262 | 7 | 3 | 2 |
| Great | Jadeite | 300 | 300 | 7 | 3 | 2 |
| Great | Ruby | 300 | 338 | 7 | 3 | 3 |
| Great | White Pearl | 300 | 338 | 7 | 3 | 3 |
| Great | Sapphire | 300 | 375 | 7 | 3 | 4 |
| Great | Black Pearl | 300 | 375 | 7 | 3 | 4 |
| Lord's | - | 450 | 200 | 8 | 4 | 0 |
| Lord's | Topaz | 450 | 250 | 8 | 4 | 1 |
| Lord's | Onyx | 450 | 300 | 8 | 4 | 1 |
| Lord's | Diamond | 450 | 350 | 8 | 4 | 2 |
| Lord's | Jadeite | 450 | 400 | 8 | 4 | 2 |
| Lord's | Ruby | 450 | 450 | 8 | 4 | 3 |
| Lord's | White Pearl | 450 | 450 | 8 | 4 | 3 |
| Lord's | Sapphire | 450 | 500 | 8 | 4 | 4 |
| Lord's | Black Pearl | 450 | 500 | 8 | 4 | 4 |
| Fine | - | 150 | 125 | 7 | 2 | 0 |
| Fine | Topaz | 150 | 156 | 7 | 2 | 1 |
| Fine | Onyx | 150 | 188 | 7 | 2 | 1 |
| Fine | Diamond | 150 | 219 | 7 | 2 | 2 |
| Fine | Jadeite | 150 | 250 | 7 | 2 | 2 |
| Fine | Ruby | 150 | 281 | 7 | 2 | 3 |
| Fine | White Pearl | 150 | 281 | 7 | 2 | 3 |
| Fine | Sapphire | 150 | 313 | 7 | 2 | 4 |
| Fine | Black Pearl | 150 | 313 | 7 | 2 | 4 |

### Bone

| Style | Gem | Uses | Mana | Max level | Repairs | Recharges |
|---|---|---|---|---|---|---|
| Regular | - | 200 | 50 | 7 | 0 | 0 |
| Regular | Topaz | 200 | 75 | 7 | 0 | 1 |
| Regular | Onyx | 200 | 100 | 7 | 0 | 1 |
| Regular | Diamond | 200 | 125 | 7 | 0 | 2 |
| Regular | Jadeite | 200 | 150 | 7 | 0 | 2 |
| Regular | Ruby | 200 | 175 | 7 | 0 | 3 |
| Regular | White Pearl | 200 | 175 | 7 | 0 | 3 |
| Regular | Sapphire | 200 | 200 | 7 | 0 | 4 |
| Regular | Black Pearl | 200 | 200 | 7 | 0 | 4 |
| Great | - | 400 | 75 | 8 | 1 | 0 |
| Great | Topaz | 400 | 112 | 8 | 1 | 1 |
| Great | Onyx | 400 | 150 | 8 | 1 | 1 |
| Great | Diamond | 400 | 188 | 8 | 1 | 2 |
| Great | Jadeite | 400 | 225 | 8 | 1 | 2 |
| Great | Ruby | 400 | 262 | 8 | 1 | 3 |
| Great | White Pearl | 400 | 262 | 8 | 1 | 3 |
| Great | Sapphire | 400 | 300 | 8 | 1 | 4 |
| Great | Black Pearl | 400 | 300 | 8 | 1 | 4 |
| Lord's | - | 600 | 100 | 9 | 2 | 0 |
| Lord's | Topaz | 600 | 150 | 9 | 2 | 1 |
| Lord's | Onyx | 600 | 200 | 9 | 2 | 1 |
| Lord's | Diamond | 600 | 250 | 9 | 2 | 2 |
| Lord's | Jadeite | 600 | 300 | 9 | 2 | 2 |
| Lord's | Ruby | 600 | 350 | 9 | 2 | 3 |
| Lord's | White Pearl | 600 | 350 | 9 | 2 | 3 |
| Lord's | Sapphire | 600 | 400 | 9 | 2 | 4 |
| Lord's | Black Pearl | 600 | 400 | 9 | 2 | 4 |
| Carved | - | 200 | 63 | 8 | 0 | 0 |
| Carved | Topaz | 200 | 94 | 8 | 0 | 1 |
| Carved | Onyx | 200 | 125 | 8 | 0 | 1 |
| Carved | Diamond | 200 | 156 | 8 | 0 | 2 |
| Carved | Jadeite | 200 | 188 | 8 | 0 | 2 |
| Carved | Ruby | 200 | 219 | 8 | 0 | 3 |
| Carved | White Pearl | 200 | 219 | 8 | 0 | 3 |
| Carved | Sapphire | 200 | 250 | 8 | 0 | 4 |
| Carved | Black Pearl | 200 | 250 | 8 | 0 | 4 |

Lord's style exists for rings and necklaces only; Fine and Carved for rings only. Wood jewelry only comes in Regular and Carved styles.
