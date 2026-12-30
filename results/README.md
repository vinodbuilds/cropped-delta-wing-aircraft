# Analysis, testing, and results

Store analysis outputs and verified test records here. Clearly distinguish simulation results, hand calculations, and measurements from a physical aircraft.

## Suggested structure

```text
results/
├── README.md
├── airfoil-analysis/
├── ansys/
├── calculations/
├── test-plans/
└── flight-logs/
```

## Project analysis to add

- XFLR5 airfoil comparison graphs and batch-analysis exports.
- Airfoil coordinate files and analysis settings.
- ANSYS model files, mesh information, solver settings, and result plots.
- Lift/drag calculations with units and assumptions.
- Flight-test plans, logs, and measured observations, if testing was conducted.

For each analysis, record the software/version, geometry, Reynolds number or flow conditions, assumptions, and units. For each physical test, include date, aircraft configuration, conditions, method, and measured data.

The final report lists airfoil analysis at a Reynolds number of 200,000. Treat its transcribed coefficients as report values until they have been checked against the original XFLR5 exports. Do not describe calculations as flight-test results.
