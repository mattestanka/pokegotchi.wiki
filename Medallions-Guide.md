# Medallions Guide

**Medallions** are roguelike run modifiers drafted during every expedition. They last for the duration of that expedition and let you shape wildly different team builds — from hyper-fast signature glass cannons to unbreakable boss tanks or high-stakes XP/Coin farming runs!

| Medallion Draft | Checkpoint Active Medallions |
| :---: | :---: |
| ![Medallion Draft](https://raw.githubusercontent.com/mattestanka/pokegotchi/main/docs/screenshots/medallion-draft.png) | ![Checkpoint with Active Medallions](https://raw.githubusercontent.com/mattestanka/pokegotchi/main/docs/screenshots/checkpoint-medallions.png) |

*At any checkpoint, tap any active medallion icon below your squad to inspect its exact effects.*

---

## How Drafting Works

- **When You Draft:**
  1. **Opening Draft:** Right at the start of every expedition.
  2. **Miniboss Drafts:** After defeating each Miniboss (1 on Grove Trail Normal; 2 on all other trails & Veteran).
  3. **Trail Shrines:** Optional Crossroads detour (-20% current HP across standing allies, skips 1 regular fight) for an extra draft!
- **Draft Rerolls:** You start each expedition with **2 Rerolls** (can increase up to 5 via certain Curses or *Chaos Dice*). Rerolling avoids showing the previous 3 options again.
- **Draft Slot Guarantees:**
  - **Opening & Miniboss Drafts:** Always guarantee **1 Blessing**, **1 Trade-Off**, and **1 flexible wild/curse/blessing spin**.
  - **Trail Shrines:** Never trap you in 3 Curses — always guarantee **1 Blessing** (or **Purify Bell** if cursed), **1 Trade-Off**, and **1 high-stakes pick**.
- **Smart Filtering:**
  - *Unity Knot*, *Team Ward*, and *Last Stand* only appear when your squad has **2 or more Pokémon**.
  - *Chaos Dice* only appears once you already own at least 1 Medallion.
  - *Purify Bell* only appears if you currently have at least **1 active Curse** (with a boosted 35% chance on normal drafts and 45% on Shrines!).

---

## Complete List of All 40 Medallions

*Time values correspond to the 550 ms expedition combat tick. Damage scaling caps between 40% and 280%; total XP and Coin bonus multipliers each cap at 250%.*

### Blessings (22) — Pure Upside

| # | Medallion | Exact Effect | Notes |
| :---: | --- | --- | --- |
| 1 | **Fierce Aura** | Attack and Sp. Atk **+16%**. | Great universal DPS boost. |
| 2 | **Aegis Ward** | **+4 Defense** and **+12% Max HP**. | Immediately heals the gained Max HP! |
| 3 | **Trail Vigor** | Recover **6% Max HP** after every fight. | Scales with *Herbal Dew*. |
| 4 | **Quick Tempo** | Signature moves recharge **3.85 s (7 ticks) sooner**. | Minimum cooldown floor is 8 ticks. |
| 5 | **Iron Shell** | Take **30% less damage from charged attacks** (Boss & Miniboss hazards). | Stacks up to 75% total charged reduction! |
| 6 | **Vampiric Fang** | Basic attacks heal the attacker for **5% of damage dealt**. | Scales with *Herbal Dew*. |
| 7 | **Ember Brand** | Damaging signature moves inflict a scaling **4-pulse Burn** (`4 + Lv/4`). Burns deal **+50% damage and pierce Boss Shells**. | Top-tier counter to Shell Bosses! |
| 8 | **Storm Surge** | Allies deal **+30% damage** during the **first ~8 s (15 ticks)** of every fight. | Melts regular waves fast. |
| 9 | **Herbal Dew** | All healing (signatures, berries, remedies, passives) restores **+40% more HP**. | Amazing synergy with healers & *Trail Vigor*. |
| 10 | **Lucky Clover** | **+40% Coins** on expedition victory + **18% critical hit chance** (1.5× damage). | Crit chance stacks with *Keen Eye* (48% total!). |
| 11 | **Titan Heart** | **+22% Max HP**. | Immediately heals the gained Max HP! |
| 12 | **Keen Eye** | Every hit has a **30% chance to deal 1.5× damage**. | Works on both basic hits and signature moves. |
| 25 | **Trail Drum** | Start each fight with **~10 s (18 ticks) of Haste**, and deal **+12% damage** while Haste is active. | Pairs with Haste support Pokémon (*Pidgeotto, Butterfree, Togekiss*). |
| 26 | **Echo Rune** | Start every fight with **Signature Moves ready immediately**; first move recharges **2.2 s (4 ticks) sooner**. | Huge opening burst with *Storm Surge*! |
| 27 | **High Ground** | While at **65% HP or higher**, deal **+30% damage**. | Shines with healers and *Aegis Ward*. |
| 28 | **Finisher Seal** | Deal **+35% damage** to enemies at **50% HP or lower**. | Shreds Enraged Veteran bosses! |
| 29 | **Rally Thread** | Once per fight, when an ally drops below 50% HP: **Guard party (5.5 s / 10 ticks)** and **Slow foes (6.6 s / 12 ticks)**. | Lifesaving anti-wipe safety net. |
| 30 | **Unity Knot** | Party takes **25% less damage from basic attacks**. | *Requires ≥ 2 squad members.* |
| 31 | **Field Satchel** | Field remedies heal **+55% more HP** and **remove the 1-remedy-per-checkpoint limit**. Also recovers **10% HP** before every Miniboss & Boss. | S-tier for Veteran trails! |
| 32 | **Team Ward** | All allies deal **+12% damage** and take **20% less charged damage**. | *Requires ≥ 2 squad members.* |
| 33 | **Last Stand** | Per fainted ally, surviving allies gain **+35% damage** and take **25% less damage**. | *Requires ≥ 2 squad members.* Clutch boss closer! |
| 34 | **Shelter Moss** | Start every fight with **4.4 s (8 ticks) of Guard**; Rest stops heal an **extra +15% Max HP**. | Free opening mitigation every wave. |

---

### Trade-Offs (10) — High Reward with a Tactical Drawback

| # | Medallion | Upside | Downside |
| :---: | --- | --- | --- |
| 13 | **Glass Cannon** | Attack and Sp. Atk **+42%**. | Max HP **-16%**. |
| 14 | **Blood Pact** | **+30% damage** & moves recharge **3.3 s (6 ticks) faster**. | Lose **4% Max HP** after every fight (never kills; leaves at least 1 HP). |
| 15 | **Berserk Crest** | Up to **+85% damage** scaling linearly as HP drops. | Defense **-15%**. |
| 16 | **Greed Idol** | **+75% Coins** on victory & **+24% Atk / Sp. Atk**. | Enemies deal **+15% more damage**. |
| 35 | **Overclock** | Moves recharge **5.5 s (10 ticks) sooner** & deal **+25% skill damage**. | Basic attacks take **+0.55 s (1 tick) longer**. |
| 36 | **Brittle Ward** | Take **55% less charged damage** (Boss/Miniboss hazards!). | Take **+15% more damage from basic hits**. |
| 37 | **Hunter's Bargain** | Signature moves deal **double damage (+100%)**! | Basic attacks deal **12% less damage**. |
| 38 | **Long Game** | After **~8 s (15 ticks)**, deal **+32% damage** & strike **1 tick faster**. | Deal **15% less damage** during the first **5.5 s (10 ticks)**. |
| 39 | **Dry Powder** | **+28% damage**; signature moves **splash 65% damage** to other enemies! | Healing restores **25% less HP**. |
| 40 | **Tempo Tax** | Basic attacks strike **0.55 s (1 tick) faster** & deal **+12% damage**. | Signature moves take **3.85 s (7 ticks) longer** to recharge. |

---

### Curses (6) — Big XP / Coin / Reroll Multipliers (Penalties Removable by Purify Bell!)

| # | Medallion | Reward (Kept Even If Purified!) | Penalty (Removed by Purify Bell!) |
| :---: | --- | --- | --- |
| 17 | **Rusty Shackle** | **+50% XP** | Defense **-12%**. |
| 18 | **Leaden Weight** | **+50% Coins** on victory & **+25% XP** | Moves take **+2.75 s (5 ticks) longer** to recharge. |
| 19 | **Blight Spore** | **+45% XP** & **+2 extra draft rerolls** immediately | Lose **4% Max HP** after every fight. |
| 20 | **Dull Edge** | **+65% Coins** on victory | Attack & Sp. Atk **-10%**. |
| 21 | **Hollow Vial** | **+45% Coins** on victory & **+2 extra draft rerolls** immediately | Healing restores **25% less HP**. |
| 22 | **Frail Mark** | **+40% XP** & **+45% Coins** on victory | Take **+20% more damage from charged attacks**. |

---

### Wild & Purify (2)

| # | Medallion | Exact Effect |
| :---: | --- | --- |
| 23 | **Chaos Dice** *(Wild)* | Rerolls **all** your current medallions into a fresh random set with **+1 extra medallion** (up to 8 max, capping random Curses at most 1) and grants **+1 extra draft reroll**! |
| 24 | **Purify Bell** *(Purify)* | **Removes every Curse penalty** while letting you **keep 100% of every Curse's XP and Coin rewards**, AND grants **+12% Attack, Sp. Atk, and Max HP**! |

---

## Favorite Medallion Synergies

- **The Purify Jackpot:** Pick 1–2 Curses early (like *Blight Spore* or *Hollow Vial* for +2 rerolls and huge XP/Coins), visit a **Trail Shrine**, and grab **Purify Bell** — all penalties vanish, you keep the massive Coin/XP multipliers, and you gain +12% Atk/SpA/HP!
- **Signature Nuke:** **Echo Rune** + **Overclock** + **Hunter's Bargain** (+100% skill damage!) + **Dry Powder** (65% AoE splash). Deletes waves in seconds!
- **Unbreakable Boss Tank:** **Brittle Ward** (-55% charged) + **Iron Shell** (-30% charged) or **Team Ward** (-20% charged) hits the **75% charged-damage reduction cap**, turning terrifying Veteran Boss hazards into gentle pokes! Pair with **Unity Knot** to negate Brittle Ward's basic-hit downside.
- **Boss Slayer (Veteran):** **Finisher Seal** (+35% below 50% HP) + **Long Game** (+32% & faster after 8 s) + **Keen Eye** (30% crit) tears straight through Enraged Veteran bosses.
