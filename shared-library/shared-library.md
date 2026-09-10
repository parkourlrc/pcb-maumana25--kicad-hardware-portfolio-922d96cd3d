# shared-library

Custom KiCad symbols, footprints, and 3D models used by more than one board in this
portfolio, kept here instead of duplicated per project.

Managing a project library — rather than relying only on KiCad's default libraries —
is part of a realistic workflow: most designs need at least a few custom or modified
parts, with the symbol, footprint, and 3D model linked correctly.

## Structure

```
shared-library/
├── symbols/      # custom .kicad_sym libraries
├── footprints/   # custom .pretty footprint libraries
└── 3dmodels/     # .step / .wrl models for custom parts
```

## How each board uses this

Each board's `.kicad_pro` adds this folder as a **project-specific** library path
(Preferences → Manage Symbol/Footprint Libraries → add as a project library, not
global), so anyone who clones the repository gets the custom parts without manual
library setup.

## Parts

Populated as shared parts are extracted from the completed boards (the USB-C + LDO
power input block from boards 01 and 02 is the first candidate).

| Part | Used in | Symbol | Footprint | 3D model |
|---|---|---|---|---|
| — | — | — | — | — |
