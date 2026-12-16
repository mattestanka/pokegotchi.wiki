# Expeditions & Boss Encounters

Expeditions are the heart of Pokégotchi's roguelike combat! Assemble a squad of up to **3 companions**, draft **Medallions**, navigate checkpoints and crossroads detours, defeat roaming **Minibosses**, and topple **Giant Bosses** across 12 unique trails.

| Trail Selection (Veteran) | Active Miniboss Battle | Enraged Boss Encounter | Crossroads Detour |
| :---: | :---: | :---: | :---: |
| ![Trail Selection](https://raw.githubusercontent.com/mattestanka/pokegotchi/main/docs/screenshots/trail-veteran.png) | ![Active Battle FX](https://raw.githubusercontent.com/mattestanka/pokegotchi/main/docs/screenshots/battle-miniboss-fx.png) | ![Enraged Boss](https://raw.githubusercontent.com/mattestanka/pokegotchi/main/docs/screenshots/boss-enraged.png) | ![Crossroads](https://raw.githubusercontent.com/mattestanka/pokegotchi/main/docs/screenshots/crossroads-detour.png) |

---

## Campaign Progression & Trail Map

Clearing **Grove Trail** splits the map into two parallel routes (**Ember Ridge** and **Reed Marsh**). Clearing *both* branches opens **Bramble Hollow**, leading all the way up to **Storm Summit (Giant Zapdos)**. Defeating Giant Zapdos unlocks **Veteran Mode** across the entire map!

```mermaid
flowchart TD
    G["1. Grove Trail (Snorlax · Lv 6)"] --> ER["2. Ember Ridge (Charmeleon · Lv 9)"]
    G --> RM["3. Reed Marsh (Wartortle · Lv 13)"]
    ER --> BH["4. Bramble Hollow (Ivysaur · Lv 16)"]
    RM --> BH
    BH --> QC["5. Quartz Cavern (Bastiodon · Lv 19)"]
    QC --> MM["6. Moonlit Moor (Gengar · Lv 22)"]
    MM --> FP["7. Frost Pass (Articuno · Lv 25)"]
    FP --> TR["8. Tidal Ruins (Swampert · Lv 28)"]
    TR --> CP["9. Cinder Peak (Moltres · Lv 31)"]
    CP --> TM["10. Thunder Mesa (Raichu · Lv 34)"]
    TM --> DS["11. Dragon Spire (Dragonite · Lv 38)"]
    DS --> SS["12. Storm Summit (Zapdos · Lv 42)"]
    SS --> VET["Veteran Mode Unlocked (Lv 48 → Lv 85)"]
```

### Level Cap Progression
To keep progression fair and exciting, your squad's maximum level equals the **Boss Level of your next unbeaten campaign trail** (rising from Lv. 6 at Grove Trail up to Lv. 42 at Storm Summit, then Lv. 48 through Lv. 85 across Veteran trails, and finally **Lv. 100** once all 12 Veteran trails are cleared!).

---

## Expedition Combat Fundamentals

- **Real-Time Tick Combat:** Battles run at **550 ms per tick** (with a half-speed toggle in the PC emulator). Your allies automatically strike and trigger their **Signature Moves** when charged (or tap an ally to fire its move immediately!).
- **Enemy Roles:**
  - **Guard:** Frontline tank (+15% HP). While a Guard stands in slot 0, basic attacks against enemies behind it deal **50% damage**.
  - **Striker:** Higher attack power (+1 Power).
  - **Healer:** Lower HP (-15%), periodically heals all living enemies for ~8% max HP.
- **Signature Moves & Support Skills:**
  - Every species has a signature move (using either Attack or Special Attack).
  - Support signatures can **Guard** (halve all incoming damage), **Heal** (heals the most injured ally + 45% splash heal to teammates; stacking multiple healers applies diminishing returns: 65% for 2 healers, 50% for 3), **Haste** (allies strike 25% faster), or **Slow** (enemies attack 4 ticks slower).
  - **Electric signatures** deal heavy bonus damage and **instantly shatter Boss Shells**!
  - **Fire/Poison burn signatures** deal damage over time (and with the *Ember Brand* Medallion, burns deal +50% damage and pierce shells!).
- **Checkpoints & Detours:**
  - Between waves, standing allies automatically recover **15% max HP after defeating a Miniboss** and **8% max HP right before the Boss**.
  - At checkpoints you can inspect active **Medallions**, equip/swap **Gear** (including items held by bench Pokémon!), apply **Remedies**, or **Leave** early with partial coin payouts.
  - **Field Remedy Limit:** On Grove Trail (Normal), remedies are unrestricted. On every trail after Grove Trail and on **all Veteran trails**, each Pokémon may receive **only 1 remedy per checkpoint** (including revives) — unless you hold the **Field Satchel** Medallion!
  - **Crossroads Detours** (never back-to-back, up to 2–3 per trail, cannot skip minibosses or the boss):
    - **Rest Stop:** Skip a regular fight and heal standing allies for **+20 HP** (plus +15% max HP with *Shelter Moss*).
    - **Traveling Shop:** Skip a regular fight and buy field supplies or gear (purchases and detour healing are secured once you win the next battle; withdrawing refunds unbanked merchant purchases).
    - **Trail Shrine:** Skip a regular fight, sacrifice **20% current HP** across standing allies, and **draft an extra Medallion**!

---

## Complete Trail & Boss Encounters Reference

Every trail features **3 rotating Miniboss variants** (from Frost Pass onward on Normal, and on *all* Veteran trails, Minibosses can bring an escort ally!) and a **Giant Boss** with a telegraphed **Boss Hazard** (`warning = 7 ticks`, ~3.85 seconds to raise a Guard shield!).

### All 12 Trails — Master Table

| # | Trail Name | Normal Lv (Fights) | Veteran Lv (Fights) | Miniboss Variants | Giant Boss | Signature Boss Hazard | Special Mechanics & Phase 2 |
| :---: | --- | :---: | :---: | --- | --- | --- | --- |
| 1 | **Grove Trail** | Lv. 6 (7) | Lv. 48 (12) | Raticate / Persian / Wigglytuff | **Snorlax** | **Body Slam** *(120% / 140% Vet single-target)* | When **Enraged** (≤50% HP Vet), chains into party-wide **Aftershock** (50% AoE)! |
| 2 | **Ember Ridge** | Lv. 9 (8) | Lv. 51 (12) | Quilava / Ninetales / Arcanine | **Charmeleon** | **Heat Sweep** *(88% party AoE)* | Below **50% HP**, chains into **Aftershock** (50% AoE) 4 ticks later! |
| 3 | **Reed Marsh** | Lv. 13 (8) | Lv. 54 (12) | Croconaw / Poliwhirl / Azumarill | **Wartortle** | **Undertow** *(94% party AoE)* | **Shell Boss:** Raises a defensive shell (6 ticks / 5 Enraged) while charging! |
| 4 | **Bramble Hollow** | Lv. 16 (9) | Lv. 58 (13) | Grovyle / Scyther / Vileplume | **Ivysaur** | **Root Crash** *(138% single-target)* | Heavy single-target smash — time Guard shields carefully. |
| 5 | **Quartz Cavern** | Lv. 19 (9) | Lv. 61 (13) | Golem / Lairon / Sandslash | **Bastiodon** | **Rockslide** *(138% single-target)* | **Shell Boss:** Thickest shell (7 ticks / 5 Enraged) during charge! Bring Electric or Burn! |
| 6 | **Moonlit Moor** | Lv. 22 (9) | Lv. 64 (13) | Haunter / Zoroark / Chandelure | **Gengar** | **Night Pulse** *(96% party AoE)* | Highest base AoE multiplier — watch out for squad-wide burst. |
| 7 | **Frost Pass** | Lv. 25 (10) | Lv. 68 (14) | Piloswine / Glaceon / Abomasnow | **Articuno** | **Whiteout** *(94% party AoE)* | **Shell Boss** (6 ticks / 5 Enraged) + AoE blizzard. Unlocks **IV Training Dojo**! |
| 8 | **Tidal Ruins** | Lv. 28 (10) | Lv. 71 (14) | Floatzel / Vaporeon / Feraligatr | **Swampert** | **Undertow** *(94% party AoE)* | **Shell Boss** (6 ticks / 5 Enraged). Unlocks the **Nursery**! |
| 9 | **Cinder Peak** | Lv. 31 (10) | Lv. 75 (14) | Flareon / Magmar / Houndoom | **Moltres** | **Heat Sweep** *(88% party AoE)* | Below **50% HP**, chains into **Aftershock** (50% AoE)! Unlocks Campfire Lv. 3 & Super Revitalize. |
| 10 | **Thunder Mesa** | Lv. 34 (11) | Lv. 78 (15) | **Magnezone*** / Ampharos / Jolteon | **Raichu** | **Thunderfall** *(145% single-target)* | Below **50% HP**, chains into **Static Burst** (80% AoE)! *(*Magnezone miniboss also raises a 4-tick Shell!)* |
| 11 | **Dragon Spire** | Lv. 38 (11) | Lv. 82 (15) | Salamence / Flygon / Garchomp | **Dragonite** | **Dragon Rush** *(145% single-target)* | Below **50% HP**, chains into **Static Burst** (80% AoE)! |
| 12 | **Storm Summit** | Lv. 42 (12) | Lv. 85 (15) | Electivire / Luxray / Ampharos | **Zapdos** | **Thunderfall** *(145% single-target)* | Below **50% HP**, chains into **Static Burst** (80% AoE)! Enraged Veteran Zapdos gets an extra +8% hazard boost. Clearing Normal unlocks **Veteran Mode**! |

---

## Boss Mechanics Deep Dive

### 1. Shell Bosses (Wartortle, Bastiodon, Articuno, Swampert — plus Magnezone Miniboss)
When a Shell Boss begins telegraphing its hazard, it wraps itself in a **protective Shell** for 5–7 ticks:
- While Shell is active, basic attacks deal only **1 damage**, and non-Electric signature moves deal **1/3 damage**.
- **How to counter:**
  - **Electric signature moves** (*Pikachu, Raichu, Jolteon, Zapdos, Raikou, Magnemite/Shinx/Mareep/Elekid/Rotom lines*) **shatter the shell immediately** and deal bonus shield-break damage! (Your Electric AI teammates automatically hold their signature on Shell Bosses until the shell rises!)
  - **Ember Brand** Medallion makes burn pulses **pierce shells** and deal +50% burn damage!

### 2. Phase 2 Follow-Up Attacks (≤ 50% Boss HP)
Several late-game and fire/storm bosses don't stop after their primary hazard once they fall to **50% HP or lower**:
- **Heat Sweep** (*Charmeleon, Moltres*) and **Enraged Body Slam** (*Veteran Snorlax*) immediately wind up a 4-tick **Aftershock** (50% party AoE).
- **Thunderfall** (*Raichu, Zapdos*) and **Dragon Rush** (*Dragonite*) immediately wind up a 5-tick **Static Burst** (80% party AoE).
- Guard-type allies automatically hold their Guard signature until a boss hazard is ≤ 5 ticks away, maximizing mitigation!

### 3. Boss Drops & First-Clear Bonuses
- **First Clear (Normal or Veteran):** Pays full coins & bonus XP, plus guaranteed/high-odds **Rare Boss Gear**, **Evolution Stones** (8%–55% depending on trail), and **Eggs** (22% chance). First Veteran clears also award a bonus Charm!
- **Repeat Clears:** Still drop Common/Uncommon gear and coin/XP payouts (scaled down if you replay far-behind trails).

---

## Veteran Mode & Contracts

Defeating **Storm Summit (Giant Zapdos)** unlocks **Veteran Mode** — toggle **Veteran ON** on any cleared trail to tackle the endgame ladder (**Lv. 48 to Lv. 85**):

- **Longer Gauntlets:** 12 to 15 total fights per trail, always featuring **2 mandatory Minibosses** (wave 4 and 3 waves before the boss) with escort allies.
- **Boss Enrage (50% HP):** Every Veteran Boss turns **red / Enraged** at 50% HP, attacking dramatically faster (every 8 ticks instead of 13) and firing Hazards much more frequently (every 10 ticks instead of 16).
- **Enraged Late Minibosses:** On **Frost Pass, Cinder Peak, Thunder Mesa, and Dragon Spire** (Veteran), the *second* Miniboss also Enrages at 50% HP (+8 bonus damage per hit, faster attack cadence)!
- **Smart Targeting:** On **Grove Trail, Bramble Hollow, Thunder Mesa, and Dragon Spire** (Veteran), Enraged Bosses actively target your **lowest-HP% ally** with single-target hazards!
- **Veteran Contracts (+5 Bonus Coins):** Meet the trail's special contract on victory to earn bonus coins:
  - **Grove Trail:** Clear **without using any field remedies**.
  - **Ember Ridge:** Clear with **at most 1 ally fainting**.
  - **Reed Marsh:** Beat Giant Wartortle in **100 ticks or fewer** (~55 seconds).
  - **All other 9 trails:** Clear with **zero faints**!

---

## Seasonal Event: Christmas Trail

Starting **December 25, 2026 at 00:01** (device local time), a one-time festive **Christmas Trail** appears before Grove Trail!

- **Adaptive Scaling:** Automatically matches your highest unlocked, unbeaten campaign trail (or Veteran trail, up to Veteran Storm Summit if you've beaten everything!) — keeping the exact wave count, levels, and combat tuning, but replacing all foes with a winter cast (*Snover, Swinub, Piplup, Sneasel*) and winter minibosses (*Abomasnow, Glaceon, Lapras*).
- **Boss Encounter:** **Santa (Delibird)**!
- **Permanent Rewards on Victory:**
  1. Unlocks the **Christmas Camp** background under *Shop → Backgrounds*.
  2. Sends **Santa's Egg** to your PC (or queues it until a PC slot opens), which always hatches into a **Delibird nicknamed Santa**!
- **Want to try it early?** In the PC browser simulator, open the **Playtest Lab**, toggle **Christmas event** (*Evento di Natale*), pick a trail/difficulty fixture, and click **Load test** (runs on an isolated test board without touching your real campaign).
