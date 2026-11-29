# WAAM Prototype: CAD of the Adaptations

<p align="center"><img src="images/assembly.png" alt="Final assembly of the WAAM prototype in SolidWorks" width="380"></p>

Undergraduate research at the Welding Research Laboratory (COEME/DAMEC), UTFPR, on a wire arc additive manufacturing (WAAM) prototype (August 2025 to July 2026). The motion system of the machine already existed in the laboratory. My part was the CAD of the adaptations needed to turn it into a WAAM station and their integration with that existing system.

## What I designed

- **Base plate**, **table support** and **substrate support**: 6 mm ABNT 1020 steel plates, with manufacturing drawings and flat patterns (DXF) for cutting (the substrate support files are not in this repository yet).
- **Glass panel**: 425 × 350 × 5 mm, with five Ø10 mm holes.
- **Final assembly**: the new parts placed on the existing motion system (linear guides, 20 mm lead screws and NEMA 34 motors).

The steel drawings use general tolerances to ABNT NBR ISO 2768 class mk and surface roughness N7 (ABNT NBR ISO 1302), in first angle projection.

## Parts

![3D models of the base plate, table support and glass panel](images/parts-3d.png)

| Base plate drawing | Table support drawing |
|---|---|
| ![Drawing of the base plate](images/base.png) | ![Drawing of the table support](images/table-support.png) |

The flat patterns in [`dxf/`](dxf/) are the cutting outlines: the base plate is 750 x 750 mm and the table support is 519 x 534 mm.

## Repository contents

```
drawings/base.pdf                  base plate, 6 mm steel
drawings/table-support.pdf         table support, 6 mm steel
drawings/glass-panel.pdf           glass panel
dxf/base-flat.dxf                  flat pattern of the base plate
dxf/table-support-flat.dxf         flat pattern of the table support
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
