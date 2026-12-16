# Equipment & Items

Equip your squad across **4 distinct gear slots** — **Offense**, **Defense**, **Technique**, and **Pouch** — to customize damage, survivability, cooldowns, and emergency triggers.

| Stats & Equipment Slots | Gear Bag |
| :---: | :---: |
| ![Profile Stats & Gear](https://raw.githubusercontent.com/mattestanka/pokegotchi/main/docs/screenshots/profile-stats-gear.png) | ![Camp PC](https://raw.githubusercontent.com/mattestanka/pokegotchi/main/docs/screenshots/camp-pc.png) |

---

## Gear Rules & Durability

- **Reusable Gear (Offense, Defense, Technique):** Starts with **3 runs** of durability. An item's remaining runs decrease when it finishes an expedition; items on their final run stay active until the run ends or are unequipped, then expire automatically.
- **One-Use Pouch Items (Berries, Wraps, Seeds):** Have **1 use** and automatically trigger in combat when the holder drops below their HP threshold, consuming the item.
- **Gear Bag Limit:** Your Bag holds up to **12 gear items**. When overflowing after an expedition, you can choose what to keep or discard (excess supplies convert to coins).
- **Mid-Run Swapping:** At expedition checkpoints, the Gear carousel even includes gear held by reserve Pokémon back at camp! Newly found trail gear is safely banked if you beat the boss **or** clear past the trail's first Miniboss.

---

## All 24 Equipment Pieces

*Exact mechanical stats from `game/combat_balance.h` (1 combat tick = 550 ms).*

### Slot 1: Offense (5 Items)

| Item | Rarity | Runs | Sell Value (1/2/3 runs) | Exact Mechanical Effect |
| --- | :---: | :---: | :---: | --- |
| **Mighty Charm** | Common | 3 | 1 / 2 / 3c | **+3 Attack** |
| **Wise Glasses** | Uncommon | 3 | 2 / 4 / 5c | **+5 Sp. Atk**, -1 Attack |
| **Reckless Fang** | Rare | 3 | 2 / 4 / 5c | **+5 Attack**, -3 Sp. Atk |
| **Tempo Band** | Rare | 3 | 2 / 4 / 5c | **+2 Attack**, -2 Sp. Atk, basic attacks **1 tick faster** |
| **Big Root** | Rare | 3 | 2 / 4 / 5c | -1 Attack; basic hits **drain 25% of damage dealt** (up to 5 HP/hit, 24 HP cap per wave) |

### Slot 2: Defense (5 Items)

| Item | Rarity | Runs | Sell Value (1/2/3 runs) | Exact Mechanical Effect |
| --- | :---: | :---: | :---: | --- |
| **Sturdy Charm** | Common | 3 | 1 / 1 / 2c | **+3 Defense** |
| **Vital Charm** | Uncommon | 3 | 2 / 3 / 5c | **+18 Max HP** |
| **Ward Coat** | Uncommon | 3 | 2 / 4 / 5c | **+12 Max HP**, -1 Defense, **-20% damage taken from charged boss/miniboss attacks** |
| **Bulwark Plate** | Rare | 3 | 2 / 4 / 5c | **+5 Defense**, basic attack interval +10% slower |
| **Trail Mantle** | Rare | 3 | 2 / 4 / 5c | **+14 Max HP**, **+3 Defense**, basic attacks 1 tick slower |

### Slot 3: Technique (7 Items)

| Item | Rarity | Runs | Sell Value (1/2/3 runs) | Exact Mechanical Effect |
| --- | :---: | :---: | :---: | --- |
| **Swift Charm** | Uncommon | 3 | 1 / 3 / 4c | Basic attacks **1 tick (0.55 s) faster** |
| **Wide Lens** | Uncommon | 3 | 2 / 4 / 5c | Signature moves gain **+12 splash damage** to other foes (capped at 50% of hit), cooldown +1 tick |
| **Ward Pin** | Uncommon | 3 | 2 / 4 / 5c | Guard signature moves last **+4 ticks longer**, cooldown +1 tick |
| **Chill Lens** | Uncommon | 3 | 2 / 4 / 5c | Damaging signature moves apply **5 ticks of Slow** to enemies, cooldown +1 tick |
| **Focus Lens** | Rare | 3 | 2 / 4 / 5c | **+3 Sp. Atk**, -1 Attack, signature moves recharge **4 ticks (2.2 s) sooner** |
| **Storm Coil** | Rare | 3 | 3 / 5 / 7c | **+6 Sp. Atk**, signature cooldown +2 ticks |
| **Shell Bell** | Rare | 3 | 2 / 4 / 6c | Every 18 ticks, **pulse-heals the most injured teammate for 7 HP** (24 HP cap/wave, 1 pulse per party), cooldown +2 ticks |

### Slot 4: One-Use Pouch (7 Items)

| Item | Rarity | Uses | Sell Value | Trigger & Effect |
| --- | :---: | :---: | :---: | --- |
| **Oran Wrap** | Common | 1 | 2c | At **≤ 50% HP**: heal **18 HP**. |
| **Sitrus Berry** | Common | 1 | 2c | At **≤ 35% HP**: heal **32 HP**. |
| **Pep Seed** | Common | 1 | 3c | At **≤ 40% HP**: heal **16 HP** + attack **1 tick faster** for 12 ticks. |
| **Lum Berry** | Uncommon | 1 | 2c | At **≤ 40% HP**: heal **14 HP** + **Guard party** for 8 ticks! |
| **Sprint Seed** | Uncommon | 1 | 3c | At **≤ 40% HP**: attack **2 ticks faster** for 18 ticks! |
| **Bitter Seed** | Uncommon | 1 | 3c | At **≤ 35% HP**: huge **48 HP heal**, but Defense drops by **-2** for the fight. |
| **Bark Wrap** | Uncommon | 1 | 3c | At **≤ 30% HP**: heal **24 HP** + **Guard party** for 6 ticks! |

---

## Remedies, Poké Balls & Camp Supplies

### Healing Remedies & Revives (Camp & Expedition Checkpoints)

| Item | Shop Cost | Bag Cap | Unlock Gate | Effect |
| --- | :---: | :---: | --- | --- |
| **Potion** | 3 coins | 8 | Starting | Restores up to **26 HP**. |
| **Field Tonic** | 6 coins | 5 | Clear **Bramble Hollow** | Restores up to **50 HP**. |
| **Strong Tonic** | 11 coins | 3 | Clear **Frost Pass** | Restores up to **90 HP**. |
| **Revitalize** | 8 coins | 4 | Clear **Bramble Hollow** | Revives a fainted Pokémon at **35% Max HP**. |
| **Super Revitalize** | 15 coins | 2 | Clear **Cinder Peak** | Revives a fainted Pokémon at **70% Max HP**. |

### Poké Balls (Wild Sightings)

| Ball Type | Shop Cost | Bag Cap | Unlock Gate | Catch Multiplier |
| --- | :---: | :---: | --- | :---: |
| **Poké Ball** | 2 coins | 10 | Starting | **1.0×** |
| **Great Ball** | 5 coins | 10 | **3 trail boss clears** | **1.5×** |
| **Ultra Ball** | 9 coins | 10 | **7 trail boss clears** | **2.0×** |

### Camp Care Supplies & Evolution Stones

| Item | Shop Cost | Bag Cap | Effect |
| --- | :---: | :---: | --- |
| **Oran Berry** | 2 coins | 20 | Plant food: **+35 Fullness, +3 Energy, +6% HP** (Herbivores & Omnivores). |
| **Protein Bite** | 2 coins | 20 | Meat food: **+35 Fullness, +3 Energy, +6% HP** (Carnivores & Omnivores). |
| **Medicine** | 3 coins | 5 | Immediately cures sickness. |
| **Energy Potion** | 6 coins | 5 | Restores **+20 Energy** (4-hour cooldown per Pokémon). |
| **Evolution Stones** *(Thunder, Fire, Water, Leaf, Ice)* | Loot / Foraging / Veteran Bounties | 5 each | Evolves eligible species (including 5 of Eevee's evolutions!). |
