# Eagle / Proteus → KiCad

How a PCB design workflow built in Eagle and Proteus maps onto KiCad. The design
concepts carry over unchanged — this covers the tool and terminology differences.

## Tool-for-tool mapping

| Eagle / Proteus | KiCad |
|---|---|
| Eagle **Schematic Editor** | **Eeschema** (Schematic Editor) |
| Eagle **Board/Layout Editor** | **Pcbnew** (PCB Editor) |
| Eagle **Library Editor** | Separate **Symbol Editor** + **Footprint Editor** — symbols and footprints are edited independently, then linked |
| `.sch` / `.brd` | `.kicad_sch` / `.kicad_pcb` — plain-text S-expression format, so `git diff` is meaningful (unlike Eagle's XML or binary formats) |
| Eagle **ULP scripts** | KiCad **Python console** / IPC API (Pcbnew and Eeschema both scriptable) |
| Eagle **DRC** | KiCad **DRC** (Pcbnew) — run separately from… |
| — | …KiCad **ERC** (Eeschema), which Eagle does not clearly separate from DRC |
| Eagle **Autorouter** | Interactive push-and-shove router; no built-in autorouter as capable as Eagle's — most boards are routed manually or semi-manually |
| Proteus **ISIS** (schematic + simulation) | Eeschema, plus KiCad's built-in **ngspice** for analog circuits (Simulation tab in Eeschema) |
| Proteus **ARES** (PCB layout) | Pcbnew |
| Proteus **VSM** (MCU firmware simulation) | No direct equivalent — KiCad does not simulate firmware. Pair with an external tool (e.g. [Wokwi](https://wokwi.com/)) if needed. |
| Eagle/Proteus part libraries | KiCad ships large official symbol/footprint/3D-model libraries; SnapEDA and Ultra Librarian export directly to KiCad format |
| Local/project libraries in Eagle | KiCad supports both global (installed) and **project-specific** libraries — project libraries keep each board folder self-contained (see `shared-library/`) |

## Differences that matter in practice

- **ERC and DRC are separate steps.** Electrical Rules Check runs in Eeschema before
  moving to Pcbnew; Design Rules Check runs in Pcbnew before generating outputs.
- **Footprint assignment is an explicit step.** After schematic capture, the **Assign
  Footprints** tool links each symbol to a physical footprint — its own dedicated
  dialog rather than an inline package field.
- **Net classes and design rules live in Board Setup** — one place for trace width,
  clearance, and via rules per net class (power vs. signal, etc.).
- **The 3D viewer renders the populated board** with real component models
  (File → 3D Viewer in Pcbnew) — useful for documentation screenshots.
- **Plain-text project files** produce reviewable diffs on GitHub, which is a
  deliberate reason to keep KiCad projects under Git.

## PCB layers

Several layers look similar in the editor but mean very different things to a fab
house:

| Layer | Purpose |
|---|---|
| `F.Cu` / `B.Cu` | Copper — traces, pads, pours. Front/back. |
| `F.SilkS` / `B.SilkS` | Silkscreen — printed markings, cosmetic, not conductive |
| `F.Mask` / `B.Mask` | Solder mask — defines where copper is *not* covered |
| `F.Paste` / `B.Paste` | Solder paste stencil openings — only relevant for reflow assembly |
| **`Edge.Cuts`** | The physical board outline the fab cuts to. **Not** the same as a rectangle on `F.Cu` — a shape on the wrong layer either does nothing or becomes an unintended copper loop. |
| `F.Fab` / `B.Fab` | Assembly/documentation drawings, not manufactured features |
| `F.CrtYd` / `B.CrtYd` | Courtyard — per-footprint keep-out boundary used by DRC to catch parts placed too close |

## References

- [docs.kicad.org](https://docs.kicad.org/) — official documentation
- *Phil's Lab* (YouTube) — full board designs from schematic to layout, decisions explained
- [KiCad forum](https://forum.kicad.info/) — good for "why does KiCad do X differently than Eagle" questions
- KiCad's built-in **Plugin and Content Manager** — install Interactive HTML BOM and other plugins directly
