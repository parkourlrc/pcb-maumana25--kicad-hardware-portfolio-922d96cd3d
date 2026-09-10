# Roadmap

Two of the four boards are complete. This tracks the remaining scope.

| # | Board | Domain | Status |
|---|-------|--------|--------|
| 01 | USB-UART Breakout | Embedded | ✅ Complete |
| 02 | MCU Dev Board | Embedded | ✅ Complete |
| 03 | IoT Sensor Node | IoT & Wireless | 🔧 In design |
| 04 | USB-PD Power Module | Power Electronics | 📋 Planned |

*Complete* = schematic + layout + ERC/DRC clean + Gerbers/drill/BOM + 3D renders +
board documentation.

## Board 03 — IoT Sensor Node

- Specs: Wi-Fi/BLE module with onboard antenna (no discrete RF matching), single-cell
  LiPo charger from USB-C, one I2C/SPI environmental sensor, buck/boost sensor rail
- Schematic: charging circuit, power rail, MCU + wireless module, sensor, USB-C for
  charge/program; ERC clean
- Layout: antenna keep-out, battery connector placement; DRC clean
- Outputs: Gerbers, drill, BOM, interactive BOM, 3D renders
- Documentation: system block diagram + power budget

## Board 04 — USB-PD Power Module

- Schematic: USB-C PD trigger IC, input protection (fuse / TVS / reverse-polarity),
  synchronous buck converter, output test points
- ngspice simulation of the converter control loop, results documented
- Layout: converter loop area, ground return, thermal relief; DRC clean
- Outputs: Gerbers, drill, BOM, interactive BOM, 3D renders
- Documentation: simulation write-up + design notes

## Cross-cutting

- Custom parts used by more than one board consolidated into `shared-library/`
- Root `README.md` status table kept current
