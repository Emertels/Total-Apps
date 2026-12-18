# 📺 Total-Apps • Android TV

<p align="center">
  <a href="README.md">🇧🇷 Português</a> | <b>🇺🇸 English</b>
</p>

<p align="center">
  <a href="https://github.com/Emertels/Total-Apps/releases"><img src="https://img.shields.io/badge/Release-v1.0.0-4caf50?style=for-the-badge" alt="Version v1.0.0"></a>
  <a href="https://developer.android.com/tv"><img src="https://img.shields.io/badge/Android_TV-API_26+-2196f3?style=for-the-badge&logo=android&logoColor=white" alt="Android TV"></a>
  <img src="https://img.shields.io/badge/i18n-11%20Languages-success?style=for-the-badge" alt="11 Languages">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-brightgreen?style=for-the-badge" alt="MIT License"></a>
</p>

> **Complete, ultralight, multilingual, and 100% responsive application manager for Android TV, Google TV, and TV Boxes.**

---

## 📋 About the Project

**Total-Apps** is a modern, fast, and lightweight application manager crafted specifically for **Android TV**, **Google TV**, and **TV Boxes**, developed by **Emerson Teles**. Designed around a smooth **remote control (D-Pad)** experience, it delivers instant startup, full 11-language internationalization with auto-detection, and a clean dark interface.

### Evolution and Origin

Built and refined from the *Mix-Apps* foundation in pure Java:
- **Zero Flickering / No App Restarts**: Real-time language switching without restarting or flashing the activity.
- **11 Languages Supported (+ Auto)**: Automatic system language detection with complete UI, dialog, and toast localization.
- **Dynamic Network & Hardware Detection**: Real-time local IP and MAC resolution (compatible with Android 8 through Android 14+), plus live GPU detection via EGL14/GLES20.
- **Root APK Backups**: Reliable APK extraction directly to `/sdcard/backup-total-apps/` with automatic media indexing.
- **Smart Auto-Invalidating Cache**: Card version and size update automatically via `lastUpdateTime` whenever an app is updated externally.
- **Security Hardening**: `allowBackup="false"`, strict package validation, and shell-injection-safe command execution.
- **Package Deduplication**: Ensures every app appears only once on the grid.
- **Ultralight Footprint**: Only **~2.0 MB** APK size with minimal idle RAM usage.

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 🌐 **Multilingual System (11 Languages)** | Automatic system detection and instant in-place language switching without screen flicker. |
| 📦 **Root APK Backup** | Extracts APK files directly to `/sdcard/backup-total-apps/` with safe fallback and media indexing. |
| 🔀 **Smart Sorting** | Sort by Original Default, A → Z, Z → A, Newest, Oldest, Smallest, or Largest (APK size). |
| 📊 **Real-Time Top Monitor** | Live digital clock, CPU usage, RAM stats, and dynamic local IP in the header bar. |
| 🗑️ **1-Click Uninstaller** | Clean confirmation dialog (Yes / No) supporting direct or native Android uninstallation. |
| 🧹 **Cache & Data Cleanup** | Quick actions to clear cache or user data for any installed application. |
| 📱 **Hardware & System Diagnostics** | Full specs dialog: manufacturer/model, Android OS, CPU, GPU, CPU usage, RAM, storage, IP, and MAC. |
| 👁️ **Modular Card Details** | Toggle version and APK size display under cards with one click. |
| 🎮 **Smooth D-Pad Navigation** | Full TV remote support (↑ ↓ ← →) with smart focus retention. |
| ⚙️ **Quick Settings Access** | Easily reached via D-Pad Up (↑) or the ⚙️ button in the top-right corner. |

---

## 🖼️ Screenshots

| Main Grid | Language Selector | Settings |
|:---:|:---:|:---:|
| ![Main Grid](docs/screenshots/screen_main.png) | ![Language Selector](docs/screenshots/screen_languages.png) | ![Settings](docs/screenshots/screen_settings.png) |

---

## 🌐 Supported Languages

1. 🌐 **System Default (Auto)** — Auto-detects the TV / TV Box system language
2. 🇧🇷 **Português (Brasil)**
3. 🇵🇹 **Português (Portugal)**
4. 🇺🇸 **English**
5. 🇪🇸 **Español**
6. 🇫🇷 **Français**
7. 🇮🇹 **Italiano**
8. 🇳🇱 **Nederlands**
9. 🇷🇺 **Русский**
10. 🇯🇵 **日本語**
11. 🇨🇳 **简体中文**
12. 🇰🇷 **한국어**

---

## 🔒 Security & Reliability

- **`android:allowBackup="false"`**: Prevents unencrypted ADB backups of internal preferences.
- **Package Validation (`isValidPackageName`)**: Rejects invalid characters or `..` sequences before running uninstall or cleanup actions.
- **Safe Command Execution**: Uses direct argument arrays (`pm uninstall`, `pm clear`, `cp`) and single-quote escaping in `su` fallbacks to eliminate shell command injection risks.
- **Resource & Process Cleanup**: Guaranteed stream closure and `process.destroy()` inside `finally` blocks for `/proc/stat` and `getprop`.
- **UI Leak Prevention**: The live top monitor checks both `isFinishing()` and `isDestroyed()`.

---

## 💾 APK Backup Path

