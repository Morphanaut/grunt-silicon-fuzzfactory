# GRUNT — Silicon Fuzz Factory

PCB design and production files for a fuzz pedal based on the ZVEX Fuzz Factory circuit, using silicon transistors (2N3904, 2N3906).

The pedal uses two boards:

- **Main board** (110 × 23.6 mm): the whole circuit and five 16 mm pots.
- **Bypass board** (30.5 × 15.5 mm): 3PDT footswitch and LED.

Input/output jacks, the DC jack and the battery clip are wired to pads on the boards.

## Contents

| Path | What |
|---|---|
| `BOM_v1.1.pdf` | Parts list |
| `preview/` | Board layout, top and bottom, both boards |
| `fabrication/` | Gerber ZIPs and assembly files (BOM + CPL) for each board |
| `kicad/` | KiCad 10 projects: main board and `bypass/` |

## Ordering

- **PCBs:** upload `FuzzFactory_v1.1.zip` and `FuzzFactory_bypass_v1.1.zip` as two separate orders (2 layers, 1.6 mm).
- **Assembly (optional):** add the `_BOM.csv` and `_CPL.csv` of the same board. The pots and the 3PDT switch have no LCSC part number; source and solder them yourself.

---

MORPHANAUT · 2026
