# VLSI Logic Gates — Electric VLSI & KLayout

Custom digital logic gate design, physical layout, and functional verification using **Electric VLSI** and **KLayout**.

## Current Status
- **Uploaded:** 2-Input NMOS NOR gate (`Y = (A + B)'`) — schematic, physical layout, GDSII view, and simulation waveforms.
- **Upcoming:** Additional logic gates built in another lab session (such as Inverter, NAND, and CMOS gates) will be added in future updates.

## Repository Structure
- `design/` — Design and simulation source files:
  - `noname.jelib` — Electric VLSI library file (schematic & layout)
  - `nor2.gds` — Exported GDSII layout file
  - `nor2.spi` — SPICE netlist for functional simulation
- `images/` — Visual documentation and verification screenshots:
  - `schematic.png` — Electric VLSI schematic capture
  - `layout.png` — Electric VLSI physical cell layout
  - `klayout.png` — KLayout GDSII layer inspection
  - `waveform.png` — Functional simulation waveform

## 2-Input NMOS NOR Gate Verification

### Schematic (Electric VLSI)
![NMOS NOR Schematic](images/schematic.png)

### Physical Layout (Electric VLSI)
![NMOS NOR Electric Layout](images/layout.png)

### GDSII Layout View (KLayout)
![NMOS NOR KLayout View](images/klayout.png)

### Simulation Waveform & Truth Table
![NMOS NOR Simulation Waveform](images/waveform.png)

| Input A | Input B | Output Y (`(A + B)'`) |
| :---: | :---: | :---: |
| 0 | 0 | 1 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 0 |

## Design & Verification Workflow
1. **Schematic Entry:** Built the 2-input NMOS NOR pull-down network and load in Electric VLSI.
2. **Physical Layout:** Drew the transistor, diffusion, polysilicon, and metal layers in Electric VLSI and verified DRC/NCC checks.
3. **GDSII Inspection:** Exported `nor2.gds` and inspected the physical layers in KLayout.
4. **Functional Simulation:** Verified all four input combinations (`00`, `01`, `10`, `11`) against the NOR truth table.
5.
