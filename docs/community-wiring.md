<p align="right">
  🌐 <strong>English</strong> | <a href="es/community-wiring.md">Español</a> · <a href="../README.md">← Back to README</a>
</p>

# 🔌 DIY Wiring Guide — Cosmic Deck v1.0 (Community Edition)

This guide explains exactly how to wire your buttons to an **Arduino Uno, Nano, or Mega 2560** for **Cosmic Deck v1.0**.

> **The exact same pinout works across Arduino Uno, Nano, and Mega 2560** (all 5V logic).

🎥 **Demo video:** https://youtu.be/Pj6zKplLFqY  
📖 **Next step after wiring:** [Getting Started Guide (`getting-started.md`)](getting-started.md)

---

## 🧰 Bill of Materials

- 1 **Arduino Uno**, **Arduino Nano** *(New Bootloader verified in hardware)*, or **Arduino Mega 2560**
- **11 momentary push buttons** (tactile or mechanical switches):
  - **9 buttons** for the `3 × 3` main matrix
  - **2 auxiliary buttons** to navigate across the 5 layers (`Previous layer` / `Next layer`)
- Jumper wires / breadboard / DIY PCB
- Data-capable USB cable (avoid charge-only cables)
- *(Optional)* **9 × 1N4148 diodes** if you want anti-ghosting for simultaneous multi-key presses (not required for normal single-button presses)

> **No external resistors needed:** the firmware enables internal `INPUT_PULLUP` resistors on the Arduino. **Never connect any button to `5V`.**

---

## 📌 Official Pinout (Community Firmware v1.0)

### 1. Main `3 × 3` Matrix (9 Programmable Buttons)

The 9 main buttons do **NOT** connect to `GND`: each button bridges its **Row pin** (`OUTPUT`) and its **Column pin** (`INPUT_PULLUP`).

| Group | Arduino Pins |
| --- | --- |
| **Rows** | Row 1 → **`D2`** · Row 2 → **`D3`** · Row 3 → **`D4`** |
| **Columns** | Col 1 → **`D5`** · Col 2 → **`D6`** · Col 3 → **`D7`** |

#### Exact Button ↔ Pin Mapping

| Button in App | Row Pin | Column Pin |
| --- | --- | --- |
| **Button 1** (top-left) | `D2` | `D5` |
| **Button 2** (top-center) | `D2` | `D6` |
| **Button 3** (top-right) | `D2` | `D7` |
| **Button 4** (middle-left) | `D3` | `D5` |
| **Button 5** (center) | `D3` | `D6` |
| **Button 6** (middle-right) | `D3` | `D7` |
| **Button 7** (bottom-left) | `D4` | `D5` |
| **Button 8** (bottom-center) | `D4` | `D6` |
| **Button 9** (bottom-right) | `D4` | `D7` |

---

### 2. Layer Navigation Buttons (2 Auxiliary Buttons)

The 2 auxiliary buttons **DO** connect directly between their pin and **`GND`** (digital input using internal `INPUT_PULLUP`).

| Function | Arduino Pin | Wiring |
| --- | --- | --- |
| **Previous layer** (circular loop `1 → 5`) | **`A0`** | Between `A0` and **`GND`** |
| **Next layer** (circular loop `5 → 1`) | **`A1`** | Between `A1` and **`GND`** |

> 💡 Pins `A0` and `A1` are used as **digital inputs**. Both auxiliary buttons share the board's common **`GND`**.

---

## 🖼️ Per-Board Wiring Diagrams

> ⚠️ **Electrical safety:** always disconnect the Arduino from USB before making or changing any wiring.

### Arduino Uno
<p align="center">
  <img src="../assets/uno.png" alt="Arduino Uno Wiring Diagram — Cosmic Deck v1.0" width="680" />
</p>

### Arduino Nano
<p align="center">
  <img src="../assets/nano.png" alt="Arduino Nano Wiring Diagram — Cosmic Deck v1.0" width="680" />
</p>

### Arduino Mega 2560
<p align="center">
  <img src="../assets/mega.png" alt="Arduino Mega 2560 Wiring Diagram — Cosmic Deck v1.0" width="680" />
</p>

---

## ✅ Expected Behavior

With 5 layers managed by Cosmic Deck on your PC, your 9 physical buttons unlock **45 actions per profile**:

1. **Press any of the 9 matrix buttons (`D2–D4 × D5–D7`):** triggers the action assigned to that slot on the active layer.
2. **Press `A0`:** switches to the previous layer (circular loop `1 → 5`).
3. **Press `A1`:** switches to the next layer (circular loop `5 → 1`).

Both the main window and the floating **Mini-Grid (PiP)** always show the active layer.

---

## 🛠️ Wiring Troubleshooting

- **A matrix button does not respond:**
  - Double-check that its two terminals go to the **Row (`D2/D3/D4`) and Column (`D5/D6/D7`)** pins (and **not** to `GND`).
  - On 4-pin tactile switches, connect two diagonally opposite pins to ensure they close when pressed.
- **`A0` / `A1` do not switch layers:**
  - Verify they are wired between `A0`/`A1` and **`GND`** (never `5V`).
  - Ensure Cosmic Deck is connected to the COM port and no other program (like Arduino IDE Serial Monitor) is holding the port open.
- **Wrong button triggers:**
  - Check that rows and columns are not swapped (`D2–D4` are rows, `D5–D7` are columns).
- **Phantom presses or bouncing:**
  - Inspect solder joints and avoid loose or overly long jumper wires; the firmware already applies a `50 ms` debounce.
- **Windows does not show a COM port:**
  - Confirm you are using a data USB cable.
  - For clone boards using a **CH340** USB-to-serial chip, install the Windows CH340 driver and reconnect.

---

## 🚀 Next Step

Once your hardware is wired, continue to **[docs/getting-started.md](getting-started.md)** to install Cosmic Deck v1.0, flash the firmware in one click, and create your first profiles and macros.
