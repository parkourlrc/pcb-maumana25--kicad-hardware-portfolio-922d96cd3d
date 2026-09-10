# 01 — USB-UART Breakout

**Domain:** Embedded
**Status:** Complete — schematic, layout, ERC/DRC clean, manufacturing outputs generated
**Deliverables:** schematic · PCB layout · Gerbers + drill · BOM + interactive HTML BOM · 3D renders

## Overview

A USB-C to 3.3 V-logic UART bridge with `DTR#`/`RTS#` broken out for ESP32/Arduino-style
auto-reset and auto-program, plus a 6-pin logic header. A small, self-contained bench
tool, designed from scratch on a 2-layer board.

## Scope

The board is deliberately compact — one bridge IC, one regulator, a handful of passives
— so the design work is concentrated on getting the USB-C sink behaviour, power path,
and auto-reset lines right rather than on board complexity.

## Components

| Ref | Component | Part / Value | Qty | Notes |
|---|---|---|---|---|
| J1 | USB-C receptacle | 24-pin USB2.0+SuperSpeed symbol (`USB_C_Receptacle`) | 1 | Only VBUS/D±/CC1/CC2/SHIELD/GND used; SuperSpeed pairs and SBU1/2 left No-Connect |
| U1 | USB-UART bridge | **CH340C**, SOP-16 | 1 | Full modem-control signals available (CTS#/DSR#/RI#/DCD#/DTR#/RTS#) |
| U3 | LDO regulator | AMS1117-3.3 (SOT-223) | 1 | |
| C3, C4 | Decoupling | 0.1 µF ceramic | 2 | On CH340C VCC (pin 16) and V3 (pin 4) |
| C1 | LDO input cap | 10 µF ceramic | 1 | VBUS–GND |
| C2 | LDO output cap | 10 µF ceramic | 1 | +3V3–GND |
| D1, R1 | Power LED + resistor | LED + 1 kΩ | 1 ea | +3V3 → R1 → D1 → GND |
| D2, R2 | TX-activity LED + resistor | LED + 1 kΩ | 1 ea | TXD → R2 → D2 → GND (TXD idles high, so the LED sits on and flickers during traffic) |
| R3, R4 | USB-C CC pull-downs | 5.1 kΩ | 2 | CC1→R3→GND, CC2→R4→GND — required so USB-C hosts enable VBUS |
| J2 | Logic header | Conn_01x06, 2.54 mm | 1 | GND, +3V3, TXD, RXD, DTR#, RTS# |

## Circuit design

**Power**
- `J1.VBUS` → `U3.VI` (pin 3); C1 (10 µF) VBUS–GND
- `U3.VO` (pin 2) → `+3V3` net; C2 (10 µF) +3V3–GND
- `U3.GND` (pin 1) → GND
- `+3V3` → `U1.VCC` (pin 16) **and** `U1.V3` (pin 4), tied together — correct per the
  CH340C datasheet for a 3.3 V supply; V3 is a separate regulated output only when the
  part runs from 5 V
- C3 (0.1 µF) on `U1.VCC`, C4 (0.1 µF) on `U1.V3`
- `+3V3` → R1 → D1 → GND

**USB**
- `J1.D-` (physical pins A7 & B7) → one net → `U1.UD-` (pin 6)
- `J1.D+` (physical pins A6 & B6) → one net → `U1.UD+` (pin 5)
- `J1.CC1` → R3 (5.1 kΩ) → GND; `J1.CC2` → R4 (5.1 kΩ) → GND — a USB-C sink must present
  these or many hosts will not supply 5 V at all
- `J1.SHIELD` → GND
- SBU1/2 and all SuperSpeed pairs (`RX1±`, `TX1±`, `RX2±`, `TX2±`) → No Connect

**UART & header**
- `U1.TXD` (pin 2) → `J2` TXD, and → R2 → D2 → GND
- `U1.RXD` (pin 3) → `J2` RXD
- `U1.DTR#` (pin 13) → `J2` DTR; `U1.RTS#` (pin 14) → `J2` RTS
- `U1.R232` (pin 15) → GND (disables RS-232 auxiliary mode)
- `U1.CTS#`, `DSR#`, `RI#`, `DCD#` (pins 9–12) → No Connect (datasheet permits unused I/O to float)
- All grounds (U1 pin 1, J2 pin 1) → one common GND net
- `PWR_FLAG` on `VBUS` and on `GND` — see [Design notes](#design-notes)
- The `U1.V3` / `U3.VO` "power output tied to power output" ERC item is excluded
  deliberately — see [Design notes](#design-notes)

## Layout

- 39.5 × 24 mm outline on `Edge.Cuts`
- J1 (USB-C) and J2 (header) on opposite edges — USB in one side, logic out the other
- J1 uses a **16-pin USB2.0-only footprint** against the 24-pin SuperSpeed symbol:
  USB-C pin numbering (A4 = VBUS, A5 = CC1, …) is identical across every physical
  variant, so the unused SuperSpeed pins simply have no pad — a cheaper connector with
  no functional loss
- GND copper pour on **both** `F.Cu` and `B.Cu`, filling unused board area
- Kept to two layers: 157 segments on `F.Cu`, 2 segments + 4 vias on `B.Cu` for two
  deliberate crossings. Single-layer with wire jumpers was considered and rejected —
  no cost saving without a physical order, and it would fragment the ground pour
- DRC: 4 "hole clearance" items between J1's GND pads and its own NPTH mounting holes,
  reviewed and **excluded** — this spacing is inherent to the USB-C connector's real
  mechanical geometry (shield/mounting posts sit this close to the ground pads on the
  physical part), not a layout error

## Manufacturing outputs

**Schematic:**

![Schematic](images/Skematic.png)

**PCB layout** (F.Cu traces in red, B.Cu in blue, ground pour on both layers):

![PCB layout](images/Layout.png)

**3D render:**

![3D render](images/perspective.png)

Additional angles (top, bottom, side, connector close-up) are in [`images/`](images/).

**Files:**

- Gerbers + Excellon drill: [`gerbers/`](gerbers/) — all copper/mask/silkscreen/paste layers + `Edge.Cuts` + PTH/NPTH drill
- BOM (CSV, grouped by value + footprint): [`bom/01-usb-uart-breakout.csv`](bom/01-usb-uart-breakout.csv)
- Interactive HTML BOM: [`bom/ibom.html`](bom/ibom.html)

## Design notes

- **`PWR_FLAG` on externally-driven nets.** KiCad's ERC treats a connector pin as a
  load, not a source, so a net powered only through `J1.VBUS` reports as having no
  driver; the same applies to a ground net whose only connections are passive-pin
  grounds. A `PWR_FLAG` on `VBUS` and on `GND` tells ERC these nets are driven from
  outside the schematic.
- **CH340C `V3` pin type.** The library symbol types `V3` as a power output — its role
  in a 5 V design. Tied to VCC in this 3.3 V design it is a pass-through, which ERC
  reads as two outputs contending on one net. The wiring is correct per the datasheet,
  so this one item is excluded rather than reworked.
- **Copper-pour thermal relief.** The spokes KiCad places on through-hole GND pads are
  intentional (they keep the pad hand-solderable), not an incomplete fill.

## What this board demonstrates

Schematic capture from scratch · USB-C sink design (CC resistors, D± handling) ·
symbol-to-footprint pin mapping across connector variants · ERC/DRC workflow with
defensible rule exclusions · two-layer interactive routing with ground pours ·
Gerber / drill / BOM generation
