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
- **MCU:** ESP32-S3-WROOM-1-**N16R8** module (native USB HID + WiFi; 16MB flash, 8MB PSRAM).
  *Note:* octal PSRAM (R8) reserves GPIO35/36/37 — don't use them for I/O.
- **Headline differentiator — dual USB:**
  - **USB-A** (board-edge male) = the **native S3 USB** (GPIO19/20) → HID / attack port.
  - **USB-C** (opposite end) = **USB→UART bridge (CP2102N)** for programming/debug.
  - **USB-A built as a standard USB-A male connector** (not board-edge gold-finger, for v1).
  - *Hard constraint:* the S3 has only ONE native USB PHY; it's committed to USB-A, so USB-C
    must go via a UART bridge, not native USB.
- **Storage:** MicroSD slot (SPI, 3.3 V) retained + internal SPIFFS. SD pins: CS=GPIO41,
  MOSI=GPIO40, SCK=GPIO39, MISO=GPIO38 (firmware must use these).
- **Other confirmed parts/blocks:** LM1117-3.3 regulator; WS2812 (2020) RGB LED; auto-reset
  circuit (bridge DTR/RTS → EN/GPIO0); 2× 5.1 kΩ USB-C CC resistors; BOOT + EN buttons;
  power-OR (diode/ideal-diode) between the two VBUS sources.
- **EDA tool:** KiCad 10.0.6 (installed version; files do not open in KiCad 8). **Fab:** JLCPCB/PCBWay (TBD). **Firmware:** Arduino/ESP32 + DuckyScript.
- **License:** MIT (keep CiferTech attribution for reused firmware).

### Branch strategy (strict — never deviate)
- Flow is **`feature/*` → `development` → `main`**, and nothing else.
- **`main`** and **`development`** are **permanent** branches. `development` is the integration branch.
- All merges happen via **Pull Requests** (`feature/*` → `development`, then `development` → `main`).
- **Never commit directly to `main` or `development`**; never push any other branch shape.
- Each feature/change gets its own `feature/<name>` branch off `development`.

### Open / TBD decisions
- [ ] Headline feature beyond reference (button-select payload / stealth mode / OLED / BLE).
- [ ] Fab/assembly house (JLCPCB vs PCBWay).
- [ ] Exact BOM part numbers (pull from repo `EvilDuckS3-BOM.xls` + finalize in KiCad).
- [x] ~~**Before ordering:** CP2102N caps (C9 1µF → 4.7µF; add 100nF at VREGIN).~~ Done in Session 4.
- [ ] **Before ordering:** LM1117 dropout — ~4.6V in leaves ~1.3V headroom, about its worst case.
- [ ] **Before ordering:** WS2812B-2020 on 3.3V, below many datasheets' 3.7V minimum.
- [ ] **Before ordering:** set USB track widths for 90Ω from the fab's stackup (not tuned yet).
- [ ] **Before ordering:** verify USB-A overhang, auto-reset vs the DevKitC-1 schematic, and the
      fab's limits for U1's 0.2mm vias and J2's 0.194mm hole clearance.
- [ ] Add power flags to clear the 5 remaining ERC errors.

**Resolved this session:** CP2102N decoupling — C9 = 4.7µF on VDD, new C12 = 100nF on VREGIN.

### Current phase
**Phase 2/3 — first-pass schematic and routed 4-layer PCB in `hardware/EvilDucky/`; not ready to
order.** Schematic is connected by net labels. DRC: 0 unconnected, 0 parity issues; 16 errors
(12 U1 via drill, 4 J2 hole clearance) and 3 warnings remain. ERC: 5 power-flag errors. Untested on
hardware. PLAN.md still recommends proving firmware on an ESP32-S3-DevKitC before committing the board.

---

## Session log (newest first)

### Session 4 — 2026-12-02
**Decisions made / done:**
- **CP2102N decoupling fix:** C9 (`/CP_VDD`) 1µF → **4.7µF** (stays 0603; use a 10V X5R part).
  Added **C12 100nF 0603** on `VBUS_C` (VREGIN) / GND.
- C12 is placed right of C7, at the top edge, on the 0.6mm `VBUS_C` trace from J2. That puts it about 3mm upstream of
  C7 rather than right at U2 pin 7, because there's no room next to the pin. It connects to GND through its own via.
- Moved the silkscreen labels for C7 (now stacked under C12's, right of C12) and C9 (now below C9).
- ERC/DRC unchanged: 5 ERC power-flag errors; DRC 16 errors / 3 warnings, 0 unconnected, 0 parity.

**Next session starts with:** the remaining "Before ordering" list above (LM1117 dropout first).

### Session 3 — 2026-11-30
**Decisions made / done:**
- Merged PR #1 into `development`; created `feature/kicad-schematic`.
- Entered the schematic in KiCad (39 parts) and laid out a 63.5 × 30 mm board, all parts on top,
  antenna overhanging the top edge.
- **4-layer board:** signals + GND fill on top/bottom, GND plane, +3V3 plane.
- **Moved SD to GPIO38–41** (was GPIO10–13): shorter routes; GPIO39–41 are also JTAG pins.
- Renamed USB nets to `USB_D_P/_N` and `USBC_D_P/_N` so KiCad treats them as pairs.
- USB-A footprint is a USB 3.0 plug (Würth 692112030100); SuperSpeed pins unused.
- Added CP2102N VBUS divider (R11 22.1k / R12 47.5k) and RSTb pull-up (R13 1k).
- Tracks came from a custom autorouter (USB-C pair's main run by hand) — review before ordering.

**Next session starts with:** the CP2102N capacitor fix, then the "Before ordering" list above.

### Session 2 — 2026-11-30
**Decisions made:**
- Adopted a **strict branch strategy**: `feature/*` → `development` → `main`, PRs only.
  `development` and `main` are permanent; never commit directly to them (see Current state above).
- Created and pushed the permanent **`development`** branch.
- This change was made on `feature/branch-strategy-docs` and PR'd into `development`
  (first use of the new workflow).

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
- Locked part choices: **ESP32-S3-WROOM-1-N16R8**, **CP2102N** bridge, **standard USB-A connector**.
- Started Phase 2: wrote **`hardware/SCHEMATIC_PLAN.md`** — confirmed BOM, ESP32-S3 pin
  assignment map, and net-by-net plan for power-OR, native USB, USB-C+CP2102N, auto-reset
  (copy from DevKitC-1), SD, WS2812 LED, and buttons.

**Artifacts in repo:** `PLAN.md`, `DECISIONS.md`, `hardware/SCHEMATIC_PLAN.md`.

**Next session starts with:** enter `hardware/SCHEMATIC_PLAN.md` into KiCad 8, run ERC, then
assign footprints and move to PCB layout (Phase 3). Decide the headline differentiator feature.
