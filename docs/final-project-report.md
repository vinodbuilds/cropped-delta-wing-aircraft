# Cropped Delta-Wing RC Aircraft — Project Report

> **Project context:** Aero Club, Nitte — group engineering project  
> **Repository documentation:** Vinod S Shanbogue  
> **Document status:** Technical content transcribed and organized from the supplied final project report. Original report page layout and figures are not reproduced here.

## 1. Overview

The project focused on the design of a radio-controlled (RC) aircraft using a cropped delta-wing configuration. The design was developed around aerodynamic performance, manoeuvrability, structural requirements, component availability, and the dimensional constraint that the wingspan remain below 1 m.

A cropped delta wing has a cut-off wing tip. The report identifies the configuration as a way to retain useful delta-wing characteristics while modifying the tip region. The selected aircraft concept is tailless, using elevons for combined pitch and roll control and a rudder for yaw control. Winglets were also incorporated into the design.

### Project objectives

- Develop a cropped delta-wing RC aircraft configuration.
- Evaluate candidate airfoils using aerodynamic analysis.
- Design the wing, fuselage, control surfaces, and stabilizing surfaces.
- Select materials and RC electronic components.
- Assess the design using computational tools and engineering calculations.

### Design philosophy

The design process combined theoretical study, computational modelling, and practical design constraints. The report identifies XFLR5 for airfoil and aerodynamic evaluation, SolidWorks for aircraft geometry and integration, and ANSYS for structural and flow-related analysis.

## 2. Design approach

### 2.1 Constraints

The report identifies the following design considerations:

- **Regulatory/competition:** wingspan limited to less than 1 m under the project rules.
- **Physical:** sufficient stiffness and strength to withstand expected aerodynamic loads and manoeuvres.
- **Performance:** aerodynamic efficiency, stability, stall behaviour, and control effectiveness.
- **Practical:** lightweight construction and suitable internal space for the aircraft components.

### 2.2 Concept selection

A pure triangular delta wing was considered. The cropped delta configuration was selected in the report as a design intended to reduce some of the disadvantages associated with a pure triangular planform.

The final concept is tailless and uses:
- Elevons on the trailing edge for pitch and roll control.
- A rudder for yaw control.
- Winglets on both sides of the wing, above and below, as part of the design.

### 2.3 Research basis

The report describes research into basic aerodynamics, airfoil selection, wing-tail configurations, RC electronics, and propeller dimensions. It references *Introduction to Flight* by John D. Anderson, XFLR5 learning material, research papers, technical websites, and aircraft-design resources.

## 3. Aerodynamic design

### 3.1 Airfoil evaluation

Candidate airfoils were compared in XFLR5. The report states a Reynolds number of 200,000 and compares lift coefficient (Cl), drag coefficient (Cd), lift-to-drag ratio (Cl/Cd), pitching-moment coefficient (Cm), optimal angle (OA), and stall angle.

The following values are transcribed from the final report:

| Airfoil | Cl | Cd | Cl/Cd | Cm | Optimal angle | Stall angle |
|---|---:|---:|---:|---:|---:|---:|
| NACA 0008 | 0.42 | 0.011 | 40.3 | -0.003 | 3.5° | 8.5° |
| NACA 0012 | 0.6467 | 0.0130 | 49.74 | -0.026 | 4.5° | 11° |
| NACA 0006 | 0.3338 | 0.0079 | 42.52 | -0.0112 | 2.5° | 7.5° |
| S8035 | 0.7828 | 0.014 | 55.91 | -0.0195 | 6° | 13.5° |
| FX 77-080 | 0.5823 | 0.014 | 41.98 | -0.0195 | 5° | 8.5° |
| NACA 0020 | 0.5823 | 0.0138 | 41.98* | -0.0195 | 5° | 9° |
| NACA 0018 | 0.916 | 0.018 | 50.89 | -0.0075 | 8° | 8.5° |

*The NACA 0020 lift-to-drag value is reproduced as shown in the report; it should be checked against the original XFLR5 export.*

### 3.2 Reported airfoil arrangement

The final report describes a combination of:
- **NACA 0008** near the root region.
- **NACA 0012** toward the tip region.

The stated rationale is to manage thickness distribution and the trade-off between aerodynamic drag, lift generation, and available internal structural space. The report describes the combination as a way to maintain a more uniform wing surface while accommodating the structural arrangement.

The report includes airfoil comparison graphs and batch-analysis plots. Upload the original plots and XFLR5 project/export files into `results/airfoil-analysis/` when available.

### 3.3 Wing geometry

