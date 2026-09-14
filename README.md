# 🧹 KV-Clearnup — High-Performance System Optimizer & Deep Uninstaller

<div align="center">

**A modern, lightning-fast system optimizer and thorough uninstaller for macOS & Windows, powered by Electron, React, and a compiled Go core.**

[![GitHub Stars](https://img.shields.io/github/stars/vndangkhoa/kv-clearnup?style=flat-square&logo=github&color=gold)](https://github.com/vndangkhoa/kv-clearnup/stargazers)
[![GitHub Forks](https://img.shields.io/github/forks/vndangkhoa/kv-clearnup?style=flat-square&logo=github&color=blue)](https://github.com/vndangkhoa/kv-clearnup/network/members)
[![Electron](https://img.shields.io/badge/Electron-30.0-47848F?style=flat-square&logo=electron)](https://www.electronjs.org/)
[![Go Core](https://img.shields.io/badge/Engine-Go_1.20+-00ADD8?style=flat-square&logo=go)](https://go.dev/)
[![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react)](https://react.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-v3-38bdf8?style=flat-square&logo=tailwindcss)](https://tailwindcss.com/)
[![Platforms](https://img.shields.io/badge/Platform-macOS%20(Universal)%20%7C%20Windows-lightgrey?style=flat-square)](#-building-for-production)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=flat-square)](LICENSE)

[Why KV-Clearnup](#-why-kv-clearnup) • [Features](#-features) • [Comparison](#-competitive-matrix) • [Architecture](#-architecture) • [Quickstart](#-development--quickstart) • [Build](#-building-for-production) • [License](#-license)

</div>

---

## ⚡ Why KV-Clearnup?

Commercial Mac cleaners are burdened by expensive annual subscriptions, aggressive background upselling, and heavy telemetry daemons. Meanwhile, basic uninstallers often miss deeply buried developer caches (Xcode DerivedData, CocoaPods, Homebrew) and residual preference files left behind by deleted applications.

**KV-Clearnup** couples a modern, fluid React/TypeScript frontend with an ultra-fast compiled **Go backend engine**, delivering instant recursive directory scans, complete residue uninstallation, and developer-first cache pruning with zero subscriptions or tracking.

### 📊 Competitive Matrix

| Feature | 🧹 KV-Clearnup | 🧼 CleanMyMac X | 📦 AppCleaner | 🐚 BleachBit |
| :--- | :---: | :---: | :---: | :---: |
| **Pricing & License** | **100% Free & Open-Source (MIT)** | $39.95/yr Subscription | Free (Closed Source) | Free & Open Source (GPL) |
| **Core Architecture** | **Electron + Compiled Go Engine**| Proprietary Daemon | Native Cocoa | Python GTK |
| **Residual App Uninstaller**| ✅ **Deep purge (Library, Prefs, Logs)**| ✅ Deep purge | ✅ Basic leftovers | ⚠️ Cache only |
| **Developer Cache Purge** | ✅ **Xcode, Homebrew, npm, pnpm** | ⚠️ Basic caches | ❌ None | ⚠️ General system logs |
| **Scanning Speed** | ⚡ **Concurrent Go routines (<15ms)**| 🟡 Moderate | ⚡ Fast | 🟡 Python OS walk |
| **Native Menubar Tray** | ✅ **Dynamic Dark/Light Menubar**| ✅ Heavy Menubar app | ❌ None | ❌ None |
| **Cross-Platform Support**| ✅ **macOS (Universal) & Windows** | ❌ macOS only | ❌ macOS only | ✅ Linux & Windows |
| **Telemetry & Privacy** | ✅ **Zero telemetry / 100% local**| ❌ Analytics & Tracking | ✅ Clean | ✅ Clean |

---

## ✨ Features

- ⚡ **Flash Clean**: Instantly sweep system caches, log archives, Xcode DerivedData/Simulator caches, Homebrew caches, and manage Trash with granular per-file inspection.
- 🗑️ **Deep App Uninstaller**: Inspect installed applications, calculate total footprint on disk, and perform complete removal along with associated caches, preferences, Application Support folders, and daemon plists.
- 🔍 **Deep Clean & Disk Analyzer**: High-speed recursive disk walk to identify large files, monolithic directories, and reclaim wasted gigabytes.
- 📊 **Real-Time Telemetry**: Live disk usage breakdown with interactive category visualization and storage health gauges.
- 🍏 **Adaptive Menubar Integration**: Responsive, monochrome template menubar tray icon that dynamically matches macOS light/dark modes.
- 🚀 **Hardware-Optimized Binaries**: Ships natively compiled Go binaries for Apple Silicon (M1/M2/M3/M4), Intel Macs, and Windows x64.

---

## 🏗️ Architecture

```
┌────────────────────────────────────────────────────────┐
│                   KV-Clearnup Desktop                  │
│             (Vite + React 18 + TailwindCSS)            │
└───────────────────────────┬────────────────────────────┘
                            │ IPC / HTTP REST (localhost:36969)
┌───────────────────────────▼────────────────────────────┐
│               Electron Main Process                    │
│      (Menubar Tray, Child Process Orchestration)       │
└───────────────────────────┬────────────────────────────┘
                            │ Spawns native daemon
┌───────────────────────────▼────────────────────────────┐
│               Compiled Go Backend Core                 │
│                                                        │
│  ┌──────────────────────┐    ┌──────────────────────┐  │
│  │ Concurrent Goroutines│    │  Residual Discovery  │  │
│  │ Fast FS Walk Engine  │    │  (Library / Prefs)   │  │
│  └──────────┬───────────┘    └──────────┬───────────┘  │
└─────────────┼───────────────────────────┼──────────────┘
              │ Direct POSIX / Win32 I/O  │
┌─────────────▼───────────────────────────▼──────────────┐
│           Host Operating System (macOS / Windows)      │
│      ~/Library/Caches, DerivedData, Registry / FS      │
└────────────────────────────────────────────────────────┘
```

---

## 🚀 Development & Quickstart

### Prerequisites
- **Node.js** (v18+)
- **Go** (v1.20+)
- **pnpm** (recommended) or npm
- **C Compiler** (Xcode Command Line Tools on macOS or gcc on Windows/Linux)

### 1. Install Dependencies
```bash
pnpm install
```

### 2. Run in Development Mode
This concurrently starts the compiled Go backend service (port 36969) and the Vite/Electron frontend window:
```bash
./start-go.sh
```

---

## 📦 Building for Production

Create standalone distributable release packages:

### macOS Universal DMG (Apple Silicon + Intel)
```bash
pnpm run build && pnpm run electron:build && npx electron-builder --mac --universal
```

### Windows Portable Executable
```bash
pnpm run build && pnpm run electron:build && npx electron-builder --win portable --x64
```

Output installers are generated directly in `release/`:
- `release/KV Clearnup-1.0.0-universal.dmg` (macOS)
- `release/KV Clearnup 1.0.0.exe` (Windows)

---

## 🌟 Star History

[![Star History Chart](https://api.star-history.com/svg?repos=vndangkhoa/kv-clearnup&type=Date)](https://star-history.com/#vndangkhoa/kv-clearnup&Date)

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).
