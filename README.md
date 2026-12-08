<h1><img src="screenshots/torgrid-icon-512.png" width="38" height="38" align="absmiddle" alt="TorGrid" />&nbsp; TorGrid</h1>

**1-Click `100`–`1,100` Unique-IP Rotating Tor Proxy & Split-Tunnel Android VPN** — **works completely independently** on **Android**, **Windows**, and **Linux** with **no Tor Browser, no Orbot, no separate Tor installation** (Tor & `obfs4` are bundled directly inside the Android APK and Windows `.exe`; Debian/Ubuntu/Kali `.deb` pulls dependencies automatically in 1 command), **zero Docker, and zero config files**.

**Official Website:** [https://localhost-server.github.io/TorGrid/](https://localhost-server.github.io/TorGrid/)

TorGrid connects hundreds of **strictly unique, non-duplicate Tor Exit IPs in parallel** behind a single local `SOCKS5` (`:10000`) and `HTTP/HTTPS` (`:8080`) gateway—automatically rotating your Exit IP across normal browser reloads and scraper/CLI requests while self-healing dead circuits in the background without ever disturbing your already-connected unique IPs.

<p align="center">
  <img src="screenshots/torgrid-demo.gif" width="820" alt="TorGrid Live Multi-Circuit IP Rotation Demo" />
</p>

---

## Direct Downloads (`v1.1.0` — 100% Free & Ad-Free)

| Platform | Download | Details |
| :--- | :--- | :--- |
| **Android (`arm64` + `arm32`)** | [**Download `torgrid.apk`**](https://github.com/localhost-server/TorGrid/releases/latest/download/torgrid.apk) | Universal APK (Android 8.0+) • Whole-Phone & Per-App VPN + Local/Wi-Fi Proxy (`tor` & `obfs4proxy` bundled) |
| **Debian / Ubuntu / Kali (`amd64 .deb`)** | [**Download `torgrid_1.1.0_amd64.deb`**](https://github.com/localhost-server/TorGrid/releases/latest/download/torgrid_1.1.0_amd64.deb) | 1-command `apt` installer • Native **System Tray** indicator + auto-installs `tor` & `obfs4proxy` |
| **Debian / Raspberry Pi (`arm64 .deb`)** | [**Download `torgrid_1.1.0_arm64.deb`**](https://github.com/localhost-server/TorGrid/releases/latest/download/torgrid_1.1.0_arm64.deb) | 1-command ARM64 `apt` installer (Raspberry Pi OS 64-bit, Debian/Ubuntu ARM64) |
| **Windows (`x86_64`)** | [**Download `torgrid-windows-amd64.exe`**](https://github.com/localhost-server/TorGrid/releases/latest/download/torgrid-windows-amd64.exe) | 100% standalone **Windows System Tray** `.exe` — **bundles `tor.exe` & `obfs4` (`lyrebird.exe`) inside**, zero setup |
| **Linux Portable (`x86_64` / `ARM64`)** | [**`torgrid-linux-amd64`**](https://github.com/localhost-server/TorGrid/releases/latest/download/torgrid-linux-amd64) · [**`torgrid-linux-arm64`**](https://github.com/localhost-server/TorGrid/releases/latest/download/torgrid-linux-arm64) | Standalone static binaries for Arch, Fedora, Alpine, or headless servers |
| **SHA-256 Checksums** | [**`SHA256SUMS`**](https://github.com/localhost-server/TorGrid/releases/latest/download/SHA256SUMS) | Verify integrity of all official release binaries |

> **Auto-Updates on Android via [Obtainium](https://github.com/ImranR98/Obtainium):** Paste `https://github.com/localhost-server/TorGrid` into Obtainium to receive automatic APK updates directly from GitHub Releases.

---

## Screenshots

<p align="center">
  <img src="screenshots/android-connect.png" width="270" alt="TorGrid Android Connect Screen" />
  &nbsp;&nbsp;
  <img src="screenshots/android-settings.png" width="270" alt="TorGrid Android Settings Screen" />
</p>

<p align="center">
  <img src="screenshots/web-dashboard.png" width="760" alt="TorGrid Synced Browser Dashboard" />
</p>

---

## Key Features

- **Parallel Unique Exit IP Grid (`100` / `350` / `700` / `1,100` Exit IPs):**
  - Connects your chosen number of **distinct Tor Exit IPs** concurrently across isolated multi-daemon circuits.
  - **Older Unique IPs Protected:** Once an Exit IP connects, it is locked to its slot; any newly built circuit that lands on a duplicate or unresponsive IP is immediately disconnected and replaced from the ~890+ spare consensus pool.
  - **Full Live Transparency:** View and copy the complete live list of every connected Exit IP (`#001`..`#N`) in 1 tap.
- **Whole-Phone & Per-App Android VPN + Simultaneous Proxy:**
  - Route all apps (automatically bypassing native Tor apps like *Tor Browser* & *OnionShare* to prevent Tor-over-Tor) or choose specific apps via split-tunneling—while `:10000` (`SOCKS5`) and `:8080` (`HTTP/HTTPS`) work simultaneously.
  - 1-Tap **Add SOCKS5 Proxy to Telegram**.
- **Public Wi-Fi Safe by Default (`Share on Wi-Fi LAN` Firewall):**
  - **OFF (Default — Device-Only `127.0.0.1`):** Blocks everyone else on public café, airport, hotel, or college Wi-Fi (`403 Forbidden`).
  - **ON:** Unlocks `:10000`, `:8080`, and the live-synced **Browser Dashboard** (`/dashboard`) for your PC or Hotspot devices, with optional password protection.
- **Live Relay Speed Tiers (`Ultra-Fast` → `Slow`, New in `v1.1.0`):**
  - Filter circuits by measured relay capacity directly from Tor's hourly consensus (**Ultra-Fast `≥ 800 Mbps`**, **Very Fast `≥ 400 Mbps`**, **Fast `≥ 200 Mbps`**, **Medium `≥ 80 Mbps`**, or **Slow `≥ 25 Mbps`, capped at `1,100` IPs**).
  - Applies the selected speed floor across **all 3 circuit hops** (`Guard → Middle → Exit`) and dynamically grows/shrinks your active Exit IP pool every hour as Tor's consensus updates (faster tiers are always included).
- **Works Independently (Zero Separate Tor Setup):**
  - **Android (`torgrid.apk`)** and **Windows (`torgrid-windows-amd64.exe`)** are 100% self-contained with official `tor` and `obfs4` bundled inside — no Tor Browser, Orbot, or manual Tor installation required. On Debian/Ubuntu/Kali, `apt install ./torgrid_1.1.0_amd64.deb` handles everything in 1 command.
- **Instant Usability & Automatic 3-Circuit Failover:**
  - **Use immediately while filling:** You don't have to wait for `1,100/1,100` — TorGrid skips unconnected slots and routes your traffic exclusively across already-connected healthy Exit IPs as soon as they come online.
  - **Automatic request failover:** If an Exit IP drops or stalls during connection setup, TorGrid silently retries your request across up to **3 different healthy Exit IPs** while evicting and replacing the dead circuit immediately in the background.
  - **Live hourly dynamic sync & graceful drain (zero idle traffic):** While connected in any Relay Speed tier, TorGrid watches Tor's hourly consensus — automatically adding newly qualifying Exit IPs to your live grid, gracefully draining any relay that drops below your speed floor (letting in-flight requests finish before closing), and updating the live connected IP count & Grid list with zero background traffic when disconnected.
- **Built-in Censorship Circumvention (`obfs4` Bridges):**
  - Switch between **Direct** (fastest), **Built-in `obfs4`**, or **Custom Bridges** from Telegram `@GetBridgesBot`.

---

## Exit IP Grid Sizes & Live Relay Speed Tiers

### By Pool Size (All Speeds)
| Mode | Parallel Unique Exit IPs | Best For |
| :--- | :--- | :--- |
| **Eco** | **`100` Exit IPs** | Everyday Phone VPN browsing, Telegram, or `obfs4` bridges |
| **Light** *(Default)* | **`350` Exit IPs** | Best daily balance for Phone VPN + PC Wi-Fi proxy browsing |
| **Standard** | **`700` Exit IPs** | Multi-tab OSINT research, QA testing, and high-concurrency rotation |
| **Turbo** | **`1,100` Exit IPs** | Maximum rotation across nearly the entire global Tor exit pool |

### By Relay Speed (Live Consensus — New in `v1.1.0`)
| Speed Tier | Min Shared Relay Capacity | Active Pool Size | Includes Faster Tiers? |
| :--- | :--- | :--- | :--- |
| **Ultra-Fast** | **`≥ 800 Mbps`** (`BW ≥ 100k`) | Dynamic hourly consensus | Top-tier relays only |
| **Very Fast** | **`≥ 400 Mbps`** (`BW ≥ 50k`) | Dynamic hourly consensus | Yes (includes Ultra-Fast) |
| **Fast** | **`≥ 200 Mbps`** (`BW ≥ 25k`) | Dynamic hourly consensus | Yes (includes Ultra-Fast + Very Fast) |
| **Medium** | **`≥ 80 Mbps`** (`BW ≥ 10k`) | Dynamic hourly consensus | Yes (includes faster tiers) |
| **Slow** | **`≥ 25 Mbps`** (`BW ≥ 3k`) | Dynamic hourly (max `1,100`) | Yes (includes faster tiers) |

> Active relays, the live connected IP count, and the live Grid IP list update dynamically every hour from Tor's live consensus while connected — newly qualifying relays join automatically and slower ones gracefully drain out (zero background probing when disconnected).

---

## Quick Start

### 1. Android (`torgrid.apk`)
1. Download and install [**`torgrid.apk`**](https://github.com/localhost-server/TorGrid/releases/latest/download/torgrid.apk).
2. Tap **Connect** on the home screen (and switch on **Phone VPN** if you want device apps routed through TorGrid).
3. Open the **Proxy** tab to copy `:10000` (`SOCKS5`) / `:8080` (`HTTP`), add to Telegram in 1 tap, inspect all live connected Exit IPs, or enable **Share on Wi-Fi LAN** for your PC.

### 2. Linux PC (`.deb` Package or Portable Binary — System Tray Mode)
```bash
# Option A — Debian / Ubuntu / Kali / Mint (.deb auto-installs tor & obfs4proxy + System Tray launcher):
sudo apt install ./torgrid_1.1.0_amd64.deb
torgrid --daemon
# (Or click "TorGrid" in your App Menu — manage everything right from your top System Tray icon!)

# Option B — Portable binary (Arch / Fedora / any distro):
sudo pacman -S tor lyrebird   # or: sudo dnf install tor obfs4proxy
chmod +x torgrid-linux-amd64
./torgrid-linux-amd64 --daemon
```

### 3. Windows PC (`torgrid-windows-amd64.exe` — 100% Standalone System Tray)
1. Download and double-click **`torgrid-windows-amd64.exe`** (`tor.exe`, `lyrebird.exe` obfs4, and `geoip` are packed directly inside — nothing else to install).
2. Manage TorGrid silently from your **Windows System Tray** (zero terminal windows) — shows your active proxy IP (`127.0.0.1` or Wi-Fi LAN IP), Connect/Disconnect, Share on Wi-Fi LAN switch, and 1-click Web Dashboard (`http://127.0.0.1:8080/dashboard`).

### 4. Using the Proxy from Any App, Browser, or Script
```bash
# SOCKS5 Rotating Proxy (rotates Exit IP on every new TCP connection):
curl --socks5-hostname 127.0.0.1:10000 https://api.ipify.org?format=json

# HTTP / HTTPS Rotating Proxy:
curl -x http://127.0.0.1:8080 https://api.ipify.org?format=json
```

### 5. Sharing Over Wi-Fi LAN & Using a LAN Password
1. Turn on **Share on Wi-Fi LAN** in the Android **Proxy** tab (or in the Desktop Dashboard / System Tray) to unlock your local Wi-Fi/Hotspot IP (`192.168.x.x`).
2. *(Optional — Recommended on shared Wi-Fi)* Turn on **Require LAN Password** so other devices on the Wi-Fi must authenticate. Apps running on the host device itself (`127.0.0.1`) never need a password.
3. Connect from another device using **any username** (e.g. `torgrid`) and your **LAN Password / API Key** as the password:
   ```bash
   # HTTP / HTTPS Proxy (browsers also get a standard 407 login prompt):
   curl -x http://torgrid:<LAN_PASSWORD>@192.168.x.x:8080 https://api.ipify.org?format=json

   # SOCKS5 Proxy (curl, Telegram, scripts, browsers):
   curl --socks5-hostname 192.168.x.x:10000 --proxy-user torgrid:<LAN_PASSWORD> https://api.ipify.org?format=json

   # Browser Dashboard (or open /dashboard and enter the password in the prompt):
   http://192.168.x.x:8080/dashboard?key=<LAN_PASSWORD>
   ```
4. Tap **Generate New Key** anytime inside TorGrid on the host device to immediately rotate your LAN Password, revoke old credentials, and disconnect active remote LAN tunnels.

---

## Verification & Official Signing Fingerprint

- **Android APK Signing Certificate (`SHA-256`):**
  ```text
  c3989cd3a77c2061c0874073b64c169782db43762a0dca107826a650152df773
  ```
- Verify binary downloads against [`SHA256SUMS`](https://github.com/localhost-server/TorGrid/releases/latest/download/SHA256SUMS):
  ```bash
  sha256sum -c SHA256SUMS
  ```

---

## Support Development

TorGrid is **100% free and ad-free**. If it helps your workflow, you can support ongoing development:

- **Ko-fi:** [https://ko-fi.com/kaliansh](https://ko-fi.com/kaliansh)
- **Bitcoin (`BTC` Network):**
  ```text
  12ED71no1Xxs7k6DXEpXTexakyisvhtGXf
  ```
- **Ethereum / ERC20 (`ETH` / `USDT` / `USDC`):**
  ```text
  0x9d7fa4d4b1daad6464d64851fa021f49f6e54836
  ```

---

## Privacy Policy, License & Third-Party Notices

- **Privacy Policy:** Zero data collection, zero analytics, 100% local execution — read [PRIVACY_POLICY.md](PRIVACY_POLICY.md) (or online at [localhost-server.github.io/TorGrid/privacy.html](https://localhost-server.github.io/TorGrid/privacy.html)).
- Distributed free of charge under the [TorGrid Freeware No-Resale License](LICENSE). Commercial resale, paywalling, or rebranded redistribution is strictly prohibited.
- Unmodified open-source component attributions (`Tor`, `obfs4proxy`, `gVisor`, `Go`, `Android Jetpack`) are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
