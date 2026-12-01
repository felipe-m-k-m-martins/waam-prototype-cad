# WAAM Prototype: CAD of the Adaptations

![Final assembly of the WAAM prototype in SolidWorks](images/assembly-iso.png)

Undergraduate research at the Welding Research Laboratory (COEME/DAMEC), UTFPR, on a wire arc additive manufacturing (WAAM) prototype (August 2025 to July 2026). The motion system of the machine already existed in the laboratory. My part was the CAD of the adaptations needed to turn it into a WAAM station and their integration with that existing system.

Besides the CAD, I designed the electrical and electronic architecture of the prototype: the drives for the NEMA 34 motors, the power supply, the limit switches and the interface with the welding power source, all controlled by an Arduino Mega with a RAMPS shield. It stayed at the design stage and was not implemented on the machine.

## What I designed

- **Base plate**, **table support** and **substrate support**: 6 mm ABNT 1020 steel plates, with manufacturing drawings and flat patterns (DXF) for cutting.
- **Glass panel**: 425 × 350 × 5 mm, with five Ø10 mm holes, placed on the table support.
- **Top plate**: 750 × 750 mm, with a central opening and two slots (flat pattern).
- **Electrical and electronic architecture** (design stage, not implemented): NEMA 34 drives, power supply, limit switches and interface with the welding power source, controlled by an Arduino Mega with a RAMPS shield. There are no drawings of it in this repository.
- **Final assembly** of a machine of about 600 × 600 × 1500 mm with a 400 × 400 × 400 mm work volume: the new parts placed on the existing motion system (linear guides, 20 mm ball screws and NEMA 34 motors).

The steel drawings use general tolerances to ABNT NBR ISO 2768 class mk and surface roughness N7 (ABNT NBR ISO 1302), in first angle projection.

## Parts

![3D models of the base plate, table support, glass panel and top plate](images/parts-3d.png)

| Base plate drawing | Table support drawing |
|---|---|
| ![Drawing of the base plate](images/base.png) | ![Drawing of the table support](images/table-support.png) |

Flat patterns in [`dxf/`](dxf/), the outlines used for cutting, drawn to the same scale:

![Flat patterns of the base plate, table support, substrate support and top plate, to the same scale](images/flat-patterns.png)

The substrate support has two versions in the files: the drawing shows a 425 × 350 mm plate with five Ø10 mm holes, the same outline as the glass panel, and the flat pattern is a 465 × 390 mm plate with four Ø10 mm holes. Check which one applies before cutting.

## Final assembly

The new parts placed on the existing machine: aluminium profile frame, linear guides and 20 mm ball screws on the three axes, NEMA 34 motors. The table support carries the glass panel and moves on the vertical axis.

<p align="center"><img src="images/assembly-front.png" alt="Front view of the assembly" width="420"></p>

## Repository contents

```
drawings/base.pdf                  base plate, 6 mm steel
drawings/table-support.pdf         table support, 6 mm steel
drawings/substrate-support.pdf     substrate support, 6 mm steel (425 x 350 mm version)
drawings/glass-panel.pdf           glass panel
dxf/base-flat.dxf                  flat pattern of the base plate
dxf/table-support-flat.dxf         flat pattern of the table support
dxf/substrate-support-flat.dxf     flat pattern of the substrate support (465 x 390 mm version)
dxf/top-plate-flat.dxf             flat pattern of the top plate
images/                            figures used in this README
```

The SolidWorks part and assembly files are not included: they build on models of the laboratory's earlier machine, which are not mine to publish.

## Credits

- Supervisor: Prof. Bruno Bellini Medeiros, Welding Research Laboratory, UTFPR.
- The original machine and its motion system were designed by earlier teams of the laboratory.

## Attribution and usage

This repository is shared for portfolio and educational purposes, with the authorization of the supervisor. No license is granted for reuse or redistribution. For other uses, contact me through [LinkedIn](https://www.linkedin.com/in/felipe-m-k-m-martins).

## Author

Felipe Martins, Mechatronics Engineering student at UTFPR, double degree at ENSTA.
