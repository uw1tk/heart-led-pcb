# Heart-Shaped 24-LED Flasher PCB

[![CAD](https://img.shields.io/badge/CAD-Altium%20Designer-A5915F?style=flat-square)](hardware/)
[![Status](https://img.shields.io/badge/Status-Prototyped%20%26%20Verified-2EA043?style=flat-square)](#visual-showcase)
[![Manufacturing](https://img.shields.io/badge/Manufacturing-Gerbers%20%26%20BOM-0969DA?style=flat-square)](manufacturing/)
[![Portfolio](https://img.shields.io/badge/Portfolio-uw1tk.github.io-111111?style=flat-square)](https://uw1tk.github.io/)
[![License](https://img.shields.io/badge/License-CERN--OHL--P%20v2-6F42C1?style=flat-square)](LICENSE)

A custom 24-LED heart-shaped flasher PCB designed in **Altium Designer** and fabricated in-house using laser toner transfer and chemical etching. Built around an **NE555** astable oscillator driving an **IRFU014PBF** N-channel MOSFET low-side switch, the board drives 8 parallel strings of 3 series LEDs at a user-adjustable blink rate.

> More hardware designs, PCB layouts, and embedded projects are documented on my engineering portfolio: **[uw1tk.github.io](https://uw1tk.github.io/)**

---

## Visual Showcase

| 3D CAD Render | Assembled DIY Prototype |
| :---: | :---: |
| ![3D PCB Render](assets/PCB_3D.png) | ![Assembled DIY Prototype](assets/assembled.JPEG) |

---

## Circuit Architecture & Design Rationale

- **Power & Input Control:** Powered by **9 V DC** through a 2-pin header (`J1`) with an onboard toggle switch (`SW1`) for clean power isolation.
- **Astable Timing Stage:** An `NE555DR` (`U1`) operates in astable mode using `R10` (220 Ω), a panel-mount potentiometer (`R19`, `RK09L1140A2U` footprint — value selectable to tailor the desired flash frequency range), `C1` (10 µF electrolytic), and `C2` (100 nF control-pin decoupling).
  - Nominal blink frequency scales with the standard astable relationship: `f ≈ 1.44 / ((R10 + 2 * R19) * C1)`
- **Low-Side MOSFET Switching:** Instead of sinking the entire LED array load directly through the 555 output stage, `U1` drives an `IRFU014PBF` N-channel MOSFET (`U2`) through a 220 Ω gate resistor (`R9`). This keeps timer dissipation low and provides generous current headroom.
- **Balanced LED Matrix:** 24 red through-hole LEDs (`LTL-1CHEE`) are arranged along the heart profile as **8 parallel branches of 3 LEDs in series**. Assuming ~2.0 V forward voltage per LED (~6.0 V per branch), each 220 Ω series resistor (`R1–R8`) limits branch current to ~13.6 mA, yielding an estimated total array draw of **~110 mA at 9 V**.

---

## Key Specifications

| Parameter | Specification |
| :--- | :--- |
| **Supply Voltage** | 9 V DC |
| **Oscillator IC** | NE555DR (Astable Configuration) |
| **Power Switch** | IRFU014PBF N-Channel MOSFET (Low-Side) |
| **LED Topology** | 24x Red THT LEDs (8 Parallel × 3 Series) |
| **Branch / Total Current** | ~13.6 mA per branch / ~110 mA total (est. at 9 V) |
| **CAD Environment** | Altium Designer |
| **Prototyping Process** | DIY Toner Transfer, Chemical Etching & Hand Assembly |

---

## Bill of Materials (Summary)

Full sourcing and footprint data are available in [`manufacturing/bom.csv`](manufacturing/bom.csv).

| Designator | Part / Value | Qty | Role |
| :--- | :--- | :---: | :--- |
| `U1` | NE555DR | 1 | Astable timer / oscillator |
| `U2` | IRFU014PBF | 1 | Low-side N-channel MOSFET driver |
| `D1–D24` | LTL-1CHEE (Red THT) | 24 | Heart-perimeter LED array |
| `R1–R8` | 220 Ω (1/4 W) | 8 | LED branch current limiting |
| `R9, R10` | 220 Ω (1/4 W) | 2 | Gate drive & 555 discharge timing |
| `R19` | Potentiometer (`RK09L1140A2U`) | 1 | Adjustable blink-rate control |
| `C1` | 10 µF Electrolytic | 1 | Timing capacitor |
| `C2` | 100 nF Ceramic | 1 | Control-pin noise decoupling |
| `SW1` | A105SYCB04 | 1 | Power toggle switch |
| `J1` | TSW-102-12-T-S | 1 | 9 V DC power header |

---

## Fabrication & Documentation

- **Schematic:** View the clean single-sheet schematic in [`docs/schematic.pdf`](docs/schematic.pdf).
- **PCB Fab House Ready:** [`manufacturing/gerbers.zip`](manufacturing/gerbers.zip) contains complete RS-274X Gerber layers and Excellon NC Drill files ready for upload to JLCPCB, PCBWay, or equivalent fab houses.
- **DIY Manufacturing:** Layout clearances and trace widths were routed to remain practical for home fabrication via glossy-paper laser toner transfer, acid etching, manual drilling, and through-hole soldering.

---

## Repository Structure

```text
heart-led-pcb/
├── hardware/           # Altium Designer source files (.PrjPcb, .SchDoc, .PcbDoc, .OutJob)
├── docs/               # Exported single-sheet schematic PDF (schematic.pdf)
├── manufacturing/      # Fab-ready Gerber/NC Drill archive (gerbers.zip) and BOM (bom.csv)
└── assets/             # 3D CAD render and assembled prototype photography
```

---

## Engineering Retrospective (Rev 2 Roadmap)

Notes logged after physical assembly and testing for a future revision:
- **Discharge Pin Protection:** Increase `R10` from 220 Ω to ≥1 kΩ to reduce peak sink current into the NE555 `DISCH` pin during capacitor discharge (~40 mA at 9 V in Rev 1).
- **Input Protection:** Add a series Schottky diode or P-channel MOSFET on `J1` for reverse-polarity protection.
- **Reference Designator Cleanup:** Standardize the MOSFET designator from `U2` to `Q1`.

---

## License

This hardware design (schematics, PCB layout, and manufacturing files) is licensed under the **CERN Open Hardware Licence Version 2 - Permissive (`CERN-OHL-P-2.0`)**. See the [`LICENSE`](LICENSE) file for details.

---

## Author

**Ümit Karakuş** — Electrical & Electronics Engineering  
Portfolio & Projects: [https://uw1tk.github.io/](https://uw1tk.github.io/)
