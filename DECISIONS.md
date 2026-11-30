# EvilDucky — Decision Log

**Purpose:** A running, per-session summary of decisions made and the current state of the
project. This is the single source of truth for "what did we decide" and "what's the latest."
**Rule: this file must be updated at the end of every session** (newest entry at the top of the
Session Log), so there's no confusion about the current state of the code/design.

---

## Current state (source of truth — keep this section up to date)

- **Project:** Custom ESP32-S3 USB Rubber Ducky ("EvilDucky"), based on CiferTech's
  open-source **EvilDuck S3** (MIT). Redrawn as my own design, not a fork.
- **Repo:** https://github.com/Lincalibur/EvilDucky
- **MCU:** ESP32-S3-WROOM-1 module (native USB HID + WiFi).
- **Headline differentiator — dual USB:**
  - **USB-A** (board-edge male) = the **native S3 USB** (GPIO19/20) → HID / attack port.
  - **USB-C** (opposite end) = **USB→UART bridge** (CH340K or CP2102N) for programming/debug.
  - *Hard constraint:* the S3 has only ONE native USB PHY; it's committed to USB-A, so USB-C
    must go via a UART bridge, not native USB.
- **Storage:** MicroSD slot (SPI, 3.3 V) retained + internal SPIFFS.
- **Other confirmed parts/blocks:** LM1117-3.3 regulator; WS2812 (2020) RGB LED; auto-reset
  circuit (bridge DTR/RTS → EN/GPIO0); 2× 5.1 kΩ USB-C CC resistors; BOOT + EN buttons;
  power-OR (diode/ideal-diode) between the two VBUS sources.
- **EDA tool:** KiCad 8. **Fab:** JLCPCB/PCBWay (TBD). **Firmware:** Arduino/ESP32 + DuckyScript.
- **License:** MIT (keep CiferTech attribution for reused firmware).

### Open / TBD decisions
- [ ] Headline feature beyond reference (button-select payload / stealth mode / OLED / BLE).
- [ ] WROOM module variant (flash/PSRAM, e.g. N8 vs N16R8).
- [ ] USB bridge chip: CH340K vs CP2102N.
- [ ] USB-A: board-edge gold-finger plug vs real USB-A connector for v1.
- [ ] Fab/assembly house.
- [ ] Exact BOM part numbers (pull from repo `EvilDuckS3-BOM.xls` + Phase 2).

### Current phase
Phase 1 complete on paper (plan written). **Next: begin PCB design** — starting with the
schematic (Phase 2 of PLAN.md). Note: PLAN.md recommends prototyping firmware on an
ESP32-S3-DevKitC before committing the PCB.

---

## Session log (newest first)

### Session 1 — 2026-11-30
**Decisions made:**
- Chose the **ESP32-S3** path over the ATmega32U4 path (want WiFi web control + single-chip HID).
- Locked the **dual-USB architecture**: USB-A = native HID port, USB-C = UART-bridge
  programming port, SD slot retained. Confirmed this is buildable given the single native USB PHY.
- Settled design approach: redraw schematic in **KiCad 8** from CiferTech's reference images
  (no editable source in their repo), substituting my own choices.
- Agreed to **de-risk firmware on a devkit first** (Phase 1) before spinning a board.
- Created **PLAN.md** (phased build plan, Phases 0–8) and this **DECISIONS.md** log.
- Decided to maintain this decision log and update it at the **end of every session**.
- Initialized git and pushed to **https://github.com/Lincalibur/EvilDucky**.

**Artifacts in repo:** `PLAN.md`, `DECISIONS.md`.

**Next session starts with:** PCB design — begin the KiCad schematic (power-OR → LM1117,
native USB on USB-A, USB-C + bridge + auto-reset + CC resistors, SD, LED, buttons).
