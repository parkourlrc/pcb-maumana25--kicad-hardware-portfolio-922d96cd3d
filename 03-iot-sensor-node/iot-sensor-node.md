# 03 — IoT Sensor Node

**Domain:** IoT & Wireless
**Status:** In design

## Overview

A battery-powered environmental sensor node: MCU + wireless module (Wi-Fi/BLE) + an
I2C environmental sensor + single-cell LiPo with charging, on one small board with
USB-C for charge and programming.

## Why this board

This is where embedded, power, and wireless meet — the combination most "IoT hardware"
roles actually mean by the term. It brings in work the first two boards do not:
battery management, antenna keep-out, and a real power budget.

## Design brief

- MCU + wireless combined module with an **onboard antenna** (ESP32-WROOM-class) — no
  discrete RF front-end or antenna-matching network on this board, keeping the RF scope
  bounded
- LiPo connector + single-cell charger IC (TP4056-class) from USB-C input
- Buck/boost regulator for the sensor/MCU rail as needed
- One I2C (or SPI) environmental sensor
- USB-C for charging and programming/debug
- Status LEDs (charge, power)
- 2-layer board with a defined keep-out zone under and around the module antenna

## What this board will demonstrate

- Battery-charging circuit schematic and layout
- Multi-domain system integration (MCU + RF module + power + sensor) on one board
- Antenna keep-out handling in the PCB editor
- Connector selection and placement for a battery-powered handheld-style product
- Power budget documentation

## Checklist

- [ ] Specs finalized (module, sensor, battery capacity)
- [ ] Schematic capture, ERC clean
- [ ] Footprints assigned
- [ ] PCB layout incl. antenna keep-out, DRC clean
- [ ] Gerbers + drill files exported
- [ ] BOM + interactive HTML BOM generated
- [ ] 3D render screenshots captured
- [ ] System block diagram + power budget added to this document
