# EvilDucky — Schematic Plan (Phase 2 start)

Net-by-net design for the KiCad schematic. Enter each block below as a sheet/section.
Confirmed part choices (Session 2): **standard USB-A connector**, **CP2102N** bridge,
**ESP32-S3-WROOM-1-N16R8** module.

> **Pin rule for N16R8:** the octal PSRAM uses **GPIO35/36/37** internally, and flash uses
> GPIO26–32 — never route your own signals there. USB is fixed to GPIO19/20. The map below
> already respects this.

---

## Confirmed functional BOM

| Ref | Part | Notes |
|---|---|---|
| U1 | ESP32-S3-WROOM-1-**N16R8** | native USB HID + WiFi; 16MB flash, 8MB PSRAM |
| U2 | **CP2102N** (QFN-28) | USB-C → UART bridge, programming/serial |
| U3 | **LM1117-3.3** | 5V → 3.3V LDO |
| U4 | **USBLC6-2SC6** (optional) | ESD protection on USB data pairs |
| J1 | USB-A **male connector** | native USB / HID attack port |
| J2 | USB-C receptacle (device) | programming port |
| J3 | MicroSD push-push slot | SPI, 3.3V |
| D1,D2 | Schottky (e.g. SS14 / B5819W) | VBUS power-OR (or an ideal-diode IC) |
| D3 | WS2812 (2020) | addressable RGB LED, powered from 3V3 |
| Q1,Q2 | NPN (MMBT3904) | auto-reset circuit |
| SW1 | Tactile — **BOOT** | GPIO0 |
| SW2 | Tactile — **EN/RESET** | EN pin |
| SW3 | Tactile — **USER** (optional) | GPIO14, future payload-select feature |
| — | Passives | see each block |

---

## Power rails

Nets: `VBUS_A`, `VBUS_C`, `V5`, `+3V3`, `GND`.

- `J1` (USB-A) VBUS → **D1** (Schottky) → `V5`
- `J2` (USB-C) VBUS → **D2** (Schottky) → `V5`
  - *Power-OR:* diodes prevent one host back-feeding the other. ~0.3–0.4V drop; LM1117 still has
    headroom (4.6V in → 3.3V out). Upgrade to an ideal-diode IC later if the drop matters.
- `V5` → **U3 LM1117-3.3** IN; OUT → `+3V3`
  - Caps: 10µF on IN, 10µF on OUT (tantalum/ceramic per LM1117 datasheet), 100nF close to IN.
- `GND`: common to everything, solid ground pour.

---

## U1 — ESP32-S3-WROOM-1-N16R8 pin assignment

| Function | Net | Pin / GPIO |
|---|---|---|
| Native USB D− | `USB_D_N` | **GPIO19** (fixed) |
| Native USB D+ | `USB_D_P` | **GPIO20** (fixed) |
| UART TX → CP2102N RXD | `U0TXD` | **GPIO43** |
| UART RX ← CP2102N TXD | `U0RXD` | **GPIO44** |
| Boot strap / button / auto-reset | `IO0` | **GPIO0** |
| Chip reset / button / auto-reset | `EN` | **EN** pin |
| SD SCK | `SD_SCK` | **GPIO39** |
| SD MOSI | `SD_MOSI` | **GPIO40** |
| SD MISO | `SD_MISO` | **GPIO38** |
| SD CS | `SD_CS` | **GPIO41** |
| WS2812 data out | `LED_DIN` | **GPIO48** |
| User button (optional) | `BTN_USER` | **GPIO14** |
| Power | `+3V3` / `GND` | 3V3 + GND pins |

Module essentials: 100nF decoupling on every 3V3 pin + a 10µF bulk cap near the module.
Leave strapping pins GPIO45/46 at their default states (do not use as I/O).

---

## Native USB (USB-A, HID)

- `U1.GPIO19` → `USB_D_N` → **J1 D−**
- `U1.GPIO20` → `USB_D_P` → **J1 D+**
- `J1 VBUS` → `VBUS_A` (to power-OR); `J1 GND` → `GND`
- Optional **U4 USBLC6-2SC6** across D+/D− for ESD (I/O pins to data lines, VBUS to `VBUS_A`).
- No external series resistors needed (S3 USB PHY is internally terminated). Keep traces short,
  routed as a **90Ω differential pair**.

---

## USB-C programming port + CP2102N bridge

