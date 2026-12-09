# EvilDucky

A custom **ESP32-S3 USB HID injection board** (a "rubber ducky"), designed from scratch in KiCad. It is
a hardware learning project covering USB HID, embedded firmware and PCB design, built for
authorized security testing on hardware I own.

> **Status: design phase.** The architecture and part choices are locked, and the schematic is being
> drawn. There is no PCB or firmware in this repo yet. See [Roadmap](#roadmap).

## What makes it different

The design starts from CiferTech's open-source [EvilDuck S3](https://github.com/cifertech/EvilDuck)
(MIT). I'm redrawing it as my own board rather than forking it, with these changes:

- **Dual USB.** The ESP32-S3 has only **one** native USB PHY (GPIO19/20). It is dedicated to a
  **USB-A** port used for HID. A separate **USB-C** port goes through a **CP2102N USB-to-UART bridge**
  for programming and debugging, with DTR/RTS auto-reset, so you never have to hold BOOT to flash it.
- **Safe dual power.** Schottky diodes power-OR the two VBUS inputs, so plugging in both ports can't
  back-feed either host.
- **MicroSD** for payload storage, alongside internal SPIFFS.
- **WiFi web panel** to upload and trigger payloads, plus OTA updates.

## Hardware at a glance

| Block | Choice |
| --- | --- |
| MCU | ESP32-S3-WROOM-1-**N16R8** (16 MB flash, 8 MB octal PSRAM) |
| Programming bridge | CP2102N (QFN-28) on USB-C |
| Regulator | LM1117-3.3 LDO |
| Storage | MicroSD over SPI (GPIO10–13) |
| Indicator | WS2812-2020 RGB LED (GPIO48) |
| ESD | USBLC6-2SC6 on the USB data pairs (optional) |
| EDA / fab | KiCad 8 / JLCPCB or PCBWay |

The full pin map and net-by-net design are in [`hardware/SCHEMATIC_PLAN.md`](hardware/SCHEMATIC_PLAN.md).
It avoids the pins the N16R8's flash and PSRAM reserve (GPIO26–32 and 35–37) and the strapping pins.

## Repository

| File | Contents |
| --- | --- |
| [`PLAN.md`](PLAN.md) | Phased build plan, success criteria, BOM skeleton, risks and mitigations |
| [`DECISIONS.md`](DECISIONS.md) | Decision log: current state and per-session record of what was decided and why |
| [`hardware/SCHEMATIC_PLAN.md`](hardware/SCHEMATIC_PLAN.md) | Schematic plan: power rails, pin assignment, each circuit block |

## Roadmap

- [x] **Phase 0:** architecture and part decisions
- [ ] **Phase 1:** prove the firmware (HID, DuckyScript, SD, web panel) on an ESP32-S3-DevKitC
- [ ] **Phase 2:** KiCad schematic and ERC *(in progress)*
- [ ] **Phase 3:** PCB layout and DRC
- [ ] **Phase 4–5:** fabrication, assembly and bring-up
- [ ] **Phase 6–8:** firmware features, 3D-printed enclosure, documentation

## Responsible use

A USB HID injection device is only legal to use on systems you **own** or have **explicit written
authorization** to test. This project is for my own lab, CTFs and authorized engagements.

## License

[MIT](LICENSE). Firmware reused from CiferTech's EvilDuck keeps its original MIT attribution.
