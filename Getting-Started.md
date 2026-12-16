# Getting Started

![Starter Selection](https://raw.githubusercontent.com/mattestanka/pokegotchi/main/docs/screenshots/starter-selection.png)

## 1. Choosing Your Starter

When starting a new campaign, Pokégotchi randomly selects one of **four starter regions** and lets you pick your partner from its trio:

| Region | Grass | Fire | Water |
| --- | --- | --- | --- |
| **Kanto** | Bulbasaur | Charmander | Squirtle |
| **Johto** | Chikorita | Cyndaquil | Totodile |
| **Hoenn** | Treecko | Torchic | Mudkip |
| **Sinnoh** | Turtwig | Chimchar | Piplup |

Every companion you obtain rolls persistent attributes at birth:
- **Temperament:** One of 6 personalities (*Lazy, Active, Steady, Curious, Social, Grumpy*) affecting nap length, expedition energy cost, and camp behavior.
- **Diet:** *Herbivore* (Oran Berries), *Carnivore* (Protein Bites), or *Omnivore* (eats either).
- **IVs (0–31):** Randomized individual values for **HP**, **Attack**, **Defense**, and **Special Attack** (trainable later at the [IV Training Dojo](Outpost-and-Facilities#iv-training-dojo)).
- **Gender:** Male or Female (except Legendaries/Mythicals and genderless species like Magnemite, Beldum, and Rotom).

You begin at **Lantern Grove** with:
- **24 Coins**, **3 Oran Berries**, **2 Protein Bites**, **2 Potions**, and **1 Medicine**
- A one-tap **Starter Charm Kit** banner granting a **Mighty Charm**, **Sturdy Charm**, and **Swift Charm** (3 expedition runs each)

---

## 2. Controls & Navigation

Pokégotchi is designed around a **round 466 × 466 touch display** with generous circular buttons along the bottom arc:

- **Touch / Click:** Tap companions, campfire, mess, visitors, or menu medallions directly.
- **Home / Back:** The house icon (**Home**) returns to Lantern Grove; the curved arrow returns one screen back. **Prev** and **Next** stay pinned on the left/right edges of paged menus.
- **Keyboard (PC Emulator):** `Escape` triggers Back.
- **Android:** System Back gesture/button follows in-game navigation.
- **Physical Handheld (Waveshare 1.75C):**
  - Screen dims and turns off automatically after **30 seconds** in camp or **1 minute** on expeditions to save AMOLED burn-in and battery.
  - Tap the screen or press the **BOOT** / **PWR** button to wake (configurable under *Battery & Board* in Settings).
  - Open **Outpost → Settings** to adjust brightness, audio volume, sleep timers, hardware monitor, or toggle the optional **Blender**.

---

## 3. Core Gameplay Loop

```mermaid
flowchart LR
    Walk["Walk Real Steps"] --> Coins["Earn Coins, XP & Hatch Eggs"]
    Walk --> Sightings["Trigger Wild Sightings"]
    Walk --> Forage["Complete Foraging & Daily Bounties"]
    Camp["Care at Camp (Food, Naps, Minigames)"] --> Exp["Expeditions (Draft Medallions & Fight Bosses)"]
    Coins --> Shop["Shop & Outpost Facilities"]
    Shop --> Exp
    Exp --> Loot["Gear, Stones, Eggs & Unlocks"]
    Loot --> Camp
```

1. **Walk** to earn **1 Coin per 500 steps**, passive XP for active campers (**1 XP per 800 steps**), Egg hatching steps, Foraging progress (1,500 steps), Daily Step Bounties, and Wild Sightings (3,000 steps or 6 hours).
2. **Care** for up to **3 campers** at Lantern Grove: feed them, let them nap on benches, clean mess, and play a quick minigame to keep Happiness high.
3. **Explore** 12 branching trails with a squad of up to 3 Pokémon, drafting **Medallions** along the way to power up for Minibosses and Giant Bosses.
4. **Expand** your camp with the **Hatchery**, **Sleeping Camp**, **Nursery**, **IV Training Dojo**, extra **PC Boxes**, and **Campfire upgrades**.

---

## 4. Saving, Persistence & Backups

- **Two-Slot Atomic Flash Save:** Both the ESP32-S3 handheld and the WebAssembly emulator store your campaign inside an **8 KiB virtual/flash save partition** using two alternating slots, each protected by a **CRC32 checksum** and final commit marker. If power drops mid-write, the loader seamlessly recovers the previous intact slot.
- **Full Mid-Run Resume:** Expeditions, checkpoints, drafts, capture throws, merchant stops, and pending rewards survive saving and reloading.
- **Export / Import Backups:** In the PC browser and Android APK, you can export/import JSON save backups (validated by the firmware codec before replacing your active save). Android uses the system Storage Access Framework file picker.
- **Reset Save:** Available under Settings (requires confirmation) to start a fresh campaign.
