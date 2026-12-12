<p align="center">
  <img src="assets/cosmic-deck-logo.svg" alt="Cosmic Deck Logo" width="110" />
</p>

<h1 align="center">Cosmic Deck</h1>

<p align="center">
  <strong>Turn your Arduino into a 45-action macro pad for Windows — free, visual, and no coding required.</strong>
</p>

<p align="center">
  🌐 <strong>English</strong> | <a href="README.es.md">Español</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Version-1.0.0-4D9FFF?style=flat-square" alt="Version 1.0.0" />
  <img src="https://img.shields.io/badge/Edition-Community%20(Free)-22C55E?style=flat-square" alt="Community Edition" />
  <img src="https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011%20x64-0078D6?style=flat-square" alt="Windows 10/11 x64" />
  <img src="https://img.shields.io/badge/Hardware-Arduino%20Uno%20%C2%B7%20Nano%20%C2%B7%20Mega-00979D?style=flat-square" alt="Arduino Compatible" />
</p>

<p align="center">
  <a href="https://cosmicdeck.algoritmox86.com/">🌐 Official Website &amp; Download</a> ·
  <a href="docs/getting-started.md">🚀 Getting Started</a> ·
  <a href="docs/community-wiring.md">🔌 DIY Wiring Guide</a> ·
  <a href="https://youtu.be/Pj6zKplLFqY">🎥 Demo Video</a> ·
  <a href="https://t.me/+qKxLbYER3bM4YTJh">💬 Telegram</a>
</p>

---

## 🎯 What is Cosmic Deck?

**Cosmic Deck** is a desktop application for **Windows 10 and Windows 11 (64-bit)** that turns a standard **Arduino Uno, Nano, or Mega** into a full-featured productivity macro pad for developers, video editors, streamers, designers, and power users.

Most macro pad solutions force you to pick one extreme:
- **Closed ecosystems:** polished software, but locked into expensive proprietary hardware.
- **Standalone DIY sketches:** affordable hardware, but no visual editor, profiles, macros, or smooth desktop workflow.

**Cosmic Deck bridges both worlds:** a clean desktop app (English & Spanish) paired with affordable Arduino hardware you can build yourself with 9 push buttons.

<p align="center">
  <img src="assets/cosmic_deck.png" alt="Cosmic Deck v1.0 Main Interface" width="760" />
</p>

---

## ✨ What's Included in Cosmic Deck v1.0 (Community Edition)

**Free for personal and commercial use.**

| Feature | Description |
| --- | --- |
| 🎮 **9 Buttons × 5 Layers (45 actions/profile)** | 3×3 physical button matrix with 5 PC-managed layers and circular `1 ↔ 5` navigation via `A0`/`A1` or software. |
| ⌨️ **Visual Macro Editor & Native Recorder** | Step-by-step editor + live recorder for keyboard, text, and real delays; manual mouse steps (click, relative move, scroll wheel). |
| 🛑 **Global Instant Cancel (`Esc`)** | Stop any running macro immediately with `Esc` (even when another app is focused) or the *Stop* button, leaving no stuck keys. |
| ⚡ **Built-in Actions** | Keyboard shortcuts, text typing, media control (Play/Pause, Stop, Next/Prev track, Volume, Mute), launch apps/URLs, and screenshots. |
| 🔄 **Built-in Firmware Flasher (No Arduino IDE)** | Flash the official firmware right from the app with explicit board & bootloader selection (compatible with CH340 clones). |
| 🪟 **Floating Mini-Grid (PiP) & System Tray** | Keep a compact floating overlay showing your 9 buttons and active layer while the app runs in the system tray. |
| 🎨 **Unlimited Profiles & Custom Icons** | Create, rename, and delete local JSON profiles with automatic backups, built-in icon library, and custom icons. |
| 🌍 **Bilingual & Secure Updates** | Full **English and Spanish** UI; ECDSA-signed update checks that open the official download page manually (never downloads/runs installers silently). |

> **Runtime note:** Cosmic Deck v1.0 requires the desktop application to remain open (or minimized to the system tray) to execute actions and manage layers.

---

## 🔌 Supported Hardware & Wiring

### Hardware-Verified Boards (v1.0)
- ✅ **Arduino Uno** (ATmega328P)
- ✅ **Arduino Nano** (ATmega328P — *New Bootloader*)
- ✅ **Arduino Mega 2560**

> *Note on Arduino Nano (Old Bootloader):* selectable in the built-in flasher, pending dedicated physical verification.

