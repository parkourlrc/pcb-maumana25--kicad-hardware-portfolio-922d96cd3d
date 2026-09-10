# 04 — USB-PD Power Module

**Domain:** Power Electronics
**Status:** Planned

## Overview

A USB-C Power Delivery trigger board feeding a synchronous buck converter, producing a
clean, selectable output rail (e.g. 5 V / 9 V / 12 V in, regulated 3.3 V / 5 V out)
with input protection. Also usable as a bench power module for the other boards.

## Why this board

Boards 01–03 are embedded/IoT-flavoured; this one is pure power electronics, a distinct
discipline that a generic MCU board does not show. It also exercises KiCad's built-in
ngspice simulator on the converter control loop — a simulation artifact that carries
over directly from a Proteus VSM background.

## Design brief

- USB-C PD trigger IC (CH224K / STUSB4500-class) to negotiate a higher input voltage
- Input protection: fuse, TVS diode, reverse-polarity protection
- Synchronous buck converter to a regulated output rail
- Output test points + optional selectable output voltage
- 2-layer board with attention to converter loop area and thermal relief

## What this board will demonstrate

- Power-delivery negotiation circuit design
- Protection circuit design (fuse / TVS / reverse-polarity)
- Switching-converter layout practice (loop area, ground return, thermal handling)
- **ngspice simulation** of the converter feedback loop inside the schematic editor
- Documenting simulated vs. expected behaviour

## Checklist

- [ ] Specs finalized (input/output voltages, current rating)
- [ ] Schematic capture, ERC clean
- [ ] ngspice simulation of the converter loop, results documented
- [ ] Footprints assigned
- [ ] PCB layout, DRC clean
- [ ] Gerbers + drill files exported
- [ ] BOM + interactive HTML BOM generated
- [ ] 3D render screenshots captured
- [ ] Simulation write-up + design notes added to this document
