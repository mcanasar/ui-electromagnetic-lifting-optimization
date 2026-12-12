# ui-electromagnetic-lifting-optimization
Design and Energy-Efficiency Optimization of a U-I Electromagnetic Lifting System (MATLAB &amp; Python) – MSKÜ EEE 3003
# Design and Energy-Efficiency Optimization of a U-I Electromagnetic Lifting System

**Course:** EEE 3003 – Electromechanical Energy Conversion (Experiment 5: Design Project)  
**Institution:** Muğla Sıtkı Koçman University, Department of Electrical and Electronics Engineering  
**Date:** December 13, 2026  

## Team Members
* **Mahmut Can Aşar** (230702008)
* **Ebrar Azra Arslan** (230702061)
* **Gamze Aksoy** (230702079)

**Instructors:** Asst. Prof. Dr. Rıdvan Keskin & Res. Asst. Dr. Ali Can Erüst  

---

## Project Overview
This repository contains the MATLAB and Python implementations for the nonlinear magnetic modeling, winding design, grid-search optimization, load-dependent current optimization, Pareto mass–power trade-off analysis, and literature validation of a **50 kg (981 N) U-I electromagnetic lifting system** with a nominal **2 mm air gap per pole**.

### Key Results
* **Design Space Evaluated:** 62,448 candidates (2,444 feasible, 602 Pareto-optimal)
* **Selected Minimum-Loss Design:** AISI 1010 steel core ($a = 60\text{ mm}$), $N = 450\text{ turns}$, AWG 15 copper wire ($I = 4.2802\text{ A}$, $R_{80^\circ\text{C}} = 2.134\ \Omega$)
* **Design Copper Loss Reduction:** Reduced from **63.87 W** (reference) to **39.10 W** (**38.79%** reduction)
* **Load-Dependent Current Optimization:** Further reduced average copper loss across 10–50 kg loads to **23.44 W** (**40.05%** operating reduction; **63.30%** combined reduction)
* **Cross-Verification:** All 20 nominal parameters agreed between MATLAB and Python within a tolerance of $0.01\%$ (max relative difference: $2.96 \times 10^{-13}\%$)

---

## Repository Structure
* `matlab/` – Magnetic circuit models (linear, nonlinear, improved with fringing & leakage), coil calculations, air-gap force analysis, and literature validation scripts.
* `python/` – Discrete grid search, load-dependent current optimization, MATLAB–Python cross-verification, Pareto front analysis, and ARMCO pure iron comparison.
* `results/` – Generated CSV datasets (`Design_Comparison.csv`, `Force_Analysis_Results.csv`, `Operating_Optimization_Results.csv`).
* `figures/` – Simulation and optimization plots included in the final report.
* `report/` – Final project report (`EEC_Group_Report_Final.pdf`).

---

## How to Run (Reproducibility)
1. **MATLAB Scripts:** Run the scripts inside `matlab/` in the following order to generate the base calculation CSV files:
   1. `BH_Curve.m`
   2. `LinearModel.m`
   3. `NonlinearModel.m`
   4. `ImprovedModel.m`
   5. `CoilCalculations.m`
   6. `ForceAnalysis.m`
   7. `LiteratureValidation.m`
2. **Python Scripts:** Install dependencies (`pip install -r requirements.txt`) and run the scripts inside `python/` in order:
   1. `magnetic_model.py`
   2. `coil_design.py`
   3. `design_optimization.py`
   4. `operating_optimization.py`
   5. `verification.py`
   6. `mass_optimization.py`
   7. `material_comparison.py`