### Pinout Overview (9-Button Matrix + Layer Navigation)
- **3×3 Matrix:** Rows `D2`, `D3`, `D4` · Columns `D5`, `D6`, `D7`
- **Layer Navigation (circular `1 ↔ 5`):** `A0` (Previous layer) · `A1` (Next layer)

👉 See the full pinout tables and per-board diagrams in **[docs/community-wiring.md](docs/community-wiring.md)**.

<p align="center">
  <img src="assets/arduino_firmware.gif" alt="Built-in Firmware Flasher in Cosmic Deck" width="640" />
</p>

---

## 🚀 Quick Start (~10 Minutes)

1. **Download and install** Cosmic Deck v1.0 for Windows 10/11 x64 from **[cosmicdeck.algoritmox86.com](https://cosmicdeck.algoritmox86.com/)**.
2. **Wire your buttons** following **[docs/community-wiring.md](docs/community-wiring.md)**.
3. **Plug in your Arduino** via USB and select its COM port in the app.
4. **Flash the firmware** directly inside Cosmic Deck (no Arduino IDE required).
5. **Configure your profiles, icons, and macros** across all 5 layers.

📖 Full step-by-step guide: **[docs/getting-started.md](docs/getting-started.md)**.

### System Requirements
- **Official v1.0 OS:** Windows 10 / Windows 11 (64-bit) — *Linux is experimental/preview; macOS is out of v1.0 scope*
- **USB Port:** USB 2.0 or higher
- **RAM:** 2 GB minimum (4 GB recommended)
- **Simultaneous Devices:** 1 Arduino per session

---

## 🧭 Transparent Scope: Out of v1.0

To keep v1.0 focused, stable, and predictable, the following are **not included in this release**:
- Pro Edition / RP2040 hardware (**Cosmic Pad Pro**) and standalone HID mode without the desktop app
- Rotary encoders
- Third-party plugins / marketplace
- System Command execution, Anti-AFK (Mouse Jiggler), and Pomodoro
- Multiple simultaneous devices and cloud profile sync

---

## 🗺️ Future Roadmap (Post-v1.0)

No fixed dates committed until real validation is complete:
- [ ] **3D-printable enclosures (STL)** and assembly guides for 9-button cases (Nano / Uno / Mega)
- [ ] **Windows Authenticode code signing**
- [ ] **Formal Linux packaging** (currently experimental preview)
- [ ] **Cosmic Pad Pro (RP2040) hardware research** with standalone HID mode & encoders ([vision video](https://youtu.be/4u1hUAh1izE))

---

## 📂 Repository Contents

This repository is the **public documentation and community hub** for the Cosmic Deck ecosystem. **It does not contain the desktop application source code.**

```text
Cosmic-Deck-Ecosystem/
├── README.md                     # Overview (English — default)
├── README.es.md                  # Overview (Spanish)
├── docs/
│   ├── getting-started.md        # Installation & first steps (EN)
│   ├── community-wiring.md       # DIY wiring guide & diagrams (EN)
│   └── es/
│       ├── getting-started.md    # Guía de inicio rápido (ES)
│       └── community-wiring.md   # Guía de cableado DIY (ES)
└── assets/                       # Logo, screenshots, GIFs & wiring diagrams
```

### License & Sustainability
Cosmic Deck is an independent project created by **José Sánchez**.
- **Community Edition is free** for both personal and commercial use under the included EULA.
- The desktop application and compiled firmware binaries are proprietary (no redistribution or reverse engineering).
- All DIY documentation in this repository is public, and your Arduino hardware remains 100% yours and reusable.

If you find Cosmic Deck useful and want to support ongoing development (and upcoming 3D cases / releases):
- ☕ **[Support on Ko-fi](https://ko-fi.com/josesanchezhuman)**

---

## 💬 Support, Community & Bug Reports

- 🐛 **Report a bug or request a feature:** open an [Issue in this repository](https://github.com/Human-Technology/Cosmic-Deck-Ecosystem/issues)
- 💬 **Telegram Community:** [Join the group](https://t.me/+qKxLbYER3bM4YTJh)
- 📧 **Email Support:** contactojosesanchezdev@gmail.com
- 🌐 **Official Website:** https://cosmicdeck.algoritmox86.com/

---

## 🛠️ Technologies & Credits

- **[PySide6 (Qt for Python)](https://www.qt.io/qt-for-python)** — Desktop GUI framework
- **[Phosphor Icons](https://phosphoricons.com/)** — Icon library
- **[Arduino CLI](https://arduino.github.io/arduino-cli/)** — AVR board firmware uploader

<p align="center">
  Created by <strong>José Sánchez (Human Technology)</strong> — Mexico
</p>
