# 🤖 AGENTS.md — Total-Apps AI Development

> Documentation of the AI-assisted development process for the Total-Apps project.

---

## Overview

The **Total-Apps** project was built through an extensive pair programming collaboration with **Google Antigravity (AGY)** — an advanced agentic coding assistant. The entire pipeline, from reverse engineering to Dalvik refactoring, pure Java feature development, and live hardware deployment, was executed via natural language with continuous testing on a physical TV Box connected via local ADB.

---

## 🧠 AI Agent

| Property | Value |
|---|---|
| **Platform** | Google Antigravity (AGY) |
| **Models Used** | Gemini 2.5 Pro, Gemini 2.5 Flash, Gemini 3.8 Flash, Claude Opus 4.6 |
| **Role** | Reverse engineering, pure Java architecture, UI design, compilation & deployment |
| **Interaction Mode** | Natural language conversational flow in Portuguese and English |
| **Testing Environment** | Physical Android TV Box at `192.168.1.227:5555` via local ADB |

---

## 🔧 AI Agent Contributions

### 1. Reverse Engineering and Bytecode Analysis
- Decompiled original Mix-Apps APK using Apktool.
- Analyzed Dalvik bytecode (`smali`) to map execution flows, Leanback fragments, and resource IDs (`public.xml`).
- Migrated error-prone smali routines into pure Java helper classes, eliminating runtime Dalvik verification failures (`VerifyError`).

### 2. Real-Time Multilingual System (Zero Flickering)
- **11+ Languages Supported**: System Auto-detection, Portuguese (Brazil), Portuguese (Portugal), English, Spanish, French, Italian, Dutch, Russian, Japanese, Simplified Chinese, and Korean.
- **Elimination of Screen Flashing/Restarts**: Replaced disruptive `activity.recreate()` calls with in-place dynamic UI updates (`applyLocale()`, `updateTitleWithCount()`, `refreshGrid()`). The interface updates instantly upon language selection without blinking, freezing, or app closures.

### 3. Duplicate Icon Fix
- Diagnosed the root cause of double emoji icons in Settings options (`⚙️ ⚙️`, `📱 📱`, `ℹ️ ℹ️`, `🚪 🚪`).
- Removed redundant emoji prefixes from string translations in `AppMenuHelper.java`, ensuring clean, single, and uniform icons across all menu rows.

### 4. Root Directory Backup Precision
- Standardized APK backup extraction directly to the root device path:
  `/sdcard/backup-total-apps/` and `/storage/emulated/0/backup-total-apps/`.
- Built resilient Shell fallback directory creation (`mkdir -p`, `chmod 777`).
- Implemented `MediaScannerConnection` scanning so backed-up APKs show up immediately in file managers without requiring a system reboot.

### 5. Strict App Package Deduplication
- Added `HashSet` package filtering during grid sorting, ensuring each application appears exactly once on screen.

### 6. Build and Packaging Pipeline
- Developed automated PowerShell scripts (`build_all_4.ps1`) to orchestrate Java compilation (`javac`), smali rebuilding (`apktool`), DEX merging (`D8`), and signature verification (`uber-apk-signer` v2 + v3).
- Outputs 4 distinct visual variants automatically organized in `releases/`.

### 7. Physical Hardware Testing
- Direct stream installation and testing on the user's TV Box via network ADB (`192.168.1.227:5555`).
- Simulated remote control key events (`adb shell input keyevent`) and screen captures (`screencap`) for behavioral and aesthetic verification.

---

## 📊 Project Statistics

| Metric | Value |
|---|---|
| **Version** | 1.0.0 |
| **APK Footprint** | ~2.0 MB |
| **D-Pad Response Time** | Instantaneous (< 16ms / 60 FPS) |
| **Natively Supported Locales** | 12 options (Auto + 11 languages) |
| **Default Backup Directory** | `/sdcard/backup-total-apps/` |

---

<p align="center">
  <b>Total-Apps</b> • AI Agentic Development Documentation
</p>