| Parameter | Reported value |
|---|---:|
| Wingspan | 27.559 in (700 mm) |
| Root chord | 16.535 in (420 mm) |
| Tip chord | 5.13 in (130.28 mm) |
| Mean aerodynamic chord (MAC) | 11.506 in (292.26 mm) |
| Wing area | 298.525 in² (approximately 0.1926 m²) |
| Aspect ratio | 2.54 |
| Taper ratio | 0.30 |
| Leading-edge sweep | 50° |
| Trailing-edge sweep | 20° |
| Elevon span | 10.63 in (270 mm) |
| Elevon root chord | 2.165 in (55 mm) |
| Elevon tip chord | 1.772 in (45 mm) |
| Elevon taper ratio | 0.8 |
| Elevon area | 0.392 in² (approximately 253.2 mm²) |
| Wing weight without servos | 0.135 kg |

The report gives aspect ratio as span squared divided by wing area and taper ratio as tip chord divided by root chord.

### 3.4 Wing design considerations

The design report discusses the following factors:

- **Wing planform:** cropped delta geometry selected for the intended manoeuvrability and speed characteristics.
- **Aspect ratio:** a relatively low aspect ratio was selected as part of the manoeuvrability-oriented design.
- **Taper ratio:** the reported value is 0.30.
- **Mean aerodynamic chord:** used as a reference for aerodynamic balance and centre-of-gravity placement.
- **Sweep:** leading-edge sweep is reported as 50°, with trailing-edge sweep of 20°.
- **Winglets:** included to influence wingtip-vortex behaviour and yaw stability.

The original report includes 2D, isometric, and side-view drawings. Add the source drawings or CAD exports under `design/drawings/`.

### 3.5 Lift and drag calculations

The report includes lift and drag calculations for the NACA 0008 and NACA 0012 regions using the standard dynamic-pressure form:

```
L = 0.5 × Cl × ρ × V² × A
D = 0.5 × Cd × ρ × V² × A
```

The report states an airspeed of 10 m/s and air density of 1.225 kg/m³ in the displayed calculations. It also lists mass-equivalent values alongside force calculations. Those labels and arithmetic should be checked against the original calculation sheet before being treated as validated results. The values are therefore not repeated here as confirmed aircraft lift or drag performance.

## 4. Fuselage design

The fuselage is divided into a main body and a nose section. The report describes the nose as providing space for the battery and helping with the intended centre-of-gravity arrangement. The main body is intended to provide structural support and integrate the wing.

| Fuselage parameter | Reported value |
|---|---:|
| Overall length | 18.661 in |
| Main-body length | 15.512 in |
| Nose length | 3.15 in |
| Nose height | 1.772 in |
| Nose width | 3.15 in |
| Tail-end height | 1.378 in |
| Tail-end width | 2.756 in |

The original report includes top and integrated wing/fuselage views. Upload the corresponding SolidWorks files and exported drawings into `design/fuselage/`.

## 5. Empennage and control surfaces

Although the aircraft is described as a tailless delta configuration, the design includes vertical stabilizing surfaces and a rudder.

### 5.1 Vertical stabilizer and rudder

| Parameter | Reported value |
|---|---:|
| Vertical stabilizer span | 5.906 in |
| Root chord | 6.299 in |
| Tip chord | 3.15 in |
| Rudder span | 4.724 in |
| Rudder width | 1.969 in |
| Rudder area | 9.3 in² |

The rudder is intended to provide yaw control. The report states that its area is approximately 30% of the vertical-stabilizer area.

### 5.2 Elevons

Elevons combine the functions of ailerons and elevators. They are positioned along the wing trailing edge and are used for roll and pitch control. Their reported dimensions are listed in the wing geometry table.

### 5.3 Centre of gravity

The report places the target centre of gravity at approximately 25% of the mean aerodynamic chord measured from the leading edge. The stated rationale is to position the CG slightly ahead of the aerodynamic centre to support longitudinal stability.

This is a design target from the report; the actual balance point should be confirmed on the completed aircraft.

## 6. Material selection

The report identifies the following construction materials:

| Component/use | Material or thickness |
|---|---|
| Wing, fuselage, winglets | Depron foam, 0.197 in sheet |
| Wing wrapping | Depron foam, 0.118 in sheet |
| Main wing spar | Balsa wood |
| Supporting spars | Reep wood (spelling retained from report; confirm material name) |

The report describes Depron as lightweight and suitable for shaping in model-aircraft construction.

## 7. Electronic and propulsion system

The following component details are transcribed from the final report. Verify exact product variants and installed components against photographs or purchase records before treating this as a final as-built bill of materials.

| Subsystem | Reported selection | Reported details |
|---|---|---|
| Motor | Hobbywing SkyWalker 2312SL 980KV | Report lists 21.2 A full-load current and 23.7 A burst current |
| ESC | Hobbywing SkyWalker 40A V2 | 40 A continuous; 55 A burst (10 s); 5 V / 3 A BEC |
| Battery | Orange 1500 mAh 3S 40C | 11.1 V nominal; 12.6 V full charge; 120 g |
| Transmitter/receiver | FlySky FS-i6 with FS-iA6B receiver | 2.4 GHz, 6-channel |
| Propeller | Orange propeller | 11 in diameter; 5.5 in pitch; glass-fibre material; 24 g |
| Servos | 9 g micro servos | 4.8–6.0 V; 1.8 kg·cm stall torque at 4.8 V |

