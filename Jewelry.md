# Jewelry

![Jewelry](images/curseforge/jewelry.png)

Jewelry is the heart of Magic Treasures. Each piece holds its own mana and casts the spells it's imbued with while you wear it.

## Types

- **Rings**
- **Necklaces**
- **Bracelets**

Belts are worn in the Curios belt slot (without Curios, keep them in your hotbar). The only belt so far is the [Skull Belt](#skull-belt-mana-well), a mana reservoir rather than spell jewelry.

## Wearing jewelry

- **Without Curios:** jewelry casts while it's in your **hotbar** (including the slot in your hand). Only the **first 4** jewelry items in your hotbar count; other items in the hotbar don't take up those 4 places. Jewelry in your offhand or main inventory doesn't cast.
- **With [Curios](https://www.curseforge.com/minecraft/mc-mods/curios):** jewelry casts from the matching Curios slot: 1 ring, 1 necklace, 1 bracelet and 1 belt slot. When Curios is installed, hotbar jewelry no longer casts. Modpacks can add more ring slots (see [Modpacks and Datapacks](Modpacks-and-Datapacks#curios-slots)).

## Reading the tooltip

The tooltip opens with the jewelry's name and, under it, its type, gem and level: **Ring · Ruby · Lvl 4**. **Lvl** is the highest level spell scroll it accepts. Below that:

| Part | Meaning |
|---|---|
| **Mana** bar | Mana left for casting (current/max). |
| **Durability** bar | Casts left before it breaks (current/max). **∞** means it never wears out. |
| **Spells** | Each spell's name and what it does, with its numbers in boxes: duration, cooldown, mana and so on. A **stacks** box means the spell stacks with the same spell on other jewelry. |
| **Cost / Cooldown / Effect / Duration / Range** | Its spell modifiers, such as **Cost -11%**. Only the ones it has are shown. |
| **Set** | For a [set](Jewelry-Sets) piece, the set's name and how many of its pieces you're wearing. |

Hold **Shift** for details. They take the spells' place, so the tooltip still fits on the screen:

| Line | Meaning |
|---|---|
| **Material** | What it's made of. |
| **Stone** | The gem set in it, if any. |
| **Repairs** | How many more times it can be repaired (not shown if it never wears out). |
| **Recharges** | How many more times it can be recharged. |
| **Set** | Each piece of the set (lit up if you're wearing it) and each bonus (lit up when it's on). |

From 1.4.0, Magic Treasures tooltips also show the item, at double size, beside its name. Turn it off with `showTooltipIcon` in the client config (see [Modpacks and Datapacks](Modpacks-and-Datapacks#client-config)).

## Mana

Every spell cast takes mana from the jewelry it's on (see [Spells](Spells) for each spell's cost). Every cast costs at least 1 mana (from 1.4.0).

- Mana **does not refill on its own.** When it runs out, that jewelry stops casting, unless you wear a [Skull Belt](#skull-belt-mana-well) with mana left.
- **Recharge** it at an anvil to refill it completely. See [Anvil](Anvil#recharge).
- Setting a gem adds mana, and bigger jewelry holds more. See [Jewelry Stats](Jewelry-Stats).

## Skull Belt (mana well)

*Added in 1.4.0.*

The Skull Belt holds **250 mana** for your jewelry. Wear it in the Curios belt slot, hold it in either hand, or (without Curios) keep it anywhere in your hotbar.

- When a spell costs more mana than its jewelry has left, the **rest comes from the belt**. The jewelry's own mana is always used first.
- So jewelry with 0 mana keeps casting while the belt has mana.
- It has no spells, durability or gem of its own.
- **Recharge** it at an anvil like jewelry: 2 recharges, each refilling it completely (see [Anvil](Anvil#recharge)).
- Found in Rare, Epic, Legendary and Mythical chests (see [Where to Find](Where-to-Find#chest-loot)).

## Durability

Every cast also uses **1 durability**.

- **When durability reaches 0, the jewelry breaks and is destroyed**, along with its gem and spells.
- **Repair** it at an anvil to restore full durability. See [Anvil](Anvil#repair).
- Some [named jewelry](Named-Jewelry) has infinite durability.

## Materials and styles

What a piece is made of and how big it is sets its stats.

- **Materials:** Wood, Iron, Copper, Silver, Gold and Bone, plus Blood, Shadow and Atium on special pieces. Better materials hold more spell levels and give spell bonuses: gold casts cheaper, bone hits harder, iron makes buffs last longer.
- **Styles:** Regular, Great and Lord's. Each style up gives more durability, mana and repairs, and +1 spell max level.
- **Gems** add mana and recharges, and higher-tier gems improve spells.

All the numbers are on [Jewelry Stats](Jewelry-Stats).

## Spells

Jewelry made at a crafting table starts empty. Add a spell with a spell scroll at an anvil (see [Anvil](Anvil#add-a-spell)). Jewelry found as loot may already have one, and [named jewelry](Named-Jewelry) comes with its own.

- Spells cast **automatically**. You don't press anything.
- When you wear several pieces, spells with a higher priority (shields and resistances) cast before others.
- A spell without a **+** only casts once at a time, even if several pieces you're wearing have it.
- From 1.4.0, spells show when they work: glowing sparks (a violet bolt for Harm, crimson for Drain, a cyan ripple for Reflection, blue for Mana Shield and so on), and Harm and Cheat Death play a sound. Turn the sparks off with `enableSpellParticles` in the client config (see [Modpacks and Datapacks](Modpacks-and-Datapacks#client-config)).
