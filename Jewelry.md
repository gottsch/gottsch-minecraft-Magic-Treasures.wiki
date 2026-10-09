# Jewelry

![Jewelry](images/curseforge/jewelry.png)

Jewelry is the heart of Magic Treasures. Each piece holds its own mana and casts the spells it's imbued with while you wear it.

## Types

- **Rings**
- **Necklaces**
- **Bracelets**

Belts have a Curios slot but no belts are available yet.

## Wearing jewelry

- **Without Curios:** jewelry casts while it's in your **hotbar** (including the slot in your hand). Only the **first 4** jewelry items in your hotbar count; other items in the hotbar don't take up those 4 places. Jewelry in your offhand or main inventory doesn't cast.
- **With [Curios](https://www.curseforge.com/minecraft/mc-mods/curios):** jewelry casts from the matching Curios slot: 1 ring, 1 necklace, 1 bracelet and 1 belt slot. When Curios is installed, hotbar jewelry no longer casts. Modpacks can add more ring slots (see [Modpacks and Datapacks](Modpacks-and-Datapacks#curios-slots)).

## Reading the tooltip

Hold **Shift** over a piece of jewelry to see:

| Line | Meaning |
|---|---|
| **Durability** [current/max] | Casts left before it breaks. **-Infinite-** means it never wears out. |
| **Repairs** | How many more times it can be repaired. |
| **Mana** [current/max] | Mana left for casting. |
| **Recharges** | How many more times it can be recharged. |
| **Spell Max. Level** | The highest level spell scroll it accepts. |
| **Stone** | The gem set in it, if any. |
| **Spells** | Its spells and what they do. A **+** after a name means the spell stacks with the same spell on other jewelry. |
| C / E / Fq / Cd / R | Its spell modifiers: mana **C**ost, **E**ffect, **F**re**q**uency, **C**oo**ld**own and **R**ange. |

## Mana

Every spell cast takes mana from the jewelry it's on (see [Spells](Spells) for each spell's cost).

- Mana **does not refill on its own.** When it runs out, that jewelry stops casting.
- **Recharge** it at an anvil to refill it completely. See [Anvil](Anvil#recharge).
- Setting a gem adds mana, and bigger jewelry holds more. See [Jewelry Stats](Jewelry-Stats).

## Durability

Every cast also uses **1 durability**.

- **When durability reaches 0, the jewelry breaks and is destroyed**, along with its gem and spells.
- **Repair** it at an anvil to restore full durability. See [Anvil](Anvil#repair).
- Some [named jewelry](Named-Jewelry) has infinite durability.

## Materials and sizes

What a piece is made of and how big it is sets its stats.

- **Materials:** Wood, Iron, Copper, Silver, Gold and Bone, plus Blood, Shadow and Atium on special pieces. Better materials hold more spell levels and give spell bonuses: gold casts cheaper, bone hits harder, iron makes buffs last longer.
- **Sizes:** Regular, Great and Lord's. Each size up gives more durability, mana and repairs, and +1 spell max level.
- **Gems** add mana and recharges, and higher-tier gems improve spells.

All the numbers are on [Jewelry Stats](Jewelry-Stats).

## Spells

Jewelry made at a crafting table starts empty. Add a spell with a spell scroll at an anvil (see [Anvil](Anvil#add-a-spell)). Jewelry found as loot may already have one, and [named jewelry](Named-Jewelry) comes with its own.

- Spells cast **automatically**. You don't press anything.
- When you wear several pieces, spells with a higher priority (shields and resistances) cast before others.
- A spell without a **+** only casts once at a time, even if several pieces you're wearing have it.
