# TorGrid Privacy Policy

**Effective Date:** December 8, 2026  
**Applies to:** TorGrid (`dev.torgrid.app`) for Android, Linux, and Windows

TorGrid is a free, ad-free local multi-circuit Tor proxy and split-tunnel Android VPN utility. We built TorGrid around a strict **zero-collection** architecture.

## 1. Zero Personal Data Collection
* TorGrid **does not** collect, transmit, store, log, sell, or share any personal data, browsing history, DNS queries, IP addresses, device identifiers, location data, usage analytics, or crash telemetry.
* TorGrid contains **zero** third-party advertising, tracking, profiling, or analytics SDKs.
* No user account, email address, or registration is required to use TorGrid.

## 2. Local Execution & Network Routing
* All settings, local proxy credentials (such as your optional Wi-Fi LAN Password), split-tunnel app selections, and temporary Tor circuit state reside **exclusively on your device** inside TorGrid's private application directory and are never uploaded or synced to any developer server.
* When connected, traffic sent through TorGrid's local `SOCKS5` (`:10000`), `HTTP` (`:8080`), or Android Phone VPN interface is routed directly from your device into the public volunteer Tor network (and optionally through `obfs4` bridges when configured by you).
* When disconnected, TorGrid generates **zero** background proxy or Tor network traffic.

## 3. Optional Update Check
* On app launch and whenever you manually tap **Check for Updates**, TorGrid sends a single read-only HTTPS request to the public GitHub Releases API (`api.github.com/repos/localhost-server/TorGrid/releases/latest`) to check whether a newer release is available.
* This check sends **no** personal information, device identifiers, or usage statistics, and performs no periodic background polling while idle.

## 4. Android Permissions & Why They Are Used
* **VPN Service (`BIND_VPN_SERVICE`):** Used solely when you toggle **Phone VPN** ON, to route selected apps locally through TorGrid's on-device Tor circuits via a local user-space TUN interface.
* **Installed Apps Query (`QUERY_ALL_PACKAGES`):** Used strictly on-device inside the **Apps** tab so you can choose which installed apps are routed through the split-tunnel VPN. Your installed app list never leaves your device.
* **Network & Wi-Fi State (`INTERNET`, `ACCESS_NETWORK_STATE`, `ACCESS_WIFI_STATE`):** Used solely to connect to the Tor network and display your local Wi-Fi IP when you turn on **Share on Wi-Fi LAN**.
* **Foreground Service & Notifications (`FOREGROUND_SERVICE`, `WAKE_LOCK`, `POST_NOTIFICATIONS`):** Used solely to keep your user-started proxy/VPN running reliably in the background with visible status and quick **Stop** controls.

## 5. External Links & Optional Donations
* TorGrid displays optional links to GitHub Releases and voluntary support pages (such as Ko-fi). Opening any external link takes you to that third-party website under its own privacy policy.

## 6. Contact & Policy Updates
* Official Website: [https://localhost-server.github.io/TorGrid/](https://localhost-server.github.io/TorGrid/)
* Public Repository & Releases: [https://github.com/localhost-server/TorGrid](https://github.com/localhost-server/TorGrid)
* Any future updates to this Privacy Policy will be published directly at `https://localhost-server.github.io/TorGrid/privacy.html` and in `PRIVACY_POLICY.md`.
