# 8-Channel 12-bit DAC with V-I Converters – 4-Layer PCB (Altium Designer)

An 8-channel 12-bit DAC controlling voltage-to-current (V-I) converters based on an operational amplifier and an NMOS or PMOS transistor.

This was a university course project (5th semester). The schematic was provided by the instructor; my task was to turn it into a manufacturable **4-layer PCB**: component placement, routing, stack-up and design-rule setup, and generation of production files (Gerbers).

<!-- IMAGE: hero shot of the board, e.g. top-view 3D render -->
![Board – top 3D view](images/3d_top.png)

---

## Project at a glance

| | |
|---|---|
| **Tool** | Altium Designer |
| **Board size** | 47.5 mm × 65.5 mm (as small as possible – an instructor requirement) |
| **Layers** | 4 (Signal / GND / PWR / Signal) |
| **Design rules** | EuroCircuits Class 6C |
| **Controlled impedance** | 50 Ω single-ended traces |
| **Deliverables** | Altium project, BOM, Gerber files, documentation |

---

## Circuit overview

Schematic (2 sheets: main sheet + V-I converter channels):

<!-- IMAGE: schematic sheets -->
![Schematic – main sheet](images/schematic_main.png)
![Schematic – V-I converters](images/schematic_vi.png)

---

## Layer stack-up

| # | Layer | Purpose |
|---|-------|---------|
| 1 | Top | Signal routing + components |
| 2 | Int 1 | **GND** plane |
| 3 | Int 2 | **PWR** plane |
| 4 | Bottom | Signal routing + components |

<!-- IMAGE: stack-up table (from the Altium Board Stack Report) -->
![Layer stack-up](images/stackup.png)

Components are placed on **both sides** of the board: the top side holds the ICs, capacitors and connectors, the bottom side holds the output-stage MOSFETs and their resistors.

---

## Design decisions

- **Design rules:** based on the EuroCircuits Class 6C specification (minimum track width 0.2 mm).
- **Trace width:** most traces use a preferred width of 0.255 mm, which gives a characteristic impedance of 50 Ω for the chosen stack-up.
- **Decoupling connections:** where a decoupling capacitor is connected directly to an IC without a via, the trace width was set equal to the pad width.
- **Drain current paths:** traces carrying the transistor drain current were widened to handle higher current.
- **Differential pair rules:** preferred parameters were configured, but no differential pairs were needed in this design.
- **Planes:** dedicated GND and PWR layers; the power plane is split into separate regions.
- **Isolation:** the I²C isolator separates the digital and analog sides of the board.

---

## Layer-by-layer views

### Top layer
<!-- IMAGE -->
![Top layer](images/layer_top.png)

### Internal layer 1 – GND
<!-- IMAGE -->
![GND plane](images/layer_gnd.png)

### Internal layer 2 – PWR
<!-- IMAGE -->
![PWR plane](images/layer_pwr.png)

### Bottom layer
<!-- IMAGE -->
![Bottom layer](images/layer_bottom.png)

---

## Assembly and 3D views

<!-- IMAGE: assembly drawing / component placement -->
![Assembly – top](images/assembly_top.png)
![Assembly – bottom](images/assembly_bottom.png)

<!-- IMAGE: 3D views -->
![3D view – top](images/3d_top_izo.png)
![3D view – bottom](images/3d_bottom_izo.png)


**Note:** Full BOM is included in the project files.

---

## Repository contents

```
├── README.md
└── <project-name>.zip   # full Altium Designer project
```

The `.zip` archive contains everything needed to open the project in Altium Designer: schematics, PCB document, libraries and project outputs (BOM, Gerber files and the documentation required by the instructor).

---

## What I did

- Placed components on both sides of the board, aiming for a compact board size
- Defined the 4-layer stack-up and the matching trace widths for 50 Ω
- Set up design rules according to EuroCircuits Class 6C and ran DRC
- Routed the board and prepared the GND and PWR planes
- Generated production files (Gerbers) and the BOM

## Notes

- **The schematic was provided by the course instructor as a draft.** My work included completing it: finding the required components and their 3D models, and adding missing elements.
- This is a student project; the board was designed and checked in software, and was not part of a production run.
