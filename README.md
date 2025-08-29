# ReactionTrainer.lua

A Lua telemetry script for **EdgeTX/OpenTX radios** (tested on Radiomaster MT12) that simulates an NHRA drag racing **Christmas Tree** to practice **reaction times**.

## ✨ Features
- **Two tree modes**:
  - **PRO Tree** – all ambers flash together, then green + beep.
  - **Sportsman Tree** – ambers drop one-by-one every 0.50s (real timing), then green + beep.
- **SB momentary toggle** between PRO and SPORT modes.
- **SC staging/launch**:
  - Hold **SC** to stage.
  - Random delay (1.5–3.5s).
  - Tree sequence runs.
  - Release **SC** at green → reaction time is measured.
- **Voice feedback**: reaction time spoken in milliseconds.
- **On-screen display**:
  - Last & Best reaction times.
  - Compact tree diagram on the right side.
  - Current mode shown at the top-right.
- **Foul start detection**: releasing SC before the tree finishes flashes **FOUL**.

## 📂 Installation
1. Copy `ReactionTrainer.lua` to your radio SD card:
   ```
   /SCRIPTS/TELEMETRY/ReactionTrainer.lua
   ```
2. Reboot the radio.
3. Assign the script to a telemetry **Display screen**.

## 🎮 How to Use
1. **SB** (momentary) toggles **PRO ⇄ SPT** modes.  
2. **Hold SC** to stage.  
3. Wait for the **random delay** (1.5–3.5s).  
4. **Watch the tree**:
   - PRO: all ambers flash, then green + beep.
   - SPORT: ambers step every 0.50s, then green + beep.
5. **Release SC** at green → your time is shown and spoken (ms).

## 🛠️ Requirements
- Tested on **Radiomaster MT12** (EdgeTX 2.11).

## 📜 License
MIT © 2025
