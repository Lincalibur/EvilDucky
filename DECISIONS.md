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
    Session 5: now a **USB 2.0 plug, SHOU HAN AM 180 (LCSC C2681564)**, SMT mid-mount — JLC can assemble it.
  - *Hard constraint:* the S3 has only ONE native USB PHY; it's committed to USB-A, so USB-C
    must go via a UART bridge, not native USB.
- **Storage:** MicroSD slot (SPI, 3.3 V) retained + internal SPIFFS. SD pins: CS=GPIO41,
  MOSI=GPIO40, SCK=GPIO39, MISO=GPIO38 (firmware must use these).
- **Other confirmed parts/blocks:** LM1117-3.3 regulator; WS2812 (2020) RGB LED; auto-reset
  circuit (bridge DTR/RTS → EN/GPIO0); 2× 5.1 kΩ USB-C CC resistors; BOOT + EN buttons;
  power-OR (diode/ideal-diode) between the two VBUS sources.
- **EDA tool:** KiCad 10.0.6 (installed version; files do not open in KiCad 8). **Fab:** JLCPCB/PCBWay (TBD). **Firmware:** Arduino/ESP32 + DuckyScript.
- **License:** MIT (keep CiferTech attribution for reused firmware).
- **Board layout (v0.1, Session 5): key-shaped**, 4 layers, all parts on top. Head 36 x 26 mm with
  3 mm top chamfers; 45-degree shoulders down to an 18 mm wide shaft; overall 62 mm tall, plus the
  antenna (6 mm) above and the USB-A plug below. **USB-A plug at the tip of the shaft.** Head: ESP32-S3
  module top-left, antenna overhanging the top edge; CP2102N cluster top-right; **USB-C on the head's
  right edge**; buttons + auto-reset transistors in a row under the module; LED/pull-ups in a second
  row. Shaft: **microSD (card enters from the shaft's left edge)**, then LDO + power-OR diodes, then
  USBLC6 + caps, then the plug. Back silk: credit text on the head, **skull on the shaft**.
- **Routing:** Freerouting 2.6.0 (needs Java 25) via KiCad's Specctra DSN/SES. Both USB pairs are
  hand-routed and locked; Freerouting does the rest.

### Branch strategy (strict — never deviate)
- Flow is **`feature/*` → `development` → `main`**, and nothing else.
- **`main`** and **`development`** are **permanent** branches. `development` is the integration branch.
- All merges happen via **Pull Requests** (`feature/*` → `development`, then `development` → `main`).
- **Never commit directly to `main` or `development`**; never push any other branch shape.
- Each feature/change gets its own `feature/<name>` branch off `development`.

### Open / TBD decisions
- [ ] Headline feature beyond reference (button-select payload / stealth mode / OLED / BLE).
- [ ] Fab/assembly house (JLCPCB vs PCBWay).
- [x] ~~Exact BOM part numbers~~ — `LCSC` field on every symbol and footprint, J1 included (C2681564, Session 5).
- [ ] JLC stock: J2 (USB4105, C3020560) and D3 (WS2812B-2020, C965555) showed low/zero stock.
- [x] ~~J1 sourcing~~ — switched from the Würth USB 3.0 plug (not on LCSC) to the USB 2.0 **SHOU HAN AM 180,
      C2681564** (Session 5). The S3 only does 12 Mbps USB FS, so the USB 3.0 contacts were unused anyway.
- [ ] **Before ordering:** check J1's rotation/position in JLC's assembly preview (footprint came from
      LCSC's EasyEDA library via easyeda2kicad; CPL rotation 0). Its STEP model was misaligned, so the
      footprint uses the WRL model.
- [x] ~~**Before ordering:** CP2102N caps (C9 1µF → 4.7µF; add 100nF at VREGIN).~~ Done in Session 4.
- [ ] **Before ordering:** LM1117 dropout — ~4.6V in leaves ~1.3V headroom, about its worst case.
- [ ] **Before ordering:** WS2812B-2020 on 3.3V, below many datasheets' 3.7V minimum.
- [ ] **Before ordering:** set USB track widths for 90Ω from the fab's stackup (not tuned yet).
- [ ] **Before ordering:** verify USB-A overhang, auto-reset vs the DevKitC-1 schematic, and the
      fab's limits for U1's 0.2mm vias and J2's 0.194mm hole clearance.
- [ ] Add power flags to clear the 5 remaining ERC errors.
- [x] ~~Silkscreen image~~ — skull on the back silkscreen (25 × 17.4 mm). Check how vias under it
      print with the chosen fab (silk is clipped at any untented via).
- [ ] USB-A pair (key layout): autorouted, not hand-routed, ~45 mm from the module down the shaft,
      partly on B.Cu. Fine for 12 Mbps USB FS; review coupling/length when tuning 90Ω.
- [x] ~~Fab files stale~~ — Gerbers/drill/CPL regenerated for the key board (36.1 x 62.1 mm) in Session 5; BOM unchanged (same 40 parts, LCSC fields checked).
- [ ] 7 reference labels (C9, J1, R10, R12, R13, U2, U4) didn't fit on silk in the key layout and
      are on F.Fab; several others sit under their part bodies.

**Resolved this session:** board re-shaped as a key (user's outline, shrunk to fit) and fully re-laid out + re-routed.

### Current phase
**Phase 2/3 — schematic and key-shaped, fully routed 4-layer PCB (v0.1) in `hardware/EvilDucky/`;
not ready to order.** Schematic is connected by net labels. DRC: 0 unconnected, 0 parity issues;
16 errors (12 U1 via drill, 4 J2 hole clearance — both footprint-vs-fab-limit questions) and 3
warnings (U1 silk near the edge ×2, U1 library mismatch) remain. ERC: 5 power-flag errors. Untested on
hardware. PLAN.md still recommends proving firmware on an ESP32-S3-DevKitC before committing the board.

---

## Session log (newest first)

### Session 5 — 2026-12-11
**Decisions made / done:**
- **Board shape changed to a key** (user drew the outline; I resized it to the minimum that fits).
  Old rectangle deleted first; user's drawn key was ~35 x 60 mm head+shaft and too big/loose.
- Placement driven by U1's pin sides: USB-A pins (13/14) bottom-left -> plug at the shaft tip; SD
  pins (31-34) bottom-right -> SD in the shaft, rotated so its pad order matches with no crossings;
  UART pins (36/37) mid-right -> CP2102N beside the module, rotated 90 so UART faces U1 and USB faces J2.
- USB-C moved to the head's right edge (opening right). SD card opening on the shaft's left edge.
- Head widened 34 -> 36 mm to give the CP2102N cluster room (first route left RTS/U0RXD unrouted).
- All tracks ripped up and re-routed with Freerouting (all nets incl. both USB pairs; no hand
  routes this time). DSN boundary inset 0.3 mm so tracks keep the 0.5 mm edge clearance.
- Result: 0 unconnected, 0 parity; DRC unchanged from Session 4 (16 errors: U1 0.2 mm vias x12,
  J2 hole clearance x4; warnings: U1 silk at edge x2, U1 lib mismatch). Zones follow the new outline.
- Back silk: credit text moved to the head, skull moved to the shaft.

- Regenerated Gerbers, drill files and CPL for the key board; BOM unchanged.
- **J1 → USB 2.0 plug SHOU HAN AM 180 (LCSC C2681564)** so JLC can assemble the whole board.
  Footprint + 3D model pulled from LCSC's EasyEDA library with `easyeda2kicad` into a new project
  library `EvilDucky.pretty` / `EvilDucky.3dshapes` (project `fp-lib-table`). Shell pads renamed SH.
  It's mid-mount: board edge 3.31 mm in front of the pads, shell overhangs 15.7 mm (Würth: 15.8).
  Pin order checked against the Würth plug (VBUS on the same side). Schematic: J1 now `Connector:USB_A`;
  labels moved to the new pins; the 5 USB 3.0 no-connects removed.
- Its shell tabs sit 0.2 mm from the edge by design, so Board Setup's copper-to-edge floor is now
  0.15 mm and `EvilDucky.kicad_dru` enforces 0.5 mm everywhere except J1 (tested: a part moved near
  the edge is still flagged).
- Re-routed only the plug end. DRC/ERC unchanged (16 errors, 3 warnings / 5 power-flag errors);
  0 unconnected, 0 parity. Gerbers, drill, CPL and BOM regenerated.

**Next session starts with:** commit on `feature/kicad-schematic` (PR #2), then a JLC quote.

### Session 4 — 2026-12-02
**Decisions made / done:**
- **CP2102N decoupling fix:** C9 (`/CP_VDD`) 1µF → **4.7µF** (stays 0603; use a 10V X5R part).
  Added **C12 100nF 0603** on `VBUS_C` (VREGIN) / GND.
- C12 is placed right of C7, at the top edge, on the 0.6mm `VBUS_C` trace from J2. That puts it about 3mm upstream of
  C7 rather than right at U2 pin 7, because there's no room next to the pin. It connects to GND through its own via.
- Moved the silkscreen labels for C7 (now stacked under C12's, right of C12) and C9 (now below C9).
- ERC/DRC unchanged: 5 ERC power-flag errors; DRC 16 errors / 3 warnings, 0 unconnected, 0 parity.
- Opened PR #2 (`feature/kicad-schematic` → `development`); held the merge for a layout pass.
- **Re-laid out the board** (all tracks ripped up and re-routed):
  - Board 63.5 → **71 mm** long. ESP32-S3 module rotated to the far end, antenna out past the end.
  - The module's USB pins now face the top edge and its SD/UART pins the bottom edge, so the USB-A
    pair runs along the top and **USB-C + SD both sit on the bottom edge** (USB-C on the top edge
    would have blocked the USB-A pair).
  - CP2102N cluster above USB-C; auto-reset transistors left of it; LED cluster top-middle;
    buttons along the bottom-left; EN RC + 3V3 decoupling in the strip above the module.
  - Installed **Freerouting 2.6.0 + Temurin JRE 25** (21 was too old). DSN tweaks before routing:
    drop the F/B GND pours from the DSN, and route GND/+3V3/V5/VBUS at 0.3mm.
  - Hand-routed + locked both USB pairs first (USB-A: layer swap after U4, B.Cu run; USB-C: A-side
    pair straight up to U2, B-side pads joined under the connector).
  - Result: 0 unconnected, no new DRC errors. All reference labels on silkscreen and clear of
    pads (5 were previously on F.Fab).
- Added **CiferTech credit** to the back silkscreen ("Based on EvilDuck S3 by CiferTech",
  "github.com/cifertech/EvilDuck (MIT License)") and to README.md. Moved "EvilDucky v0.1" to the back.

- **Skull image (user's SVG, potrace line art):** too thin for silkscreen at any size that fits
  (strokes are 0.5% of the width, so the front's ~12 × 6 mm spot gives ~0.02 mm lines). Placed on
  the **back at the USB-A end, 25 mm tall × 17.4 mm wide**, mirrored to read correctly from the
  back. Strokes thickened by 0.045 mm per side to ~0.18 mm (fab minimum ~0.15 mm). Position chosen
  by scanning for the least overlap with holes/vias. It's a KiCad group named
  "Skull logo (back silk)", so it moves as one piece.
- Back credit block centred at x=136; URL line reduced to 0.8 mm text so the image fits beside it.
- **JLCPCB fab files** generated in `hardware/EvilDucky/fab/` (untracked): Gerber zip (4-layer,
  Protel names, Excellon PTH/NPTH), BOM and CPL in JLC format, for a first quote.
- **LCSC part numbers** added as an `LCSC` field to 39 schematic symbols and their PCB footprints
  (parity clean). Notable picks: U2 CP2102N-A02-GQFN28**R** C964632 (the non-R C1550553 had no
  stock), U3 TI LM1117MPX-3.3 C2866035 (kept over the cheaper AMS1117 C6186 because of the dropout
  concern), J2 C3020560, J3 C114218, U1 C2913202, SW C231329. J1 left blank (not on LCSC).
- Fab files (`fab/`) committed as a v0.1 quote snapshot. J1 sourcing deferred until ordering.

**Next session starts with:** review the new layout in the KiCad GUI, then the remaining
"Before ordering" list (LM1117 dropout first).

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