- **Root Destination**:
  ```
  /sdcard/backup-total-apps/
  /storage/emulated/0/backup-total-apps/
  ```
- **Clean Naming**: `<AppName>_v<Version>.apk` (special characters sanitized automatically).
- **Instant Indexing**: Triggers `MediaScannerConnection` so backups show up immediately in file managers.

---

## ⚙️ Settings Menu

Press **D-Pad Up (↑)** from the first row of cards or click the ⚙️ button at the top right:

1. 🌐 **Interface Language** — Choose from 11 languages or Auto.
2. 🔀 **Sort Applications** — Default, A-Z, Z-A, Newest, Oldest, Smallest, or Largest.
3. 👁️ **Version & Size on Cards** — Toggle card details (`ON` / `OFF`).
4. 📊 **Top Monitor (CPU/RAM/IP)** — Show or hide the header metrics bar.
5. ⚙️ **Android TV Settings** — Quick shortcut to native Android TV settings.
6. 📱 **Device & System Information** — Real-time hardware, GPU, memory, and network diagnostics.
7. ℹ️ **About Total-Apps** — Version `1.0.0` and feature summary.
8. 🚪 **Exit Total-Apps** — Gracefully closes the application.

---

## 🛠️ Technical Specifications

```yaml
Package Name:     com.totalapps.androidtv
Version:          1.0.0 (versionCode 10000)
Min SDK:          26 (Android 8.0 Oreo)
Target SDK:       29 (Android 10)
Compile SDK:      33 (Android 13)
Architecture:     Universal (armeabi-v7a, arm64-v8a, x86, x86_64)
APK Size:         ~2.0 MB
Orientation:      Landscape (16:9)
Theme:            Dark Slate (#1a1d24)
UI Framework:     AndroidX Leanback + Pure Optimized Java
```

### Main Permissions

| Permission | Purpose |
|---|---|
| `REQUEST_INSTALL_PACKAGES` | Install APKs from the backup folder |
| `REQUEST_DELETE_PACKAGES` | Quick uninstallation from the app list |
| `READ_EXTERNAL_STORAGE` | Read external storage |
| `WRITE_EXTERNAL_STORAGE` | Write to `/sdcard/backup-total-apps/` |
| `MANAGE_EXTERNAL_STORAGE` | Full storage support on Android 11–14+ |
| `INTERNET` / `ACCESS_NETWORK_STATE` / `ACCESS_WIFI_STATE` | Dynamic local IP and active network interface detection |

---

## 🎮 Remote Controls (D-Pad)

| Key | Function |
|---|---|
| **D-Pad Left / Right** | Navigate horizontally between app cards |
| **D-Pad Down** | Scroll down through the app grid |
| **D-Pad Up (Row 1)** | Move focus to the ⚙️ Settings button |
| **D-Pad Down (from ⚙️)** | Restore focus to the last selected card |
| **OK / Enter (Card)** | Launch the selected app immediately |
| **Long Press / Menu** | Open the quick menu (Open, Uninstall, Cache, Data, APK Backup, Details) |
| **Back Button** | Dismiss open dialogs or exit the top bar |

---

## 📲 Installation via ADB

Connect to your TV Box or Android TV on your local network and install:

```bash
# 1. Connect via ADB (replace with your TV's IP)
adb connect <TV_IP>:5555

# 2. Install APK v1.0.0
adb -s <TV_IP>:5555 install -r -d -g "Total-Apps-1.0.0.apk"

# 3. Launch Total-Apps
adb -s <TV_IP>:5555 shell am start -n com.totalapps.androidtv/com.himedia.applications.activity.AppsGridActivity
```

---

## 📂 Repository Structure

```text
Total-Apps/
├── docs/
│   └── screenshots/             # Interface screenshots
├── releases/                    # Official compiled APK (v1.0.0)
├── AGENTS.md                    # Project guidelines (EN)
├── AGENTS.pt-BR.md              # Project guidelines (PT-BR)
├── CHANGELOG.md                 # Project version history
├── LICENSE                      # Open-source MIT License
├── README.md                    # Main documentation (PT-BR)
└── README.en.md                 # English documentation (EN)
```

---

## 👨‍💻 About the Author & Official Links

Developed and maintained by **Emerson Teles** (known in the tech community as **Emertels**).

Technology enthusiast, programmer, system maintenance specialist, and technical software localizer for Brazilian Portuguese (PT-BR). Creator of productivity utilities, smart automation workflows, and community system fixes.

### 🌐 Connect with Me & Official Communities

<div align="left">

[![GitHub](https://img.shields.io/badge/GitHub-Emertels-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/emertels)
[![Website](https://img.shields.io/badge/Website-Emerson_Teles-0070F3?style=for-the-badge&logo=googlechrome&logoColor=white)](https://emertels.github.io)
[![Discord](https://img.shields.io/badge/Discord-Emertels%20Server-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://emertels.github.io/discord)
[![X / Twitter](https://img.shields.io/badge/X_Twitter-@emertels-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/emertels)
[![YouTube](https://img.shields.io/badge/YouTube-Emerson_Teles-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@emersonteles2379)
[![Telegram](https://img.shields.io/badge/Telegram-Aplicativos%20Mods-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/apksmodsandroid)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Apoiar%20Projeto-FF5E5B?style=for-the-badge&logo=kofi&logoColor=white)](https://ko-fi.com/emertels)

</div>

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
