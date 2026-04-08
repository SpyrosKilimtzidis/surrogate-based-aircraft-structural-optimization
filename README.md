# surrogate-based-aircraft-structural-optimization
Surrogate-based structural optimization framework for full-aircraft configurations using FEM (NASTRAN) with static, buckling, and aeroelastic constraints.
# Aircraft Structural Optimization Framework (SBO)

## Overview

This repository presents a **surrogate-based structural optimization framework** for the sizing of full-aircraft configurations using high-fidelity **Finite Element Method (FEM)** analyses.

The framework integrates structural modeling, aeroelastic analysis, and optimization within a unified workflow, enabling efficient exploration of large design spaces while capturing **global load interactions across the entire aircraft**.

---

## Key Features

* Full-aircraft **FEM-based structural model**
* Integration with **MSC Nastran**
* Surrogate-Based Optimization (**SBO**) using **Kriging models**
* Automated structural sizing of:

  * Wing
  * Fuselage
  * Tail
* Multi-disciplinary constraint handling:

  * Static strength
  * Global buckling
  * Aeroelastic stability (flutter)

---

## Methodology

### Structural Modeling

* High-fidelity FEM model of a **full aircraft configuration**
* Includes:

  * Wing, fuselage, and tail structures
  * Composite and isotropic materials
* Elements:

  * Shell elements (CQUAD4)
  * Beam elements (CBEAM)

### Aerodynamic & Aeroelastic Modeling

* Aerodynamic loads computed via **Doublet Lattice Method (DLM)**
* Aeroelastic analysis:

  * Static aeroelastic response
  * Flutter analysis (NASTRAN SOL 145)

### Optimization Framework

* Objective: **Minimize structural mass**
* Design variables:

  * Thickness of skins, spars, ribs, frames
  * Structural layout parameters
* Optimization strategy:

  * **Surrogate-Based Optimization (SBO)**
  * Kriging surrogate models
  * Expected Improvement (EI) infill strategy

---

## SBO Strategy

Two optimization strategies are implemented:

* **Plan A:** Large initial sampling, fewer infill points
* **Plan B:** Smaller initial sampling, adaptive infill

Results show:

* Plan A → faster convergence
* Plan B → lighter and more balanced designs

---

## Workflow

1. Define structural design variables
2. Generate FEM model (NASTRAN input)
3. Run analyses:

   * Static
   * Buckling
   * Flutter
4. Extract responses (mass, constraints)
5. Train surrogate models (Kriging)
6. Select new design points via EI
7. Iterate until convergence

---

## Repository Structure

```
src/
  fem/             # FEM model generation and analysis
  aeroelastic/     # DLM and flutter analysis
  optimization/    # SBO (Kriging, EI, sampling)

examples/
  run_case.m       # Example optimization workflow
```

---

## Related Publication

**Kilimtzidis & Kostopoulos**
*Multidisciplinary Surrogate-Based Structural Optimization of a Full Aircraft Configuration* 

---

## Applications

* Aircraft structural sizing
* Composite airframe optimization
* Aeroelastic design
* Multidisciplinary Design Optimization (MDO)

---

## Requirements

* MATLAB
* MSC Nastran

---

## Author

Spyridon Kilimtzidis
PhD in Aerostructural Optimization

---

## License

MIT License
