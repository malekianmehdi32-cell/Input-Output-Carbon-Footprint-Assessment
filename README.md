[README.md](https://github.com/user-attachments/files/35616313/README.md)
# Input–Output Carbon-Footprint Assessment

**Course:** Energy Systems Modeling  
**Exercise topic:** Input–Output Matrix  
**Author:** Mohammad Mehdi Malekian  
**Tools:** Microsoft Excel (XLSX/XLSB)

## Project overview

This coursework applies input–output analysis to examine interdependencies between economic
sectors, direct and indirect effects, and emissions embodied in imports and exports. The report
uses the Leontief production framework and discusses how input–output tables can support
cost allocation, bottleneck identification, energy and carbon-footprint tracing, and carbon-leakage
analysis.

## Main topics covered

### 1. Input–output analysis for industrial management
- Internal transactions matrix and technical-coefficient matrix.
- Leontief inverse, `(I − A)^−1`, to capture direct and indirect production requirements.
- Applications to internal cost allocation, transfer pricing, scenario analysis, and capacity
  bottleneck identification.
- Use of energy or emissions intensity vectors to trace embodied energy and carbon.

### 2. Direct and indirect effects
- Calculation of direct effects associated with changes in selected sectors.
- Calculation of total effects using the Leontief inverse.
- Derivation of indirect effects as the difference between total and direct effects.

The report presents the relationship:

```text
X = (I − A)^−1 F
```

where `A` is the technical-coefficient matrix and `F` is the final-demand change vector
used in the exercise.

### 3. Carbon leakage and embodied emissions
- Explanation of carbon leakage when production shifts from a regulated region to regions
  with less stringent environmental policies.
- Use of input–output tables and sectoral carbon-intensity coefficients to estimate emissions
  embodied in supply chains.
- Discussion of the Leontief model:

```text
x = Ax + y
x = (I − A)^−1 y
E = f(I − A)^−1 y
```

where `x` is sectoral output, `A` is the technical-coefficient matrix, `y` is final demand,
and `f` is the sectoral emissions-intensity vector.

### 4. Import- and export-related emissions and costs
- Calculation of emissions associated with imports and exports using sectoral carbon intensity.
- Estimation of indirect effects through the input–output matrix.
- Application of an assumed carbon cost of **USD 10 per tonne of CO₂** to estimate
  import-related avoided costs and export-related costs, as presented in the coursework.

The report states the resulting aggregate estimates as:
- Cost avoided due to imports: **USD 447,913,384**
- Cost imposed by exports: **USD 2,468,547,269**
- Net difference reported in the assignment: **USD 2,020,633,885**

These are the assignment's calculated results under its stated assumptions, not general
estimates for an economy.

## Repository structure

```text
Input-Output-Carbon-Footprint-Assessment/
├── README.md
├── Report/
│   └── Input_Output_Matrix_Assignment.pdf
└── Workbooks/
    ├── Question_2_Part_1.xlsx
    ├── Question_2_Part_2.xlsx
    ├── Question_3_Part_2.xlsx
    ├── Question_3_Parts_3_4_5.xlsx
    └── Question_3.xlsb
```

## Files

The PDF contains the written assignment and embedded calculation snapshots. The Excel
workbooks contain the accompanying calculations for the different questions and parts.
The original file contents have been preserved; only filenames and folder organization in
this ZIP have been made clearer for repository presentation.

## Notes and assumptions

- The carbon price used in the assignment's cost calculation is **USD 10/tCO₂**.
- The carbon-leakage example in the report is illustrative.
- Results depend on the input data, sector definitions, intensity coefficients, and assumptions
  used in the submitted workbooks.
