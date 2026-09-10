# KiCad Hardware Design Portfolio

PCB designs built from scratch in KiCad — schematic capture, layout, ERC/DRC-clean,
with Gerbers, drill files, BOM, and 3D renders for every completed board. The set
covers the three areas most common in hardware roles: embedded/microcontroller,
IoT & wireless, and power electronics.

The designs are my own work, using a PCB design workflow carried over from Eagle and
Proteus. [`docs/kicad-for-eagle-proteus-users.md`](docs/kicad-for-eagle-proteus-users.md)
documents how that workflow maps onto KiCad.

## Boards

| # | Board | Domain | Status |
|---|-------|--------|--------|
| 01 | [USB-UART Breakout](01-usb-uart-breakout) | Embedded | ✅ Complete |
| 02 | [MCU Dev Board](02-mcu-dev-board) | Embedded | ✅ Complete |
| 03 | [IoT Sensor Node](03-iot-sensor-node) | IoT & Wireless | 🔧 In design |
| 04 | [USB-PD Power Module](04-power-module) | Power Electronics | 📋 Planned |

*Complete* = schematic + layout + ERC/DRC clean + manufacturing outputs + board documentation.
See [`docs/ROADMAP.md`](docs/ROADMAP.md) for the remaining scope.

## Portfolio scope

- **01 – USB-UART Breakout** — a compact USB-C to 3.3 V UART bridge with DTR#/RTS#
  auto-reset control and a broken-out logic header. Small, self-contained, fab-ready.
- **02 – MCU Dev Board** — a minimal STM32F103 system designed from discrete parts:
  power tree, decoupling network, HSE crystal, reset and boot-mode circuits, SWD and
  UART programming, a USB-device-ready front end, and GPIO breakout on both edges.
- **03 – IoT Sensor Node** — an integrated battery-powered wireless product: MCU +
  wireless module + LiPo charging + environmental sensor, with antenna keep-out and a
  documented power budget.
- **04 – USB-PD Power Module** — a USB-C PD trigger feeding a synchronous buck
  converter with input protection, including an ngspice simulation of the control loop.

## Tooling

- **EDA:** [KiCad](https://www.kicad.org/) 10 — project files are plain-text
  S-expression format, so schematics and layouts produce reviewable `git diff`s
- **Simulation:** ngspice, built into KiCad's schematic editor (board 04)
- **BOM:** KiCad BOM export + [InteractiveHtmlBom](https://github.com/openscopeproject/InteractiveHtmlBom)
- **Manufacturing:** Gerber and drill output generated for every completed board and
  checked against JLCPCB / PCBWay design rules. These are design exercises — the
  output is fab-ready, but the boards have not been physically ordered.

## Repository layout

```
Portofolio-kicad/
├── README.md
├── docs/
│   ├── ROADMAP.md                        ← remaining scope for boards 03–04
│   └── kicad-for-eagle-proteus-users.md  ← Eagle/Proteus → KiCad workflow mapping
├── 01-usb-uart-breakout/
│   ├── usb-uart-breakout.md              ← board documentation
│   ├── 01-usb-uart-breakout.kicad_pro / .kicad_sch / .kicad_pcb
│   ├── gerbers/                          ← fab-ready Gerber + drill files
│   ├── bom/                              ← BOM CSV + interactive HTML BOM
│   └── images/                           ← schematic / layout / 3D renders
├── 02-mcu-dev-board/                     ← same layout
├── 03-iot-sensor-node/                   ← in design
├── 04-power-module/                      ← planned
└── shared-library/                       ← custom symbols/footprints used by more than one board
```

Each board's KiCad project sits directly at the top level of its folder (no nested
sub-folder), alongside its `gerbers/`, `bom/`, `images/`, and a documentation file
named after the board rather than `README.md`. Backup, autosave, and machine-specific
files (`*.kicad_prl`, `*-backups/`, `_autosave-*`) are git-ignored; everything needed
to open a project or send it to a fab house is committed.

## Shared library

Custom symbols and footprints used by more than one board live in
[`shared-library/`](shared-library) and are added to each project as a
project-specific library path, so the repository stays self-contained for anyone who
clones it.
