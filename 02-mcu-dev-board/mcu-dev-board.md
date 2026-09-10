# 02 — MCU Dev Board

**Domain:** Embedded
**Status:** Complete — schematic, layout, ERC/DRC clean, manufacturing outputs generated
**Deliverables:** schematic · PCB layout · Gerbers + drill · BOM + interactive HTML BOM · 3D renders

## Overview

A general-purpose microcontroller board built around an **STM32F103C8T6** (LQFP48),
designed from discrete parts rather than cloned from a reference. Comparable in role to
a "Blue Pill", drawn from scratch: power tree, full decoupling network, HSE crystal,
reset and boot-mode circuits, SWD and UART programming interfaces, a USB-device-ready
front end, and GPIO broken out on both long edges.

## Design objectives

The board covers the core of an embedded hardware design — a correct power and
decoupling network, an oscillator laid out to guideline, boot-mode selection, and an
industry-standard debug interface — all from discrete components. It is also the base
for board 03, which adds a wireless module and a sensor to the same core.

## Components

Reference designators use descriptive names (`R_BOOT0`, `D_PWR`, `J_SWD`, …) so each
part's function is readable without cross-referencing. `R1`/`R2` and `C1`/`C2` keep
plain numbering as they are shared unchanged with board 01.

| Ref | Component | Part / series | Value | Qty | KiCad symbol / library | Notes |
|---|---|---|---|---|---|---|
| U1 | MCU | STM32F103C8T6 | — | 1 | `STM32F103C8Tx` / `MCU_ST_STM32F1` | LQFP48 |
| U2 | LDO regulator | AMS1117-3.3 | 3.3 V | 1 | `AMS1117-3.3` / `Regulator_Linear` | shared with board 01 |
| Y1 | HSE crystal | Abracon ABM3B-8.000MHZ-18 | 8 MHz, CL 18 pF | 1 | `Crystal` / `Device` | to OSC_IN / OSC_OUT |
| C1, C2 | LDO in/out caps | ceramic | 10 µF | 2 | `C` / `Device` | shared with board 01 |
| R1, R2 | USB-C CC pull-downs | — | 5.1 kΩ | 2 | `R` / `Device` | required for USB-C power |
| C3–C5 | VDD decoupling | ceramic | 100 nF | 3 | `C` / `Device` | one per VDD/VSS pair (3 on LQFP48) |
| C6 | VDDA decoupling | ceramic | 100 nF | 1 | `C` / `Device` | |
| C7 | bulk cap | ceramic | 4.7 µF | 1 | `C` / `Device` | at the MCU, additional to the LDO output cap |
| C8, C9 | crystal load caps | ceramic | 22 pF | 2 | `C` / `Device` | see load-cap calculation |
| C_NRST | reset debounce | ceramic | 100 nF | 1 | `C` / `Device` | parallel with SW1, to GND |
| SW1 | reset button | Omron B3U-1000P | — | 1 | `SW_Push` / `Device` | NRST → SW1 → GND |
| R_BOOT0 | BOOT0 pull-down | — | 10 kΩ | 1 | `R` / `Device` | default low = boot from main flash |
| JP_BOOT0 | BOOT0 select jumper | — | — | 1 | `Jumper_2_Open` / `Jumper` | to 3V3 = UART bootloader mode |
| D_PWR / R_PWR | power LED + resistor | — | 1 kΩ | 1 ea | `LED` / `R` / `Device` | on whenever 3V3 is present |
| D_USR / R_USR | user LED + resistor | — | 1 kΩ | 1 ea | `LED` / `R` / `Device` | on PC13, active-low |
| J1 | USB-C receptacle | GCT USB4105-xx-A | — | 1 | `USB_C_Receptacle` / `Connector` | VBUS/GND/CC1/CC2 + D± (USB device — see below) |
| R_USB_PU | USB D+ pull-up | — | 1.5 kΩ | 1 | `R` / `Device` | PA12 → +3V3; value is critical (see below) |
| J_UART | UART header | — | — | 1 | `Conn_01x04` / `Connector_Generic` | 3V3, PA9, PA10, GND — mates with board 01 |
| J_SWD | SWD header | — | — | 1 | `Conn_01x05` / `Connector_Generic` | 3V3, SWDIO, SWCLK, GND, NRST |
| J_GPIO_A | GPIO breakout (PA side) | — | — | 1 | `Conn_01x16` / `Connector_Generic` | PA11/PA12 omitted (used by USB) — see pin map |
| J_GPIO_B | GPIO breakout (PB side) | — | — | 1 | `Conn_01x16` / `Connector_Generic` | PB0–PB15 |

## USB device front end

`J1.D+` → `PA12` (USBDP), `J1.D-` → `PA11` (USBDM), with **R_USB_PU (1.5 kΩ)** from
PA12 to +3V3 — the pull-up that signals a full-speed device to the host.

