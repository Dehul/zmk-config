# Wireless Sofle Split Keyboard — ZMK Firmware & Buyer's Guide

This repository contains the [ZMK Firmware](https://zmk.dev/) configuration for this wireless **Sofle** split ergonomic mechanical keyboard.

---

## Hardware & Firmware Features

- **Microcontrollers:** 2× `nice!nano v2` (nRF52840, USB-C, Bluetooth Low Energy)
- **Layout:** Split 58-key ortholinear column-staggered (Sofle)
- **Displays:** Dual OLED screens showing active layer, connection status, and battery levels for **both** halves
- **Rotary Encoders:** Dual EC11 knobs (volume/mute on the left, media/scrolling on the right)
- **Lighting:** WS2812 RGB underglow with auto-off on idle
- **Connectivity:**
  - Wireless Bluetooth (up to **5 saved devices**)
  - Wired USB-C (plugging in the **left** half sends keystrokes over USB and charges the battery; the right half communicates wirelessly with the left half)
- **Power Management:**
  - **5 minutes idle:** RGB underglow turns off automatically to save battery
  - **15 minutes idle:** Enters deep sleep (press any key to wake)
  - Physical power switches on each half for travel/storage

---

## Quick Start

### 1. Power On & Charge
- Flip the power switch **ON** on both the left and right halves.
- To charge either half, plug a USB-C cable into it. *(Note: do **not** connect a TRRS cable between the halves — this is a fully wireless ZMK build.)*

### 2. Pair via Bluetooth
1. On your computer, phone, or tablet, open Bluetooth settings.
2. Hold **`RAISE`** (right thumb key) and press **`1`** (`BT 1`) on the top-left row to select Bluetooth profile 1.
   - If profile 1 was previously paired to another device, hold **`RAISE`** and press **`ESC`** (`BT CLR`) first to clear it.
3. Look for **`Sofle`** in your device's Bluetooth list and pair.

### 3. Switch Between Devices
Hold **`RAISE`** and press **`1`**, **`2`**, **`3`**, **`4`**, or **`5`** to switch between up to 5 paired Bluetooth devices.

---

## Keymap & Layers

The keyboard has **4 layers**:
- **Default (`BASE`):** Standard typing, navigation arrows, and media encoders
- **Lower (`LOWER`):** Hold the left inner thumb key for `F1–F12`, numbers, and programming symbols
- **Raise (`RAISE`):** Hold the right inner thumb key for Bluetooth profiles, navigation cluster, and clipboard shortcuts
- **Adjust (`ADJUST`):** Hold **`LOWER` + `RAISE`** together for Bluetooth controls, RGB underglow, and external power toggle

### Layer 0 — Default
```text
┌─────┬─────┬─────┬─────┬─────┬─────┐               ┌─────┬─────┬─────┬─────┬─────┬─────┐
│ ESC │  1  │  2  │  3  │  4  │  5  │               │  6  │  7  │  8  │  9  │  0  │BSPC │
├─────┼─────┼─────┼─────┼─────┼─────┤               ├─────┼─────┼─────┼─────┼─────┼─────┤
│ TAB │  Q  │  W  │  E  │  R  │  T  │               │  Y  │  U  │  I  │  O  │  P  │ DEL │
├─────┼─────┼─────┼─────┼─────┼─────┤               ├─────┼─────┼─────┼─────┼─────┼─────┤
│SHIFT│  A  │  S  │  D  │  F  │  G  │               │  H  │  J  │  K  │  L  │  ;  │ENTER│
├─────┼─────┼─────┼─────┼─────┼─────┼─────┐   ┌─────┼─────┼─────┼─────┼─────┼─────┼─────┤
│CTRL │  Z  │  X  │  C  │  V  │  B  │MUTE │   │PLAY │  N  │  M  │  ↑  │  ,  │  .  │  '  │
└─────┴─────┼─────┼─────┼─────┼─────┼─────┤   ├─────┼─────┼─────┼─────┼─────┼─────┴─────┘
            │  `  │ ALT │ GUI │LOWER│SPACE│   │SPACE│RAISE│  ←  │  ↓  │  →  │
            └─────┴─────┴─────┴─────┴─────┘   └─────┴─────┴─────┴─────┴─────┘
```
- **Left Encoder:** Turn = Volume Down / Up · Press = Mute
- **Right Encoder:** Turn = Next / Previous Track · Press = Play / Pause

### Layer 1 — Lower (Hold `LOWER`)
```text
┌─────┬─────┬─────┬─────┬─────┬─────┐               ┌─────┬─────┬─────┬─────┬─────┬─────┐
│     │ F1  │ F2  │ F3  │ F4  │ F5  │               │ F6  │ F7  │ F8  │ F9  │ F10 │ F11 │
├─────┼─────┼─────┼─────┼─────┼─────┤               ├─────┼─────┼─────┼─────┼─────┼─────┤
│  `  │  1  │  2  │  3  │  4  │  5  │               │  6  │  7  │  8  │  9  │  0  │ F12 │
├─────┼─────┼─────┼─────┼─────┼─────┤               ├─────┼─────┼─────┼─────┼─────┼─────┤
│     │  !  │  @  │  #  │  $  │  %  │               │  ^  │  &  │  *  │  (  │  )  │  |  │
├─────┼─────┼─────┼─────┼─────┼─────┼─────┐   ┌─────┼─────┼─────┼─────┼─────┼─────┼─────┤
│     │  =  │  -  │  +  │  {  │  }  │     │   │     │  [  │  ]  │  ;  │  :  │  \  │     │
└─────┴─────┼─────┼─────┼─────┼─────┼─────┤   ├─────┼─────┼─────┼─────┼─────┼─────┴─────┘
            │     │     │     │     │     │   │     │     │     │     │     │
            └─────┴─────┴─────┴─────┴─────┘   └─────┴─────┴─────┴─────┴─────┘
```
- **Left Encoder:** Volume Down / Up
- **Right Encoder:** Page Up / Page Down

### Layer 2 — Raise (Hold `RAISE`)
```text
┌─────┬─────┬─────┬─────┬─────┬─────┐               ┌─────┬─────┬─────┬─────┬─────┬─────┐
│BTCLR│ BT1 │ BT2 │ BT3 │ BT4 │ BT5 │               │     │     │     │     │     │     │
├─────┼─────┼─────┼─────┼─────┼─────┤               ├─────┼─────┼─────┼─────┼─────┼─────┤
│     │ INS │PSCRN│MENU │     │     │               │PGUP │     │  ↑  │     │     │     │
├─────┼─────┼─────┼─────┼─────┼─────┤               ├─────┼─────┼─────┼─────┼─────┼─────┤
│     │ ALT │CTRL │SHIFT│     │CAPS │               │PGDN │  ←  │  ↓  │  →  │ DEL │BSPC │
├─────┼─────┼─────┼─────┼─────┼─────┼─────┐   ┌─────┼─────┼─────┼─────┼─────┼─────┼─────┤
│     │UNDO │ CUT │COPY │PASTE│     │     │   │     │     │     │     │     │     │     │
└─────┴─────┼─────┼─────┼─────┼─────┼─────┤   ├─────┼─────┼─────┼─────┼─────┼─────┴─────┘
            │     │     │     │     │     │   │     │     │     │     │     │
            └─────┴─────┴─────┴─────┴─────┘   └─────┴─────┴─────┴─────┴─────┘
```
- **Left Encoder:** Volume Down / Up
- **Right Encoder:** Page Up / Page Down

### Layer 3 — Adjust (Hold `LOWER` + `RAISE`)
| Row | Col 1 (`ESC` col) | Col 2 (`1` col) | Col 3 (`2` col) | Col 4 (`3` col) | Col 5 (`4` col) | Col 6 (`5` col) |
|---|---|---|---|---|---|---|
| **Row 1** | `BT CLR` | `BT 1` | `BT 2` | `BT 3` | `BT 4` | `BT 5` |
| **Row 2** | `EXT PWR` (toggle OLED/RGB power) | `RGB Hue -` | `RGB Hue +` | `RGB Sat -` | `RGB Sat +` | `RGB Effect` |
| **Row 3** | — | `RGB Bright -` | `RGB Bright +` | — | — | — |
| **Row 4** | — | `RGB Speed -` | `RGB Speed +` | — | — | — |

---

## Customising Your Keymap

You do **not** need to install any build tools locally — GitHub Actions builds the firmware automatically in the cloud.

### Option A — Visual Keymap Editor (Easiest)
1. **Fork** this repository to your own GitHub account.
2. Enable GitHub Actions on your fork (open the **Actions** tab and click **I understand my workflows, go ahead and enable them**).
3. Open [Nick Coutsos's ZMK Keymap Editor](https://nickcoutsos.github.io/keymap-editor/) and connect it to your forked repository.
4. Edit any keys visually and click **Save** — this commits your changes and automatically starts a firmware build.

### Option B — Edit Files Directly
- Keymap: `config/sofle.keymap`
- Features & power settings (RGB, OLED, sleep timeouts): `config/sofle.conf`
- Build targets: `build.yaml`

Commit and push your changes to trigger the GitHub Actions workflow.

---

## Building & Flashing Firmware

### 1. Download the Built Firmware
1. Go to the **Actions** tab of your GitHub repository.
2. Click the latest green **Build ZMK firmware** run (or click **Run workflow** to trigger one manually; builds take ~2–3 minutes).
3. Under **Artifacts**, download **`firmware`** and unzip it. You will see three files:
   - `sofle_left-nice_nano_v2-zmk.uf2`
   - `sofle_right-nice_nano_v2-zmk.uf2`
   - `settings_reset-nice_nano_v2-zmk.uf2`

### 2. Flash Each Half
1. Plug the **left half** into your computer via USB-C.
2. **Double-tap the reset button** on the left half — a USB drive named **`NICENANO`** will appear on your computer.
3. Drag and drop **`sofle_left-nice_nano_v2-zmk.uf2`** onto the `NICENANO` drive.
   - The drive will automatically disconnect once flashing finishes (~5 seconds). *(Windows/macOS may show a "disk not ejected properly" notice — this is normal.)*
4. Unplug the left half, plug in the **right half**, double-tap its reset button, and drag **`sofle_right-nice_nano_v2-zmk.uf2`** onto `NICENANO`.

> **Tip:** For simple keymap changes, you usually only need to re-flash the **left half** (the central half). Flash both halves whenever you update ZMK versions or change split/hardware settings.

---

## Troubleshooting

### The two halves aren't talking to each other (Factory Reset)
If the right half stops registering keypresses or loses sync with the left half:
1. Flash **`settings_reset-nice_nano_v2-zmk.uf2`** onto **both** halves (left, then right).
2. Flash **`sofle_left-nice_nano_v2-zmk.uf2`** onto the left half and **`sofle_right-nice_nano_v2-zmk.uf2`** onto the right half.
3. Turn both halves on next to each other (or press reset on both at the same time) — they will automatically re-pair within a few seconds.
4. Re-pair the keyboard to your computer's Bluetooth.

### Keyboard won't pair with a new computer
- Switch to an unused Bluetooth profile (`RAISE` + `1`–`5`), or clear the current profile with `RAISE` + `ESC` (`BT CLR`).
- Remove any old `Sofle` entry from your computer's Bluetooth settings before re-pairing.

### Battery drains faster than expected
- RGB underglow uses significantly more battery than the keyboard itself. Toggle external power off with **`LOWER` + `RAISE` + `TAB`** (`EXT PWR`) when you don't need RGB/OLEDs, or turn the physical power switches off when travelling.

### Useful Links
- [ZMK Documentation](https://zmk.dev/docs)
- [ZMK Keycodes Reference](https://zmk.dev/docs/keymaps/list-of-keycodes)
- [ZMK Visual Keymap Editor](https://nickcoutsos.github.io/keymap-editor/)
