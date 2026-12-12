<p align="right">
  🌐 <strong>English</strong> | <a href="es/getting-started.md">Español</a> · <a href="../README.md">← Back to README</a>
</p>

# 🚀 Getting Started — Cosmic Deck v1.0 (Community Edition)

Welcome to **Cosmic Deck v1.0**. In under 10 minutes you will have your Arduino running as a 45-action macro pad on Windows.

---

## 🧩 Prerequisites

- **PC:** Windows 10 or Windows 11 (64-bit) with an available USB port
- **Hardware:** **Arduino Uno**, **Arduino Nano** *(New Bootloader verified)*, or **Arduino Mega 2560** wired according to **[docs/community-wiring.md](community-wiring.md)**
- **Installer:** download **Cosmic Deck v1.0** from **[cosmicdeck.algoritmox86.com](https://cosmicdeck.algoritmox86.com/)**

> **Important:** close Arduino IDE's Serial Monitor (or any other app using the COM port) before connecting your board in Cosmic Deck.

---

## 🖥️ Step 1 — Install & Launch Cosmic Deck

Run `CosmicDeck-1.0.0-setup.exe`. No Python, Arduino IDE, or administrator privileges are required (installs per user).

When the app opens, you will see the main window:

<p align="center">
  <img src="../assets/cosmic_deck.png" alt="Cosmic Deck v1.0 Main Interface" width="750" />
</p>

### Main Areas
- **Top bar:** profile selector, `Community Edition` badge, connection status, COM port selector, refresh ports button, **Connect** button, and **Mini-Grid (PiP)** toggle.
- **Center grid (`3 × 3`):** your 9 physical buttons and the **5 spaces (layers)** underneath.
- **Right panel:** editor for the selected button (name, icon, and action).

---

## 🔌 Step 2 — Connect Your Arduino & Flash the Firmware

<p align="center">
  <img src="../assets/arduino_firmware.gif" alt="Built-in Firmware Flasher in Cosmic Deck" width="750" />
</p>

1. Connect your Arduino via USB.
2. If the port is not listed, click **Refresh Ports** and pick your `COM` port.
3. Click **Connect**.
4. **First-time setup (board without Cosmic Deck firmware):**
   - Cosmic Deck will detect that the board does not have the firmware yet and ask you to **explicitly select your board and bootloader** (Uno, Nano New Bootloader, Nano Old Bootloader, or Mega 2560) and **confirm before flashing**.
   - Canceling writes nothing to the board.
   - Confirming automatically uploads the built-in firmware (no Arduino IDE needed) and completes the connection.
5. Once the status indicator turns **Connected** (green), your macro pad is ready.

> 💡 **Tip for Arduino Nano / CH340 clones:** the CH340 USB chip cannot report which bootloader is installed. Most modern Nanos use **New Bootloader**; if upload fails, try **Old Bootloader**.

---

## 🎛️ Step 3 — Use All 5 Spaces (45 Actions per Profile)

Cosmic Deck v1.0 provides **5 spaces (layers) per profile**, turning your 9 physical buttons into **45 unique slots**:

- Click **Space 1 .. 5** (or press physical buttons **`A0` / `A1`**) to cycle layers in a **circular loop (`1 ↔ 5`)**.
- **Right-click** any space label to rename it (e.g., *Media*, *Apps*, *Editing*, *Chat*, *Shortcuts*).
- You can also assign the **Switch Layer** action (`Go to layer`, `Next layer`, or `Previous layer`) to any button.

<p align="center">
  <img src="../assets/cosmic_deck_space_2.gif" alt="Switching Spaces in Cosmic Deck" width="750" />
</p>

---

## 📁 Step 4 — Manage Profiles (Unlimited)

Create **as many profiles as you need** for different workflows (*OBS*, *Blender*, *VS Code*, *Office*):

1. **Right-click** the profile selector (top-left).
2. Choose **Create New Profile...**, **Rename Current Profile...**, or **Delete Current Profile...** *(the `default` profile is always kept as a fallback)*.
3. Each profile automatically saves all 45 buttons, space names, and icons locally (`%LOCALAPPDATA%\CosmicDeck`).

<p align="center">
  <img src="../assets/cosmic_deck_profiles.gif" alt="Profile Management in Cosmic Deck" width="750" />
</p>

---

## ⚙️ Step 5 — Configure Buttons, Icons & Macros

1. Click any button on the grid to open the **Edit Button** panel *(clicking a button in the UI only selects it for editing — it never executes its action)*.
2. Enable **Activate button**, set a name, and optionally pick an icon via **Select icon...** (built-in library or custom image).
3. Choose an **Action Type**:
   - **Keystroke / Shortcut** (`Ctrl+C`, `Win+Shift+S`, function keys, etc.)
   - **Write Text** (templates, snippets, chat messages)
   - **Media Control** (`Play / Pause`, `Stop`, `Next Track`, `Previous Track`, `Volume Up/Down`, `Mute`)
   - **Take Screenshot**
   - **Run Program** / **Open URL**
   - **Switch Layer** (`Go to layer`, `Next layer`, `Previous layer`)
   - **Macro (action sequence)**

<p align="center">
  <img src="../assets/cosmic_deck_button.gif" alt="Button Configuration in Cosmic Deck" width="750" />
</p>

### ⌨️ Macro Editor & Recorder
Selecting **Macro → Configure macro...** lets you:
- **Record live** keyboard shortcuts, text, and real delays (press **`Esc`** to stop recording; `Esc` is never saved as a step).
- **Add manual steps**, including **mouse clicks, relative movement, and scroll wheel** *(mouse actions are added manually to keep macros clean and predictable)*.
- **Stop a running macro instantly:** press physical **`Esc`** from any focused application or click **Stop macro (Esc)** in the bottom status bar.

---

## 🪟 Step 6 — Floating Mini-Grid (PiP) & System Tray

- Enable the **Mini-Grid (PiP)** toggle in the top-right bar.
- Closing the main window with `X` keeps **Cosmic Deck running in the system tray** and shows the compact floating Mini-Grid with your 9 buttons and active layer `1..5` (drag it to any corner).
- Click the **Cosmic Deck** tray icon to show or hide the main window.
- To exit completely, **right-click the tray icon → Quit**.

> **Remember:** the desktop app must remain open (or running in the system tray) for your Arduino to trigger actions.

---

## 🧪 Troubleshooting

- **No COM port appears or connection fails:**
  - Check that your USB cable carries data and that drivers (e.g., **CH340** for clones) are installed.
  - Close Arduino IDE or other tools that might hold the serial port.
- **Physical button does nothing:**
  - Make sure **Activate button** is checked and you are on the expected layer.
  - Review the `D2–D4 × D5–D7` matrix and `A0`/`A1` wiring in **[docs/community-wiring.md](community-wiring.md)**.
- **Need to abort a long macro immediately:**
  - Press physical **`Esc`** on your keyboard (works globally even if another app is focused).
- **Firmware upload fails on an Arduino Nano:**
  - Switch between **Nano (New Bootloader)** and **Nano (Old Bootloader)** in the flash target dialog and retry.
- **Updates:**
  - Cosmic Deck verifies update metadata using ECDSA signatures and notifies you when a valid update is available; clicking confirm opens the official download page in your browser (it never downloads or runs installers automatically).

---

## 💬 Help & Community

- 🔌 **DIY Pinout & Wiring:** [docs/community-wiring.md](community-wiring.md)
- 🐛 **Report Bugs / Feature Requests:** [GitHub Issues](https://github.com/Human-Technology/Cosmic-Deck-Ecosystem/issues)
- 💬 **Telegram Community:** [Join the group](https://t.me/+qKxLbYER3bM4YTJh)
- 📧 **Email Support:** contactojosesanchezdev@gmail.com
- 🌐 **Official Website:** https://cosmicdeck.algoritmox86.com/

Created by **José Sánchez (Human Technology)** — Mexico