The 1.5 kΩ value is deliberate. Many low-cost "Blue Pill" clones fit 10 kΩ here, which
causes unreliable USB enumeration; R_USB_PU is kept distinct from R_BOOT0 (10 kΩ) for
that reason.

**Documented limitation:** the STM32F103 factory ROM bootloader supports UART only, not
USB DFU (confirmed against ST's forum). The USB lines are wired and hardware-ready, but
flashing over USB would require a custom bootloader, which is outside this board's
scope. Programming is via SWD (`J_SWD`) or the UART bootloader (`J_UART` + `JP_BOOT0`).

## GPIO header pin map

`J_GPIO_A` (16-pin, matched to `J_GPIO_B`). With PA11/PA12 committed to USB, ten PA
signals remain; the header is padded to 16 with power/ground at both ends:

```
Pin 1: 3V3   Pin 9:  PA5
Pin 2: GND   Pin 10: PA6
Pin 3: GND   Pin 11: PA7
Pin 4: PA0   Pin 12: PA8
Pin 5: PA1   Pin 13: PA15
Pin 6: PA2   Pin 14: GND
Pin 7: PA3   Pin 15: GND
Pin 8: PA4   Pin 16: 3V3
```

PC14/PC15 are not broken out — reserved for a 32.768 kHz RTC crystal in a future
revision (these pins have weak drive as GPIO). Marked No-Connect in the schematic.

## Crystal load capacitors

Y1 is rated CL = 18 pF. With C_stray ≈ 3–5 pF (ST AN2867 method),
`C = 2 × (CL − C_stray)` ≈ 28 pF, rounded to the standard **22 pF** commonly used with
CL 18 pF crystals.

## Design rationale

- **USB-C + LDO input** — the same building block as board 01, reused deliberately; a
  candidate for `shared-library/`.
- **BOOT0 jumper** — explicit boot-mode selection rather than assuming a boot state.
- **UART header pin-compatible with board 01** — the two boards connect directly for
  flashing and debug, tying the portfolio together rather than being unrelated demos.
- **Dedicated SWD header** — the standard ST-Link / J-Link debug path, alongside the
  UART bootloader fallback.
- **GPIO on both edges** — a dev board's value is reuse on the next project.

## Power budget

STM32F103C8T6 draws roughly 50 mA active at full clock with peripherals running; the
AMS1117-3.3 is rated 1 A, leaving wide headroom for the LEDs and future GPIO loads.

## Pin references

The STM32F103 datasheet lists pin numbers for several packages side by side in one
table. Wiring here is specified by pin **function** (NRST, BOOT0, OSC_IN/OSC_OUT,
PA9/PA10, PA13/PA14, VDD/VDDA, …) and verified against the pin numbers on the placed
KiCad symbol, which come from ST's data.

## Manufacturing outputs

**Schematic:**

![Schematic](images/Skematic.png)

**PCB layout** (F.Cu traces in red, B.Cu in blue, ratsnest/pad overlay):

![PCB layout](images/PCB.png)

**3D render:**

![3D render](images/all.png)

Additional angles (top, bottom, USB-C side, header side) are in [`images/`](images/)
(`up.png`, `down.png`, `side1.png`, `side2.png`).

**Files:**

- Gerbers + Excellon drill: [`gerbers/`](gerbers/) — F.Cu/B.Cu/F.Mask/B.Mask/F.Silkscreen/B.Silkscreen + `Edge.Cuts` + PTH/NPTH drill
- BOM (CSV, grouped by value + footprint, 28 refs across 17 lines): [`bom/02-mcu-dev-board.csv`](bom/02-mcu-dev-board.csv)
- Interactive HTML BOM: [`bom/ibom.html`](bom/ibom.html)

Outputs were verified against source, not just visually checked: Gerbers re-rendered
from the raw files, drill files parsed for hole count and position, the BOM
cross-checked against the schematic component by component, and the interactive BOM's
embedded board data diffed against the `.kicad_pcb` (28/28 footprint references match,
board outline matches).

## Design notes

- **Thermal relief vs. solid fill.** Two GND pads on J1 failed DRC for thermal-spoke
  count in the tight space around the connector. Reducing the zone's minimum spoke
  count from 2 to 1 resolves it — a hand-solderability / DRC trade-off, not a routing
  fault.
- **Crystal load-cap routing.** With Y1 pins 1/2 adjacent to C8/C9, routing 3→2 / 4→1
  (crossed) rather than 1→3 / 2→4 avoids shorting the crystal terminals together
  through the caps' shared ground-side pads.
- **Hardware vs. firmware readiness.** The USB front end is wired to spec, but USB DFU
  is a firmware capability the stock ROM bootloader lacks — stated directly here rather
  than implied.

## What this board demonstrates

Discrete MCU system design · power tree and decoupling-network layout · LQFP48
fine-pitch footprint work · crystal oscillator layout to AN2867 · ground/power pours
and net classes · USB full-speed device front-end design · library reuse across boards
