# Cropped Delta-Wing RC Aircraft

> Group engineering project | Aero Club, Nitte

[![Project](https://img.shields.io/badge/Project-Cropped%20Delta%20Wing-17365D)](https://github.com/vinodbuilds/cropped-delta-wing-aircraft)
[![Domain](https://img.shields.io/badge/Domain-Aerospace%20%7C%20RC%20Aircraft-607D8B)](https://github.com/vinodbuilds/cropped-delta-wing-aircraft)
[![Documentation](https://img.shields.io/badge/Documentation-Final%20report%20transcribed-blue)](docs/final-project-report.md)

## Overview

This repository documents a **group engineering project** carried out in the Aero Club at Nitte: the design and development of a cropped delta-wing radio-controlled aircraft.

The project brings together aerodynamic research, airfoil evaluation, wing and fuselage geometry, control-surface design, component selection, weight estimation, CAD modelling, and structural analysis. The aircraft uses a tailless cropped-delta configuration with elevons and a rudder, with winglets included in the design.

The repository is maintained and documented by **Vinod S Shanbogue**. The aircraft itself was developed as a group project; this repository does not claim that the design or build was an individual effort.

## Project highlights

- Cropped delta-wing planform designed for a sub-1 m wingspan constraint.
- Airfoil comparison at a reported Reynolds number of 200,000.
- NACA 0008 and NACA 0012 selected for different wing regions in the final report.
- Wing, fuselage, vertical stabilizer, rudder, elevon, and centre-of-gravity design.
- Propulsion, radio-control, battery, ESC, propeller, and servo selection.
- Design workflow involving XFLR5, SolidWorks, and ANSYS.

## Key aircraft specifications

| Parameter | Reported value |
|---|---:|
| Wing configuration | Cropped delta |
| Wingspan | 27.559 in (700 mm) |
| Root chord | 16.535 in (420 mm) |
| Tip chord | 5.13 in (130.28 mm) |
| Mean aerodynamic chord | 11.506 in (292.26 mm) |
| Wing area | 298.525 in² (approximately 0.1926 m²) |
| Aspect ratio | 2.54 |
| Taper ratio | 0.30 |
| Leading-edge sweep | 50° |
| Trailing-edge sweep | 20° |
| Fuselage length | 18.661 in |
| Estimated total aircraft weight | 0.520 ± 0.100 kg |

These values are transcribed from the project report and should be treated as reported design values, not independently re-measured values.

## Repository structure

```text
cropped-delta-wing-aircraft/
├── README.md
├── CONTRIBUTING.md
├── .gitignore
├── docs/
│   ├── README.md
│   └── final-project-report.md
├── design/
│   └── README.md
├── fabrication/
│   └── README.md
├── media/
│   └── README.md
└── results/
    └── README.md
```

### Where to add files

| Folder | What belongs here |
|---|---|
| `docs/` | Final report, technical notes, calculations, references |
| `design/` | SolidWorks parts/assemblies, XFLR5 projects, airfoil files, drawings, ANSYS models |
| `fabrication/` | Material details, build sequence, assembly notes, component installation |
| `media/` | Aircraft photographs, CAD renders, diagrams, build and flight videos |
| `results/` | Simulation exports, plots, measured data, flight-test logs and observations |

Use descriptive filenames and keep original source files whenever possible. Do not upload generated exports in place of editable design files if the source files are available.

## Engineering workflow

1. **Research and concept selection** — compare delta-wing configurations and establish project constraints.
2. **Aerodynamic design** — evaluate airfoils and wing geometry using XFLR5.
3. **CAD development** — model the wing, fuselage, stabilizers, and control surfaces in SolidWorks.
4. **Structural assessment** — use ANSYS for the structural/flow analyses documented in the report.
5. **Component selection** — document propulsion, radio-control, battery, ESC, propeller, and servo choices.
6. **Fabrication and integration** — add verified build photographs and assembly records.
7. **Testing and evaluation** — publish actual test conditions, observations, and measured results when available.

## Project documentation status

- [x] Final-report content organized into a readable technical document.
- [x] Main aircraft geometry and reported component specifications documented.
- [ ] Add original SolidWorks and XFLR5 project files.
- [ ] Add ANSYS model files and analysis exports.
- [ ] Add fabrication photographs and assembly documentation.
- [ ] Add flight-test evidence and measured performance data.

## Attribution

**Repository documentation and maintenance:** Vinod S Shanbogue  
**Project:** Aero Club, Nitte — group engineering project

The project is presented as group work. This repository highlights the documentation maintained here and does not imply sole authorship of the aircraft design, analysis, or fabrication.

## Notes on technical data

The report contains some calculations and labels that may require checking against the original simulation files or engineering worksheets. In particular, calculated lift/drag values, battery discharge-rating arithmetic, and some units should be independently verified before being reused for design decisions. Reported values are retained as reported and are not represented as validated flight-test results.

## Usage

This repository is an educational engineering record. No open-source license has been selected yet; unless a license is added, reuse of the repository's content is not automatically permitted. Third-party references and software remain subject to their respective terms.

---

<p align="center"><sub>A documented group engineering project in RC aircraft design.</sub></p>
