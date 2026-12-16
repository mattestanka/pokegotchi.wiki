# Optional USB Hub & Cloud OTA

> **💡 100% Optional (Facultative)!**
> You do **not** need the USB Hub or the Cloud Server to build, flash, or enjoy Pokégotchi.
>
> The Waveshare ESP32-S3-Touch-AMOLED-1.75C handheld works **completely standalone**:
> - Tracks steps with its onboard **QMI8658C IMU**
> - Keeps date & time on its onboard **PCF85063 RTC**
> - Charges from any ordinary USB-C cable / power bank / phone charger
> - Flashes firmware directly over USB from any computer with `firmware/flash_175c.py`

If you want a **smart bedside charging dock** — or want to monitor battery/steps and push firmware updates wirelessly — this repository includes **two optional companion components** that you can mix and match!

---

## Three Ways to Use Pokégotchi

| Setup | Hardware Needed | What You Get |
| --- | --- | --- |
| **1. Handheld Only (Default)** | Waveshare 1.75C | Full standalone game, normal USB-C charging, direct USB flashing from PC. |
| **2. Handheld + Optional Local Hub** | + ESP32-S3 N16R8 dev board (~$6) | Automatic NTP clock & DST sync on dock, local web dashboard (`http://pokehub.local`) for battery & steps, local Wi-Fi OTA updates for both Hub and Handheld — **zero cloud server needed!** |
| **3. Handheld + Hub + Optional Self-Hosted Cloud Server** | + Any VPS / Raspberry Pi / Home Server with Docker | Everything above, plus remote monitoring from anywhere, remote Hub Wi-Fi/settings management, REST API, and one-command remote OTA shipping (`ship_ota.py`). |

---

## Architecture Overview

```mermaid
flowchart TB
    Dev["Developer PC (Optional ship_ota.py)"] -. "HTTPS Release Upload" .-> Cloud["Optional Self-Hosted Cloud Server (Docker: FastAPI + SQLite)"]
    Cloud -. "HTTPS Poll + Firmware Download" .-> Hub["Optional ESP32-S3 N16R8 USB OTG Hub (http://pokehub.local)"]
    LAN["Phone / PC on Local Wi-Fi"] --> Hub
    Hub == "USB OTG Host CDC (dock_protocol.h: CRC16 + CRC32)" ==> HH["Pokégotchi Handheld (Waveshare 1.75C)"]
```

---

## Component 1: Optional ESP32-S3 USB OTG Hub (`firmware/pocket_hub/`)

### Hardware Required
Any standard **ESP32-S3 N16R8** development board (16 MB Flash, 8 MB OPI PSRAM) with **two USB-C ports**:
- **COM / UART port:** Powers the Hub from a wall charger (or connects to your PC for initial flashing / serial console).
- **USB (OTG) port:** Acts as a **USB Host** to charge and communicate with the docked Pokégotchi handheld!

> **⚠️ Important USB-C OTG Cable Tip:**
> Always power/flash the Hub via its **COM / UART** port and plug Pokégotchi into its **USB (OTG)** port. If Pokégotchi charges when plugged in via a direct USB-C-to-C cable but `handheld.connected` stays `false`, flip one end of the USB-C plug or use a **USB-C OTG adapter + USB-A-to-C data cable** so the CC pins enable USB Host VBUS & enumeration.

### Key Hub Features
- **Automatic NTP Time & Timezone Sync:** Syncs UTC + POSIX timezone (automatic Daylight Saving Time!) over SNTP and pushes trusted time to the handheld's RTC the instant you dock it (plus periodic re-sync every 60 minutes while docked).
- **Live Local Web UI (`http://pokehub.local`):** Shows handheld connection status, battery percentage & millivolts, today's & total lifetime steps, firmware version, Wi-Fi manager, manual sync/ping buttons, and local firmware upload.
- **Captive Portal Wi-Fi Setup:** On first boot (or if saved networks are unreachable), the Hub automatically opens a setup hotspot named **`PokePet-Hub`** at **`http://192.168.4.1`** where you can scan and save up to **8 Wi-Fi networks** in priority order.
- **Bedroom-Friendly Eco Mode (On by default):** Turns off the bright onboard RGB LED, drops CPU frequency from 240 MHz down to **80 MHz** when idle, enables Wi-Fi modem sleep, and throttles polling overnight so the dock stays cool and dark on a nightstand.
- **Safe USB OTG OTA Updates:** Downloads handheld `.bin` firmware into the Hub's 8 MB PSRAM, verifies **CRC32**, streams it over the binary **CRC16-CCITT** dock protocol (`firmware/protocol/dock_protocol.h`) into the handheld's inactive `app0`/`app1` OTA slot, and verifies the reboot!
- **UART Console (`115200 baud`):** Type `help` on the COM port for quick commands (`status`, `wifi_list`, `wifi_add <ssid> [pass]`, `ap`, `sync`, `ping`, `factory_reset`, `reboot`).

### Flashing the Hub

1. Install the **ArduinoJson** library in `arduino-cli` (alongside the ESP32 core):
   ```bash
   arduino-cli lib install "ArduinoJson"
   ```
2. Plug the Hub's **COM / UART** port into your PC and flash:
   ```bash
   python3 firmware/flash_hub.py --port /dev/ttyACM0
   ```
3. Join the **`PokePet-Hub`** Wi-Fi hotspot on your phone/PC, open `http://192.168.4.1`, and add your home Wi-Fi network.
4. Once connected, visit **`http://pokehub.local`** (or the Hub's LAN IP) from any browser on your local network!

*After initial flashing, you can update the Hub itself wirelessly via `POST http://<hub-ip>/api/system/ota` or `python3 firmware/ship_ota.py --hub --local-hub http://pokehub.local`.*

---

## Component 2: Optional Self-Hosted Cloud Server (`server/`)

Completely **disabled by default** in Hub firmware (`cloudSyncEnabled = false`, empty URL). Enable it only if you want remote access outside your home LAN or automated multi-hub OTA releases.

### Quick Self-Hosting Setup (Docker)

```bash
cd server
cp .env.example .env
# Edit server/.env and set a strong random POKEPET_API_TOKEN
docker compose up -d --build
```

The FastAPI + SQLite dashboard and REST API run on port **`8000`** (OpenAPI docs at `/docs`). Place it behind your preferred HTTPS reverse proxy (Caddy, Nginx, Traefik, or Nginx Proxy Manager).

### Connecting Your Hub to Your Self-Hosted Server
1. Open the Hub's local web UI (`http://pokehub.local`) → **Settings**.
2. Enter your **Cloud Server URL** (e.g., `https://your-server.example.com`), **Update Server URL** (`https://your-server.example.com/api/v1/updates/latest`), and your **`POKEPET_API_TOKEN`**, then enable Cloud Sync.
3. On your development machine, copy `.pokepet_ota.env.example` to `.pokepet_ota.env` (git-ignored) and run:
   ```bash
   python3 firmware/ship_ota.py --auto-version --notes "My update"
   ```

> **Note on `.pak` Asset Packs:** USB OTA updates only the handheld's `app0`/`app1` code slots (2.5 MiB each). If you modify sprites, backgrounds, icons, or fonts, flash the handheld directly over USB with `python3 firmware/flash_175c.py --rebuild-packs`.

See **[REMOTE_SHIPPING.md](https://github.com/mattestanka/pokegotchi/blob/main/REMOTE_SHIPPING.md)** for the full REST API table and troubleshooting guide.
