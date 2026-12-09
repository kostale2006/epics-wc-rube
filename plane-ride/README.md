# Airplane System – Rube Goldberg Machine (EPICS Wabash Center, Fall 2026)

## Overview

The airplane is one step of the Rube Goldberg machine. A ball arrives in the ball compartment under the airplane's nose, which triggers the release. The plane slides down two guide rods under its own weight. At the bottom, the ejection pin pushes the ball out onto the ball ramp, and the motor winds the plane back up to its starting position.

**Operating sequence:** idle → winding → holding → releasing → done (+ fault state)

## Status

**Design is complete in CAD. Manufacturing, assembly, and physical testing remain.**

- Mechanical parts: fully modeled, not yet printed or assembled
- Controller PCB: designed in KiCad (ERC/DRC checked); bare PCBs fabricated and received; components not yet obtained or soldered
- Controller logic: simulated in Wokwi; not yet tested on hardware

## Major Components

| Subsystem | Description |
|---|---|
| Motion system | Plane slides on two 4 mm carbon-fiber guide rods through PTFE sliders in its engines |
| Winding mechanism | DC motor, GT2 pulleys, one-way bearing, and spool with fishing line wind the plane up; an off-power electromagnetic brake holds it and is energized to release |
| Ball compartment | Under the plane's nose; holds the ball during the plane's descent |
| Ejection pin | Fixed pin that pushes the ball out of the compartment |
| Final ball ramp section | Two-rail curved ramp that joins the plane smoothly |
| Ball ramp support | Plate with press-fit holes for the rail ends and ears that sit under the carbon-fiber rod holder |
| Plane stop sensor triggering | Hall effect sensor mount with protective cover; magnetic triggering fin on the plane |
| Ball passing IR sensor triggering | IR sensor mount for contactless ball detection |
| Controller PCB | Custom board that runs the winding, holding, and release sequence, drives the motor and brake, and reads the sensors |

## Repository Structure

```
Airplane/
├── README.md
├── CAD/
│   ├── Plane_STEP.zip              Full airplane assembly as a STEP file (unzip; opens in SolidWorks, Fusion, etc.)
│   └── PARTS.zip                   Each part and sub-assembly as its own STEP file
└── Electronics/
    └── Plane_Controller_RevC.zip   Complete KiCad project for the controller PCB
```

**Inside Plane_Controller_RevC.zip:**
- `Plane_Controller.kicad_pro`: KiCad project file (open this first)
- `Plane_Controller.kicad_pcb` and `*.kicad_sch`: PCB layout and schematic sheets
- `Schematic.pdf`: schematic for viewing without KiCad
- `Gerbers_RevC/`: fabrication files used to manufacture the PCB
- `BOM.csv`: bill of materials
- `firmware/`: controller code
- `README.md`: detailed notes on the controller board
- Custom libraries, 3D models, and other supporting files

The CAD was made with direct modeling (no feature history), so the STEP file (zipped because of GitHub's file size limit) contains the full geometry. Individual parts in `CAD/PARTS.zip` can be edited separately or exported as STL for 3D printing.

## Design Notes

- **Simplicity first:** the design uses as few moving and powered parts as possible to reduce points of failure (supports the DFMEA). Examples: passive ball ramp, fixed ejection pin, non-contact sensors.
- **No power on the plane:** the original carriage concept would have needed batteries on the moving part. The guide-rod design keeps the motor, brake, and electronics stationary, which reduces maintenance for the community partner.

## Next Steps

1. Print and assemble the mechanical parts; check fit and clearances.
2. Obtain components and solder the controller PCB; upload and test the controller code.
3. Test the winding, holding, and release sequence on the track, along with the Hall effect plane stop and IR ball detection sensors.
4. Integrate the airplane with the ball ramp.
