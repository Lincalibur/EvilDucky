# EvilDucky — Project Plan

A custom ESP32-S3 USB Rubber Ducky, based on CiferTech's open-source **EvilDuck S3**
(MIT licensed). This is a personal build for learning USB HID, firmware, and PCB design,
and for authorized security testing on hardware I own or have written permission to test.

**Base design:** https://github.com/cifertech/EvilDuck (MIT) — redrawn, not forked, so the
board is my own.

---

## Goal & differentiators

Build a working, self-designed board that improves on the reference in these ways:

- **Dual USB:** USB-A (board-edge male) is the **native S3 USB** → the HID/attack port.
  USB-C on the opposite end is a **UART-bridge programming/debug port**.
- **MicroSD slot** retained for payload storage.
- WiFi web control panel (from the S3 firmware) for remote payload trigger + OTA.

> **Architecture rule to never forget:** the S3 has **one** native USB PHY (GPIO19/20).
> It is committed to USB-A. USB-C therefore goes through a USB→UART bridge, not native USB.

---

## Success criteria (definition of done)

- [ ] Board enumerates as a USB keyboard on a host via USB-A and types a DuckyScript payload.
- [ ] Board can be flashed over USB-C (auto-reset, no button mashing) with esptool/Arduino.
- [ ] MicroSD reads/writes; payloads load from SD and/or SPIFFS.
- [ ] WiFi AP + web panel can upload and trigger a payload.
- [ ] Both USB ports can be safely plugged in without back-feeding (power-OR works).
- [ ] Fits in a custom 3D-printed enclosure.

---

## Phases

### Phase 0 — Decisions & setup  *(½ day)*
- [ ] Confirm MCU: **ESP32-S3-WROOM-1** module (module, not bare QFN, for easier assembly).
- [ ] Pick EDA tool: **KiCad 8** (free, Windows, git-friendly).
- [ ] Pick fab: **JLCPCB** or **PCBWay** (assembly service for the fine-pitch parts).
- [ ] Open the repo's `Schematic/EvilDuckS3-BOM.xls` and `S3-Schematic.jpg` as reference.
- [ ] Create a git repo for this project (firmware + hardware + docs).

### Phase 1 — Prototype firmware on a devkit FIRST  *(1–2 weeks)*
**De-risk the software before committing to a PCB.** Buy an off-the-shelf
**ESP32-S3-DevKitC** (it already has two USB ports: native + UART).
- [ ] Install Arduino IDE + ESP32 board package (or PlatformIO).
- [ ] Get a minimal native-USB HID keyboard sketch typing `STRING hello`.
- [ ] Clone/build the EvilDuck S3 firmware; get DuckyScript execution working.
- [ ] Wire a MicroSD breakout over SPI; confirm read/write + script loading.
- [ ] Bring up the WiFi AP + web control panel; trigger a payload remotely.
- [ ] Test keyboard **locale/layout** handling (US vs my target layout).
- [ ] Decide which GPIOs I'll use for SD, WS2812 LED, buttons → lock the pinout.

> Outcome: a known-good firmware + a proven pin map. Now the PCB is just packaging.

### Phase 2 — Schematic design  *(3–5 days)*
- [ ] New KiCad project; import/create symbols for S3 module, CH340K/CP2102N, SD slot.
- [ ] **Power:** USB-A VBUS and USB-C VBUS → **diode-OR / ideal-diode** → LM1117-3.3 → 3V3 rail.
      Input/output caps (10 µF), decoupling (100 nF) at every power pin.
