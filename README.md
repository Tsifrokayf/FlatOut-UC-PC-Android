<p align="center">
  <img src="docs/assets/hero-banner.jpg" alt="FlatOut: Ultimate Carnage Native PC ARM64 Port" width="100%" />
</p>

<p align="center">
  <b>English</b> ·
  <a href="README.ru.md">Русский</a> ·
  <a href="https://tsifrokayf.github.io/FlatOut-UC-PC-Android/">Project Website</a> ·
  <a href="https://github.com/Tsifrokayf/FlatOut-UC-PC-Android/releases/latest">Download APK</a> ·
  <a href="https://pay.cloudtips.ru/p/d783fec6">Support the Port</a>
</p>

<p align="center">
  <a href="https://github.com/Tsifrokayf/FlatOut-UC-PC-Android/releases/latest"><img src="https://img.shields.io/github/v/release/Tsifrokayf/FlatOut-UC-PC-Android?style=flat-square&color=f97316&label=Release" alt="Latest Release" /></a>
  <a href="https://github.com/Tsifrokayf/FlatOut-UC-PC-Android/releases"><img src="https://img.shields.io/github/downloads/Tsifrokayf/FlatOut-UC-PC-Android/total?style=flat-square&color=22c55e&label=Downloads" alt="Downloads" /></a>
  <img src="https://img.shields.io/badge/Renderer-DXVK%20Vulkan%20%7C%20GLES%203.2-ea580c?style=flat-square" alt="DXVK Vulkan | GLES 3.2" />
  <img src="https://img.shields.io/badge/Arch-ARM64%20PC%20Port-57534e?style=flat-square" alt="ARM64 PC Port" />
  <img src="https://img.shields.io/badge/Mods-Workshop%20%2B%20Chloe%20v1.83-d97706?style=flat-square" alt="Workshop + Chloe v1.83" />
</p>

# FlatOut: Ultimate Carnage (Native PC ARM64 Port)

A native ARM64 Android port of the PC edition of **FlatOut: Ultimate Carnage** by **Tsifrokayf**, running **DXVK 2.4.1 (Direct3D 9 over Vulkan 1.3)** and fallback **OpenGL ES 3.2** with full SteamPipe downloading, PC-compatible Steam Cloud saves, in-game Steam Workshop, 4 multiplayer modes, a built-in native ARM64 patch for **Chloe Collection**, and an in-game Auto-60 FPS benchmark.

> **Important:** The APK contains no copyrighted game files. You need original PC assets (`Fouc.exe`, `data.bfs`, `streamed.bfs`) from your Steam Collector's Edition copy (downloadable directly inside the launcher via SteamPipe, AppID `12360`), ZOOM Platform, or an unpacked NoCD PC installation.

---

## Gameplay & Launcher

<p align="center">
  <img src="docs/assets/showcase-gameplay.jpg" alt="FlatOut: Ultimate Carnage DXVK Vulkan Race, 60 FPS Garage, Launcher, and Graphics Settings" width="100%" />
</p>

---

## Steam Workshop, Steam Cloud & Chloe Collection

<p align="center">
  <img src="docs/assets/showcase-ecosystem.jpg" alt="In-Game Steam Workshop, Steam Cloud Sync, and Chloe Collection ARM64 Patch" width="100%" />
</p>

---

## Key Features

- **Native Graphics Engine (DXVK Vulkan + OpenGL ES 3.2):**
  - **DXVK 2.4.1 (D3D9 -> Vulkan 1.3)** with **OpenGL ES 3.2** fallback renderer.
  - True D3D9 render resolution scaling (`40%` to `150%`), **14 upscalers** (OptiScaler, SGSR v2, FSR 1.0, NIS, CAS, and more), native hardware MSAA on 3D geometry without blurring the HUD, and `2x / 3x` Frame Generation.
  - Deep tuning: shadow maps up to `4K`, grass density slider + full disable, 4 water quality levels, world & car polygon LOD sliders, draw distance, and a **Potato G99** preset targeting 20-30 FPS even on budget SoCs (Helio G99 class).
  - Live telemetry overlay (FPS, frame time ms, CPU/GPU load & °C, battery °C) with anti-throttling and **In-Game Benchmark + Dynamic Auto-60 FPS**.