- **CC resistors (critical):** `J2 CC1` → 5.1kΩ → `GND`; `J2 CC2` → 5.1kΩ → `GND`.
- `J2 VBUS` → `VBUS_C` (to power-OR, and to CP2102N VREGIN).
- `J2 D+` → **U2 CP2102N D+**; `J2 D−` → **U2 CP2102N D−**.
- **CP2102N power:** `VBUS_C` → VREGIN (+4.7µF). Tie VIO to the internal 3V3/VDD so UART logic is
  3.3V (matches the S3). Decouple VDD with 0.1µF + 1µF per datasheet typical app circuit.
- **CP2102N VBUS sense:** `VBUS_C` → **R11 22.1kΩ** → `CP_VBUS` (U2 VBUS pin) → **R12 47.5kΩ** → `GND`.
- **CP2102N reset:** U2 RSTb (`CP_RST`) → **R13 1kΩ** → `CP_VDD` (QFN-28 has no VIO pin).
- **UART to S3 (cross TX/RX):**
  - `U2 TXD` → `U0RXD` (`U1.GPIO44`)
  - `U2 RXD` → `U0TXD` (`U1.GPIO43`)
- **Note:** CP2102N is bus-powered from USB-C only, so in field use (USB-A only) it's unpowered
  and high-Z — it won't interfere with the S3. Good.

---

## Auto-reset circuit (flash without button presses)

Goal: let esptool/Arduino drive the S3 into bootloader automatically using CP2102N **DTR/RTS**.

Nets involved: `DTR`, `RTS`, `EN`, `IO0`.
- Two NPN transistors **Q1, Q2** (MMBT3904) + base resistors (~10kΩ).
- Pull-ups: `EN` → 10kΩ → `+3V3` **and** `EN` → 1µF → `GND` (power-on reset delay).
  `IO0` → 10kΩ → `+3V3`.

> **Build guidance:** replicate the standard **NodeMCU / ESP32-S3-DevKitC-1 auto-reset
> subcircuit verbatim** — it's a known-good, widely-copied block and the transistor cross-wiring
> polarity matters. Open the official ESP32-S3-DevKitC-1 reference schematic and mirror its
> "Automatic bootloader" section onto nets `DTR`, `RTS`, `EN`, `IO0`. Don't hand-derive it.
- Keep **SW1 (BOOT→IO0)** and **SW2 (EN)** tactile buttons as a manual fallback regardless.

---

## MicroSD (J3, SPI, 3.3V)

- `SD_SCK` (GPIO39) → J3 CLK
- `SD_MOSI` (GPIO40) → J3 CMD/DI
- `SD_MISO` (GPIO38) → J3 DAT0/DO
- `SD_CS` (GPIO41) → J3 CD/DAT3 (CS)
- Power J3 from `+3V3`; `GND` to GND.
- Add 10kΩ pull-ups to 3V3 on CS (and optionally MISO). 100nF decoupling at the slot.

---

## WS2812 RGB LED (D3)

- VDD → `+3V3` (powering from 3V3 keeps the 3.3V data level valid for a single 2020 LED).
- `LED_DIN` (GPIO48) → DIN; DOUT left unconnected (single LED).
- 100nF across VDD/GND next to the LED; optional ~330Ω series on DIN.

---

## Buttons

- **SW1 BOOT:** `IO0` (GPIO0) → SW1 → `GND`. (GPIO0 has its pull-up via the auto-reset block.)
- **SW2 EN/RESET:** `EN` → SW2 → `GND`.
- **SW3 USER (optional):** `BTN_USER` (GPIO14) → SW3 → `GND`, with 10kΩ pull-up to 3V3
  (or use internal pull-up in firmware). Reserved for a future payload-select feature.

---

## KiCad entry order (suggested)

1. Place U1 (module) and define all nets/labels above.
2. Power block (connectors → diodes → LM1117 → rails).
3. USB-A native + optional ESD.
4. USB-C + CP2102N + CC resistors.
5. Auto-reset subcircuit (copy from DevKitC-1).
6. SD, LED, buttons.
7. Run **ERC**, fix warnings, then assign footprints and move to PCB layout (Phase 3).

---

## Checklist before layout
- [ ] All power pins decoupled (100nF each) + bulk caps on rails.
- [ ] 5.1kΩ CC resistors present on USB-C.
- [ ] Auto-reset block copied from a known-good reference.
- [ ] No user signal on GPIO19/20, 26–32, 35–37, 45/46.
- [ ] BOOT + EN manual buttons present.
- [ ] ERC clean.