- [ ] **Native USB (USB-A):** D+/D– (GPIO19/20) to the board-edge USB-A footprint.
- [ ] **Programming (USB-C):**
  - [ ] CH340K/CP2102N bridge; USB-C D+/D– → bridge.
  - [ ] **CC1 + CC2 each via 5.1 kΩ to GND** (USB-C power gotcha — don't skip).
  - [ ] Bridge DTR/RTS → **two-transistor auto-reset** → EN + GPIO0.
- [ ] **Buttons:** manual BOOT (GPIO0) + EN/RESET, with pull resistors (flashing fallback).
- [ ] **LED:** WS2812 (2020) on one GPIO data line.
- [ ] **SD slot:** SPI, 3.3 V, per locked pinout from Phase 1.
- [ ] Optional: TVS diode array on both USB data pairs (ESD protection).
- [ ] ERC clean; double-check strap pins (GPIO0/45/46) boot states.

### Phase 3 — PCB layout  *(4–7 days)*
- [ ] Board outline sized around USB-A edge + USB-C + SD + module; plan enclosure fit.
- [ ] **USB-A board-edge plug:** correct gold-finger geometry + 2.0 mm board thickness
      (or use a real USB-A connector for v1 if the edge-plug is risky).
- [ ] Route **USB D+/D– as 90 Ω differential pairs**, short and length-matched.
- [ ] Antenna **keep-out** under/around the S3 module antenna (no copper pour).
- [ ] Solid ground pour; decoupling caps hugging their pins.
- [ ] Set DRC to fab's min trace/via (e.g. 0.15 mm / 6 mil); route; DRC clean.
- [ ] Silkscreen: labels, port markings, version, my name/handle, MIT attribution note.
- [ ] 3D view sanity check; export Gerbers + BOM + CPL (pick-and-place).

### Phase 4 — Fabrication & assembly  *(1–3 weeks lead time)*
- [ ] Order PCBs (+ assembly for S3 module, bridge, SD slot if hand-soldering those scares me).
- [ ] Order remaining through-hole / hand-solder parts + a couple of spares of each.
- [ ] Hand-solder anything not assembled by the fab.
- [ ] **Visual + continuity check before first power-on** (shorts on VBUS/3V3/GND).

### Phase 5 — Bring-up  *(2–4 days)*
- [ ] Power via USB-C only; confirm 3.3 V rail and no magic smoke.
- [ ] Confirm bridge enumerates; flash a blink/serial test over USB-C (auto-reset works?).
- [ ] Plug USB-A into a test host; confirm HID keyboard enumerates.
- [ ] Test SD, LED, buttons, WiFi panel on real hardware.
- [ ] Plug both ports simultaneously; verify power-OR (no back-feed, nothing gets hot).
- [ ] Log every bodge/fix for a v2 netlist.

### Phase 6 — Firmware features & payloads  *(ongoing)*
- [ ] Port my locked firmware onto the real board; tune timings for my hardware.
- [ ] Build out my differentiators (button-select payload / stealth mode / OLED / BLE — TBD).
- [ ] Write + test a DuckyScript payload library for my own lab machines only.
- [ ] Confirm layout/locale correctness on each target OS I care about.

### Phase 7 — Enclosure  *(2–4 days)*
- [ ] Model a 3D-printed case around the real board (ports, SD, LED window, buttons).
- [ ] Print, fit, iterate.

### Phase 8 — Document & release  *(1–2 days)*
- [ ] README with build notes, BOM, Gerbers, firmware, and MIT attribution to CiferTech.
- [ ] Note the bodges/lessons → open a v2 issue list.

---

## BOM skeleton (fill exact values/part numbers from repo BOM + Phase 2)

| Block | Part | Notes |
|---|---|---|
| MCU | ESP32-S3-WROOM-1 (N8 / N16R8) | native USB HID + WiFi |
| Regulator | LM1117-3.3 + 10 µF caps | 5 V VBUS → 3V3 |
| USB bridge | CH340K or CP2102N | USB-C programming port |
| Auto-reset | 2× NPN (e.g. S8050/MMBT3904) + resistors | DTR/RTS → EN/GPIO0 |
| USB-C | USB-C recept + **2× 5.1 kΩ CC** | device-only, pulldowns |
| USB-A | board-edge or USB-A male recept | native USB / HID port |
| Power-OR | 2× Schottky or ideal-diode IC | prevent VBUS back-feed |
| Storage | MicroSD push-push slot | SPI, 3.3 V |
| LED | WS2812 (2020) | single data line |
| Buttons | 2× tactile (BOOT, EN) | flashing fallback |
| ESD (opt.) | TVS diode array ×2 | on USB data pairs |
| Passives | 100 nF decoupling, bulk caps, pull-ups/downs | per datasheets |

---

## Tools & software
- **EDA:** KiCad 8
- **Firmware:** Arduino IDE 1.8+ / arduino-cli / PlatformIO + ESP32 board package
- **Flash:** esptool (over USB-C UART bridge)
- **Payloads:** DuckyScript
- **Fab:** JLCPCB / PCBWay
- **Enclosure:** Fusion 360 / FreeCAD + 3D printer

---

## Key risks & mitigations
- **USB-C dead (no power):** missing 5.1 kΩ CC resistors → add them, double-check in Phase 2.
- **Won't flash:** strap-pin / auto-reset wiring → keep manual BOOT+EN buttons as fallback.
- **USB signal issues:** route D+/D– as proper 90 Ω diff pairs, keep short.
- **WiFi weak:** antenna keep-out violated → respect module keep-out zone.
- **Both ports back-feed:** no power-OR → include diode-OR / ideal diode.
- **Edge USB-A won't seat:** wrong finger geometry → use a real connector for v1 if unsure.
- **First board dead:** de-risked by proving firmware on a devkit in Phase 1 first.

---

## Legal / responsible use
A BadUSB device is only legal to use on hardware I **own** or have **explicit written
authorization** to test. Keep it to my own lab, CTFs, and authorized engagements.
Base design is MIT — keep CiferTech's attribution for reused firmware.