- **Four Multiplayer Modes (Steam + DRM-Free / NoCD):**
  - **Steam Online:** Official Steamworks CM + Valve SDR P2P (`AppID 12360`, requires owned Steam copy).
  - **Xenia Netplay:** Online lobbies via Xenia-WebServices + STUN/NAT traversal (works without Steam).
  - **LAN (`Zoom_Lan`)** and **XLink Kai:** Local network play and tunneling (works without Steam).
- **SteamPipe, Steam Cloud & Steam Workshop:**
  - Built-in **SteamPipe** downloader with QR code or username/password login, background progress notification, automatic reconnect resume, and verification.
  - Full PC-compatible **Steam Cloud** save sync (`player_<gfwl_id>.sav`) with overwrite protection.
  - Browse, subscribe, and download **Steam Workshop** mods both in the launcher and live inside the game.
- **Standalone Mods & Native Chloe Collection Patch (No PC Needed):**
  - One-tap profile switching between **Stock**, **Mods**, and **Chloe** with isolated save slots.
  - Built-in native ARM64 compatibility patch for [**Chloe Collection**](https://gaycoderprincess.github.io/project/chloe-collection) (`349` Lua functions, `44` constants, `7` engine runtime hooks).
  - Native streaming `.7z`, `.zip`, and `.bfs` unpacker with automatic filtering of Windows `.asi / .dll / .exe` files.
  - Direct in-app download of Chloe Collection v1.83 or custom mods by URL (Google Drive, Yandex Disk, Dropbox, HTTP/HTTPS) plus custom mirror support with health checks.
- **Controls, Visual HUD Editor & External Display:**
  - Full gamepad support with rumble and customizable touch controls (size, opacity, automatic hiding of LB/RB when using automatic transmission).
  - Visual **HUD Editor** to move and scale the minimap, speedometer, stunt stars, and HUD panels.
  - External monitor mode (use phone as a telemetry & map controller).
- **Built-In GitHub Auto-Updater:**
  - Automatic startup check, global update banner across launcher tabs, 3-tier fallback (`update.json` -> CDN -> GitHub API), and direct in-app APK installation (`ApkInstallReceiver`, Android 11-17 compatible).

---

## PC Copy & Multiplayer Compatibility

| PC Source | Launch & Saves | Steam Online / Cloud / Workshop | Xenia Netplay / LAN / XLink Kai | Chloe Collection Patch |
| --- | :---: | :---: | :---: | :---: |
| **Steam Collector's Edition** | Yes | Yes (after Steam sign-in) | Yes | Yes |
| **ZOOM Platform (DRM-Free)** | Yes | With Steam account | Yes | Yes |
| **Unpacked NoCD PC Copy** | Yes (auto-cleans `filesystem`/`patch`) | No | Yes | Yes |
| **Encrypted 2008 SecuROM DVD** | Not supported (launcher warns) | No | No | No |

---

## Requirements & Installation

- **OS & CPU:** Android 11+ (API 30+), ARM64 (`arm64-v8a`)
- **GPU:** Vulkan 1.3 (recommended for DXVK) or OpenGL ES 3.2
- **Storage:** ~4 GB free for base game (~12 GB with Chloe Collection installed)

1. Download **`FlatOut-UC-PC-Android.apk`** from the [Latest Release](https://github.com/Tsifrokayf/FlatOut-UC-PC-Android/releases/latest) or the [Project Website](https://tsifrokayf.github.io/FlatOut-UC-PC-Android/).
2. Open the launcher and supply the PC game files via **Download from Steam** (`AppID 12360`), **Folder...**, or **ZIP archive...**.
3. Pick your graphics profile (or run **In-Game Benchmark** for Auto-60 FPS) and tap **Play**.

---

## Support

- **Author:** [Tsifrokayf](https://github.com/Tsifrokayf)
- **Support Development (CloudTips):** https://pay.cloudtips.ru/p/d783fec6
