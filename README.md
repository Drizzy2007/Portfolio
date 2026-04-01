# CFD Analysis of NACA 5412 High-Camber Airfoil using ANSYS Fluent

![ANSYS](https://img.shields.io/badge/ANSYS-Fluent%202020%20R1-yellow?style=for-the-badge)
![CFD](https://img.shields.io/badge/CFD-Turbulent%20Flow-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-green?style=for-the-badge)
![Year](https://img.shields.io/badge/Academic%20Year-2025--26-orange?style=for-the-badge)

> A research-level Computational Fluid Dynamics (CFD) study of the NACA 5412 high-camber airfoil,
> investigating aerodynamic performance under fully turbulent flow conditions at Re ≈ 3.1 × 10⁶.

---

## 👤 Author

**Dhairya Verma**
3rd Year, B.E. Mechanical Engineering
Shri G.S. Institute of Technology and Science (SGSITS), Indore
Academic Year: 2025–26

---

## 📌 Project Overview

This project presents a structured 2D CFD simulation of the **NACA 5412 airfoil** using
**ANSYS Fluent 2020 R1**. The NACA 5412 is a high-camber profile with:

- Maximum camber: **5% chord**
- Camber-line apex: **40% chord**
- Maximum thickness: **12% chord**

The study evaluates key aerodynamic quantities including velocity fields, static pressure
distribution, lift/drag coefficients, and wake characteristics.

---

## 🎯 Objectives

- Characterise the velocity and pressure fields at Re ≈ 3.1 × 10⁶
- Quantify lift and drag coefficients and assess their convergence behaviour
- Validate the k-ω SST turbulence model for external aerodynamic flows
- Analyse wake structure and boundary-layer behaviour

---

## ⚙️ Simulation Setup

| Parameter | Value |
|---|---|
| Solver | ANSYS Fluent 2020 R1 |
| Flow type | 2D, Steady, Turbulent |
| Freestream velocity | 45.6 m/s |
| Air density | 1.225 kg/m³ |
| Dynamic viscosity | 1.802 × 10⁻⁵ Pa·s |
| Reynolds number | 3.10 × 10⁶ |
| Turbulence model | k-ω SST |
| Turbulence intensity | 5% |
| Turbulent viscosity ratio | 10 |
| Mesh type | Structured Quadrilateral |
| Total mesh elements | ~120,000 |
| y⁺ | ≈ 1 |
| Convergence criterion | Residuals < 10⁻⁶ |
| Nodes = 200500 | 

---

## 📐 Mesh Details

- **Domain:** C-type topology — semi-circular inlet (radius = 20c), downstream extent = 25c
- **Method:** Face Meshing with mapped quadrilaterals (ANSYS Meshing 2020 R1)
- **Refinement zones:** Leading-edge O-grid, airfoil surface layer, wake corridor, far-field
- **Quality:** Orthogonal quality > 0.92 | Skewness < 0.15 | Aspect ratio < 25

---

## 📊 Key Results

| Coefficient | Value |
|---|---|
| Lift Coefficient (CL) | 0.58 |
| Drag Coefficient (CD) | 0.013 |
| Lift-to-Drag Ratio (L/D) | ~44.6 |

- ✅ Fully attached boundary-layer flow across entire chord
- ✅ Peak velocity: 62.4 m/s (1.37 × U∞) at ~12–15% chord
- ✅ Strong leading-edge suction peak: −1,120 Pa
- ✅ Stagnation pressure at leading edge: +1,270 Pa
- ✅ All residuals converged below 10⁻⁶ within 260 iterations
- ✅ Narrow, well-organised trailing-edge wake (~3% chord width)

---

## 🖼️ Results Gallery

| Velocity Contours | Pressure Distribution |
|---|---|
| ![velocity](results/contour_velocity.png) | ![pressure](results/pressure_distribution.png) |

| Drag Coefficient Convergence | Lift Coefficient Convergence |
|---|---|
| ![drag](results/drag_coefficient.png) | ![lift](results/lift_coefficient.png) |

| Velocity Vectors (X) | Velocity Vectors (Y) |
|---|---|
| ![vecx](results/VelocityVector_X.png) | ![vecy](results/VelocityVector_Y.png) |

---

## 📁 Repository Structure
```
NACA5412-CFD-Analysis/
│
├── report/
│   └── NACA5412_CFD_Report_v4.pdf       # Full IEEE-style technical report
│
├── results/
│   ├── contour_velocity.png             # Velocity magnitude contours
│   ├── pressure_distribution.png        # Static pressure contours
│   ├── drag_coefficient.png             # Drag coefficient convergence
│   ├── lift_coefficient.png             # Lift coefficient convergence
│   ├── Scaled_residuals.png             # Solver residuals history
│   ├── VelocityVector_X.png             # X-velocity vector plot
│   ├── VelocityVector_Y.png             # Y-velocity vector plot
│   ├── Velociry_vector.png              # Full-domain velocity vectors
│   └── sepration_flow.png              # Near-trailing-edge detail
│
├── geometry/
│   └── NACA5412.png                     # Airfoil profile with camber line
│
├── mesh/
│   └── Mesh.png                         # Structured mesh screenshot
│
└── README.md
```

---

## 📚 References

1. Abbott & von Doenhoff — *Theory of Wing Sections* (Dover, 1959)
   → https://archive.org/details/theoryofwingsect0000abbo_s8b4

2. Drela — *XFOIL: An analysis and design system for low Reynolds number airfoils* (Springer, 1989)
   → https://doi.org/10.1007/978-3-642-84010-4_1

3. Rumsey & Vatsa — *Comparison of turbulence model predictive capabilities* (AIAA 93-0192, 1993)
   → https://doi.org/10.2514/6.1993-192

4. ANSYS Inc. — *ANSYS Fluent Theory Guide*, Release 2020 R1
   → https://www.ansys.com/products/fluids/ansys-fluent

5. Menter — *Two-equation eddy-viscosity turbulence models* (AIAA J., 1994)
   → https://doi.org/10.2514/3.12149

6. Roache — *Perspective: A method for uniform reporting of grid refinement studies* (JFE, 1994)
   → https://doi.org/10.1115/1.2910291

---

## 🔭 Future Work

- [ ] Angle-of-attack sweep (−4° to +18°) to generate full polar curves
- [ ] Pressure coefficient Cp(x/c) distribution extraction
- [ ] Comparative study: NACA 2412 vs NACA 5412
- [ ] Formal GCI grid independence study (3-level refinement)
- [ ] Turbulence model sensitivity: SST vs Spalart-Allmaras vs Realizable k-ε
- [ ] 3D finite-span simulation for induced drag analysis

---

## 🛠️ Tools Used

- **ANSYS Fluent 2020 R1** — CFD solver
- **ANSYS Meshing 2020 R1** — Mesh generation
- **ANSYS SpaceClaim / DesignModeler** — Geometry preparation

---

## 📄 License

This project is submitted as an academic technical report.
Feel free to use it for learning and reference purposes.

---

*If you found this useful, consider giving it a ⭐ on GitHub!*
