# MD-Cart-1x16bit

Minimal Sega Mega Drive / Genesis cartridge PCB.

Russian version: [`README.ru.md`](README.ru.md)

## ICs

The board takes one ROM in **TSOP-48** or **DIP-40/DIP-42**; footprints **U1** and **U2** match those packages respectively. **Populate only one of them.**

The schematic shows these examples:

- **U1** — 27C160
- **U2** — MX29F800C

In practice, any pin-compatible part will work, for example:

| 27C series (UV EPROM) | 29F series (Flash / EEPROM) |
| --- | --- |
| 27C400 | 29F200 |
| 27C800 | 29F400 |
| 27C160 | 29F800 |
| 27C322 | 29F160 |

## Capacitors

Each rail has parallel SMD and through-hole footprints. Populate **only one** set:

- **SMD** — **C1**, **C3**, **C5**
- **Through-hole** — **C2**, **C4**, **C6**

Do **not** install both groups at the same time.

## Jumper configuration

### JP1 — EPROM Size

Used **only with 27C-series** (UV EPROM) devices. Selects the function of **pin 32** (A20 / BYTE) on those parts.

- **`32M` position** — for 27C322 (32 Mbit)
- **`4M/8M/16M` position** — for all other 27C devices

**If you use a 29F-series (Flash/EEPROM) chip, do not bridge JP1.**

## License

This project is licensed under **CERN Open Hardware Licence Version 2 – Permissive** (`CERN-OHL-P-2.0`).
See `LICENSE` for details.

SPDX-License-Identifier: `CERN-OHL-P-2.0`
