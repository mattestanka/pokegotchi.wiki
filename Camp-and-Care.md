# Camp & Care

Lantern Grove is your home screen. Up to **3 companions** (or eggs) can stay in camp at once while others wait safely in the Camp PC, Hatchery, Sleeping Camp, or out Foraging.

| Camp Day | Camp Night | Care Profile | Camp Visitor |
| :---: | :---: | :---: | :---: |
| ![Camp Day](https://raw.githubusercontent.com/mattestanka/pokegotchi/main/docs/screenshots/camp-day.png) | ![Camp Night](https://raw.githubusercontent.com/mattestanka/pokegotchi/main/docs/screenshots/camp-night.png) | ![Care Profile](https://raw.githubusercontent.com/mattestanka/pokegotchi/main/docs/screenshots/profile-care.png) | ![Camp Visitor](https://raw.githubusercontent.com/mattestanka/pokegotchi/main/docs/screenshots/camp-visitor.png) |

---

## Companion Gauges

Tap any camper to open its profile and inspect its four gauges:

| Gauge | How It Works | Key Thresholds |
| --- | --- | --- |
| **HP** | Carries over after expeditions and wild fights. Heals over time by the campfire, fastest while napping or in a Sleeping Camp bed, or instantly via Bag remedies. | **0% (Fainted):** Cannot deploy until healed or revived. |
| **Energy** | Spent when departing on expeditions or wild sightings. Recovers slowly while awake at camp and rapidly during timed naps. | **< 45%:** Mildly slower attacks in battle.<br>**< 20%:** Too tired to deploy. |
| **Fullness** | Drops **1 point per hour** while awake in camp. Refilled by feeding compatible food (**+35 Fullness, +3 Energy, +6% HP**). Meals are accepted at **≤ 65% Fullness**. | **≤ 35%:** Hungry bubble.<br>**< 25%:** Very hungry — expeditions cost **+5 extra Energy** (+2 for wild sightings). |
| **Happiness** | Drops **1 point every 10 awake minutes** in camp (even with the display off). Paused during naps, Sleeping Camp, PC storage, and Foraging. Restored to **100%** by winning a Camp Minigame. | **≤ 45%:** Bored.<br>**≤ 15%:** Needs play before joining an expedition or foraging. |

> **Tip:** Aim for one quick minigame win in the morning and one in the evening per active camper to keep everyone happy and ready!

---

## Diets & Feeding

Every species has a fixed diet:
- **Herbivore:** Eats **Oran Berries** (2 coins)
- **Carnivore:** Eats **Protein Bites** (2 coins)
- **Omnivore:** Eats either food

**Two ways to feed:**
1. Open a hungry camper's profile (≤ 65% Fullness) and tap the **food bubble** next to its portrait for one-tap feeding.
2. Open **Bag → Food**, pick an Oran Berry or Protein Bite, and tap anywhere in the clearing — the nearest compatible hungry camper walks over and eats it!

---

## Cleanliness, Sickness & Camp Aid

- **Camp Mess:** Up to 3 messes can appear around camp, each lowering camp cleanliness by **16 points** (down from 100%). Tap any mess to clean it for **free**.
- **Sickness:** Staying neglected in a dirty camp (cleanliness < 75%) builds **strain** (limit 4), which can make a camper sick. Sick Pokémon sit out expeditions and foraging until treated.
- **Medicine:** Costs **3 coins** at the shop (hold up to 5) and cures sickness immediately.
- **Camp Aid Safety Net:** If *every* companion is sick and you have neither Medicine nor the 3 coins to buy it, **Treat** provides one free emergency Camp Aid dose so a save can never soft-lock.

---

## Offline Care Protection

When the device is off or closed for hours (or overnight):
- Offline care **never drops Happiness below 15%** or **Fullness below 25%** (values already lower are preserved).
- Offline time **never adds sickness strain** (though existing untreated sickness remains until cured).
- Offline time *does* advance timed naps, HP recovery, and the 6-hour Wild Sighting timer.

---

## Temperaments

Each companion rolls one of 6 persistent temperaments that shape its stamina, nap duration, and camp animations:

| Temperament | Base Expedition Energy Cost* | Nap Duration | Nap Energy Restored | Walk Energy Cost | Camp Personality |
| --- | :---: | :---: | :---: | :---: | --- |
| **Lazy** | 18 | 3h 00m (180m) | +70 | 1 | Slow walker, long deep naps |
| **Active** | 14 | 2h 00m (120m) | +55 | 3 | Fast walker, lowest trek cost |
| **Steady** | 16 | 2h 30m (150m) | +62 | 2 | Balanced all-rounder |
| **Curious** | 16 | 2h 30m (150m) | +58 | 3 | Frequent curious nods |
| **Social** | 17 | 2h 15m (135m) | +58 | 2 | Friendly interactions |
| **Grumpy** | 18 | 2h 45m (165m) | +68 | 2 | Easily annoyed, hearty naps |

*\*Actual expedition departure cost = Base Cost + Trail Rank (0–11), plus +5 if Fullness < 25%.*

---

## Campfire Upgrades

A **green up-arrow** appears over the campfire whenever you meet the boss milestone and have enough coins to upgrade it. Higher campfire levels speed up both **awake** and **napping** HP & Energy recovery (including recovering fainted campers):

| Campfire Level | Cost | Boss Clear Gate | Awake HP / Nap HP Recovery Rate | Awake Energy / Nap Bonus |
| :---: | :---: | --- | :---: | :---: |
| **Lv. 1** | Starting | — | Base (6 / 30) | +2 / +0 |
| **Lv. 2** | 120 coins | Bramble Hollow (Normal) | 9 / 36 | +4 / +10 |
| **Lv. 3** | 260 coins | Cinder Peak (Normal) | 12 / 42 | +6 / +20 |
| **Lv. 4** | 480 coins | Bramble Hollow (Veteran) | 15 / 48 | +8 / +30 |

---

## Camp Themes (Backgrounds)

Change your camp scenery under **Shop → Backgrounds** (preview before buying):

| Theme | Cost / Unlock |
| --- | --- |
| **Lantern Grove** | Free (Default) |
| **Desert Camp** | 45 coins |
| **Beach Camp** | 85 coins |
| **Mountain Camp** | 140 coins |
| **Christmas Camp** | Free reward for clearing the seasonal [Christmas Trail](Expeditions-and-Boss-Encounters#seasonal-event-christmas-trail) |

---

## Camp Minigames

Tap the **gamepad icon** above a camper or **Play** on its profile to choose from 3 touch arcade games. Hitting the target score restores that companion's **Happiness to 100%** and saves your personal high scores!

| Burrow Watch | Firefly Echo | Berry Sort |
| :---: | :---: | :---: |
| ![Burrow Watch](https://raw.githubusercontent.com/mattestanka/pokegotchi/main/docs/screenshots/minigame-burrow-watch.png) | ![Firefly Echo](https://raw.githubusercontent.com/mattestanka/pokegotchi/main/docs/screenshots/minigame-firefly-echo.png) | ![Berry Sort](https://raw.githubusercontent.com/mattestanka/pokegotchi/main/docs/screenshots/minigame-berry-sort.png) |

| Minigame | How to Play | Win Goal (100% Happiness) |
| --- | --- | :---: |
| **Burrow Watch** | 30-second whack-a-mole across 5 burrows. Tap **Rattata** as speed ramps up; avoid tapping **Sandshrew** decoys (1 strike ends the game). | **Score ≥ 8** |
| **Firefly Echo** | Memory sequence across 3 lanterns (*Left / Mid / Right*). Watch the glowing pattern and repeat it — each round adds 1 more flash. | **Score ≥ 2 rounds** |
| **Berry Sort** | Fast reflex sorting! Read the prompt (**Match by COLOR** or **Match by SHAPE**) and tap the matching button before the shrinking timer bar runs out. | **Score ≥ 3** |

---

## Camp Visitors

Every 6 to 12 hours (first visit after ~2 hours), a random wild Pokémon visits camp and triggers an exclamation bubble. Tap **Visitor** to either **Greet** or **Send Away**:

| Visitor | Possible Outcome When Greeted |
| --- | --- |
| **Togepi** | Friendly! Gifts you **coins** or a helpful **camp item**. |
| **Meowth** | Mischievous! May swipe up to **3 coins** from your pouch. |
| **Ekans** | Risky! Can bite and make one active camper **sick** (has a cooldown so it won't appear back-to-back). |
