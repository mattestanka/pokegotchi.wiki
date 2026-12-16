# Hardware & Flashing

Pokégotchi runs from a **single shared C++17 codebase** across three targets:
1. **Waveshare ESP32-S3-Touch-AMOLED-1.75C** *(Physical Round Handheld)*
2. **PC Browser Emulator** *(WebAssembly via Zig 0.14.1)*
3. **Android Offline APK** *(WebView + Native Step Sensor)*

![Hardware Monitor](https://raw.githubusercontent.com/mattestanka/pokegotchi/main/docs/screenshots/hardware-monitor.png)

---

## Target Handheld Hardware

**Board:** [Waveshare ESP32-S3-Touch-AMOLED-1.75C](https://www.waveshare.com/esp32-s3-touch-amoled-1.75c.htm)

### Hardware Specifications & Verified Pinout

| Subsystem | Chip / Spec | Pins / I2C Address |
| --- | --- | --- |
| **MCU** | ESP32-S3 (Dual-core 240 MHz, 32 MB QIO Flash, 8 MB OPI PSRAM) | USB-C HW-CDC (`USBMode=hwcdc,CDCOnBoot=cdc`) |
| **Display** | **CO5300** 1.75" Round AMOLED, **466 × 466 RGB565**, 80 MHz QSPI DMA (Col offset 6) | CS `12`, SCLK `38`, D0–D3 `4, 5, 6, 7`, RST `1` |
| **Touch** | **CST9217** Capacitive Touch (IRQ wake-capable) | I2C `0x5A`, SDA `15`, SCL `14`, INT `11`, RST `2` |
| **IMU (Steps)** | **QMI8658C** 6-axis IMU with 128-sample hardware Stream FIFO (31.25 Hz) | I2C `0x6B` |
| **PMIC / Battery** | **AXP2101** Power Management IC (voltage, % fuel gauge, charge state, PWR key, die temp) | I2C `0x34` |
| **Real-Time Clock** | **PCF85063** Onboard Hardware RTC (keeps time across sleep/reboots) | I2C `0x51` |
| **Audio** | **ES8311** I2S Audio Codec + Amplifier running custom 4-channel Game Boy chiptune synth | I2C `0x18`, MCLK `16`, BCLK `9`, WS `45`, DOUT `8`, DIN `10`, PA `46` |
| **Buttons** | **BOOT** button (`GPIO0`) & **PWR** button (via AXP2101) | `GPIO0` / AXP2101 IRQ |

### Custom 32 MB Flash Partition Map (`firmware/pocket_wilds_175c/partitions.csv`)

All read-only `.pak` partitions stay below `0x1000000` (16 MiB) for fast 24-bit Flash XIP memory-mapping!

| Partition | Offset | Size | Purpose |
| --- | :---: | :---: | --- |
| `nvs` / `otadata` | `0x9000` | 28 KiB | Settings & OTA boot selector |
| `app0` (`ota_0`) | `0x10000` | **2.5 MiB** | Dual OTA slot A |
| `app1` (`ota_1`) | `0x290000` | **2.5 MiB** | Dual OTA slot B |
| `save` | `0x510000` | 64 KiB | Two-slot CRC32 atomic save storage |
| `sprites` | `0x520000` | 2.375 MiB | `pokemon-sprites.pak` (all 216 species sheets) |
| `movefx` | `0x780000` | 640 KiB | `move-fx.pak` (battle animations) |
| `icons` | `0x820000` | 128 KiB | `items-icons.pak` (UI & item sprites) |
| `fonts` | `0x840000` | 128 KiB | `fonts.pak` (Pixelify Sans & Sour Gummy bitmap fonts) |
| `bgs` | `0x860000` | 7.625 MiB | `backgrounds.pak` (57+ camp, arena, boss & facility backdrops) |

---

## Flashing the Waveshare ESP32-S3-Touch-AMOLED-1.75C

### Prerequisites
1. **Arduino CLI** (`arduino-cli`) with the **ESP32 core (`esp32:esp32`, tested with 3.3.12)** installed:
   ```bash
   arduino-cli core update-index
   arduino-cli core install esp32:esp32
   ```
2. **`esptool`** (installed with ESP32 core or `pip install esptool`).
3. **For rebuilding `.pak` asset packs from raw artwork:** Python 3 with **Pillow** (`pip install pillow`), **Node.js**, and **Playwright + Chromium**.

### First-Time Flash (Firmware + All 5 Asset Packs)

Plug the Waveshare 1.75C directly into your PC via USB-C and run:

```bash
# English firmware + build & flash all 5 .pak asset packs:
python3 firmware/flash_175c.py --lang en --rebuild-packs --port /dev/ttyACM0

# Italian firmware (default):
python3 firmware/flash_175c.py --lang it --rebuild-packs --port /dev/ttyACM0
```

### Fast Code-Only Updates (`--app-only`)

Once the `.pak` partitions are flashed on your board, subsequent code updates take only seconds:

```bash
python3 firmware/flash_175c.py --lang en --app-only --port /dev/ttyACM0
```

Other useful flags:
- `--compile-only` — build firmware (and optionally `--rebuild-packs`) without flashing
- `--ui-packs` — with `--app-only`, also re-flash `items-icons.pak` and `fonts.pak`
- `--bgs-pack` — with `--app-only`, also re-flash `backgrounds.pak`
- `--version 0.3.0` — embed a custom firmware version string
- `--baud 921600` — adjust serial upload baud rate

---

## Running the PC Browser Emulator

Runs the exact C++17 handheld application compiled to **WebAssembly**!

**Prerequisites:** Python 3 and **`uv`** (automatically downloads pinned `ziglang==0.14.1`) or Zig 0.14.1 on PATH.

```bash
# Italian (default):
python3 serve.py

# English on port 8000:
python3 serve.py --language en

# Custom port:
python3 serve.py --language en --port 8001
```

Open `http://127.0.0.1:8000`. The simulator adds helpful developer controls around the circular AMOLED display: `+500 steps`, `Add camp mess`, time controls, half-speed combat toggle, save backup export/import, and the isolated **Playtest Lab**.

---

## Building the Android Offline APK

**Prerequisites:** Java JDK + Android SDK Platform 34+ (`ANDROID_HOME` or `ANDROID_SDK_ROOT` set), plus the emulator build tools above.

```bash
# Build Italian debug APK -> build/pocket-wilds-debug.apk
python3 build_apk.py

# Build English APK to a specific filename:
python3 build_apk.py --language en --output build/pokegotchi-en.apk

# Build, install via ADB, and launch on a connected Android phone:
python3 build_apk.py --install
```

*Tip: Keep `~/.android/pocket-wilds-debug.keystore` so future APK rebuilds update in place without wiping your save data.*

---

## Running Automated Tests

```bash
python3 tools/check.py
```

Runs Clang ASan/UBSan C++ core tests, interrupted atomic-save simulations, USB dock protocol & Game Boy audio tests, native English/Italian firmware renderer tests, JS save-store tests, and Python unit tests for localization, Hub DB, and OTA shipping.
