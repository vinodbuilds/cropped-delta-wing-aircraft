# Aircraft design files

Store the original design artefacts for the cropped delta-wing aircraft here.

## Suggested structure

```text
design/
├── README.md
├── cad/
│   ├── solidworks/
│   └── neutral-exports/
├── drawings/
│   ├── wing/
│   ├── fuselage/
│   └── control-surfaces/
├── airfoils/
│   └── coordinates/
└── calculations/
```

## Expected content

- SolidWorks parts, assemblies, and engineering drawings.
- Wing planform, dimensions, and geometry exports.
- Airfoil coordinate files and profile references.
- Centre-of-gravity and geometry calculations.
- ANSYS geometry/pre-processing files when they are design inputs.

The report documents a 700 mm wingspan, 420 mm root chord, 130.28 mm tip chord, 50° leading-edge sweep, and 20° trailing-edge sweep. Refer to [the final project report](../docs/final-project-report.md) for the full reported specification.

Keep editable/native files wherever possible. Identify the software/version and distinguish final geometry from intermediate iterations.