### 7.1 Servo torque calculations

The final report includes servo torque calculations for elevon and rudder deflections of 15°, 30°, and 45°. The calculated values are retained in the original report source and should be checked against the intended control-surface geometry, airspeed, units, and servo-arm geometry before use for hardware sizing.

### 7.2 Battery rating note

The report names a 40C battery and separately calculates a required discharge rating of approximately 26.6C. Confirm the battery label and current calculation against the actual motor/propeller operating point before relying on this figure.

## 8. Weight breakdown

The following component weights are reproduced from the report:

| Component | Quantity | Reported weight (kg) |
|---|---:|---:|
| Wing | 1 | 0.178 |
| Fuselage | 1 | 0.0232 |
| Vertical stabilizer | 1 | 0.0055 |
| Motor | 1 | 0.075 |
| Propeller | 1 | 0.024 |
| Battery | 1 | 0.120 |
| Servo | 3 | 0.027 |
| Servo extension | 3 | 0.009 |
| ESC | 1 | 0.035 |
| Motor mount | 1 | 0.007 |
| Doublers | 6 | 0.039 |
| Y-connectors | 1 | 0.002 |
| Battery protection | 1 | 0.005 |
| Control set | 3 | 0.010 |
| Receiver | 1 | 0.015 |

**Reported total aircraft weight:** 0.520 ± 0.100 kg.

The total is reproduced as stated in the report. Recalculate the sum from the original weight sheet before using it as a verified mass.

## 9. Software and engineering tools

| Software | Role described in the report |
|---|---|
| XFLR5 | Airfoil analysis, aerodynamic coefficients, wing analysis, and stability/control evaluation |
| SolidWorks | 3D aircraft modelling and integration of wing, fuselage, stabilizers, and control surfaces |
| ANSYS | Structural assessment and flow-related simulation |

The report mentions structural stress/deformation assessment and external-flow analysis. Add the actual project files, solver settings, boundary conditions, mesh details, and result exports to make those analyses reproducible.

## 10. References

The following references are listed in the supplied report. Some original links were malformed by text extraction; links below are normalized where the destination could be identified. Check each destination before relying on it.

1. John D. Anderson, *Introduction to Flight*.
2. [Airfield Models — Straight, tapered and delta wing area formulas](https://airfieldmodels.com/information_source/math_and_science_of_model_aircraft/formulas/straight_tapered_and_delta_wing_area.htm)
3. [ResearchGate — Effects of taper ratio on aircraft wing aerodynamic parameters](https://www.researchgate.net/publication/328916565_Effects_of_Taper_Ratio_on_Aircraft_Wing_Aerodynamic_Parameters_A_Comparative_Study)
4. [Aviation Stack Exchange — Benefits of a cranked-arrow delta wing](https://aviation.stackexchange.com/questions/32085/what-are-the-benefits-of-a-cranked-arrow-delta-wing)
5. [Flite Test — The science behind an efficient winglet design](https://www.flitetest.com/articles/the-science-behind-an-efficient-winglet-design)
6. [NASA Technical Reports Server — Report 19690011658](https://ntrs.nasa.gov/citations/19690011658)
7. [Hamburg University of Applied Sciences — Aircraft Design: Wing Design](https://www.fzt.haw-hamburg.de/pers/Scholz/HOOU/Aircraft_Design_7_WingDesign.pdf)
8. [AIAA — DOI 10.2514/1.C034052](https://doi.org/10.2514/1.C034052)
9. [Flite Test — What if I want to design an airplane?](https://www.flitetest.com/articles/what-if-i-want-to-design-an-airplane)
10. [ResearchGate — Leading-edge vortex structure of nonslender delta wings at low Reynolds number](https://www.researchgate.net/publication/30769139_Leading_Edge_Vortex_Structure_of_Nonslender_Delta_Wings_at_Low_Reynolds_Number)
11. [Electronic Clinic — RC plane designing calculations, making and flight test](https://www.electroniclinic.com/rc-plane-designing-calculations-making-and-flight-test/)

The report also lists online video tutorials and XFLR5 learning resources. Add the exact video URLs and source PDFs if you still have them.

## 11. Items to add to the repository

To make this repository a complete engineering record, add the original project artefacts:

- SolidWorks part, assembly, and drawing files.
- XFLR5 project files, airfoil coordinate files, graphs, and batch-analysis exports.
- ANSYS project files, mesh/solver settings, and result plots.
- Aircraft photographs showing the wing, fuselage, winglets, control surfaces, and electronics installation.
- Fabrication and assembly photographs.
- Flight-test videos, test conditions, observations, and measured results, if flight testing was conducted.

---

**Attribution:** This is a group engineering project from Aero Club, Nitte. Repository documentation and maintenance are by Vinod S Shanbogue. The document records the supplied project report and does not claim sole authorship of the group design or engineering work.
