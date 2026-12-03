---
layout: project
title: Torque Wrench Design & Optimisation
description: Design and structural optimisation of a non-ratcheting, 3/8-inch drive horizontally indicating torque wrench rated for 600 in-lbf.
technologies: Fusion 360, ANSYS, MATLAB, Granta EduPack
image:
---

## 01. Project Overview

The objective of this project was to design a 
non-ratcheting, horizontally indicating torque wrench 
capable of delivering a rated torque of 600 in-lbf 
through a 3/8-inch square drive.

The project involved analytical modelling, finite 
element analysis, material selection and geometry 
optimisation to develop a lightweight, economical 
design that satisfies the specified mechanical 
performance requirements.  


### Design Requirements  
<br>
| Requirement | Specification |
|---|---:|
| Rated torque | 600 in-lbf |
| Square drive | 3/8 in |
| Minimum load point deflection | 1 in |
| Fatigue life | 100,000 cycles |
| Stress ratio | R = -1 |
| Static safety factor | ≥ 2 |
| Fracture safety factor | ≥ 2 |
| Fatigue safety factor | ≥ 1.5 |
| Assumed crack depth | 0.04 in |

Additional design objectives included minimising 
weight and material cost while considering 
machinability, recyclability and corrosion resistance.

---

## 02. Baseline Design Assessment

The supplied baseline design consisted of a uniform 
rectangular handle manufactured from M42 steel.

### 2.1 Baseline Geometry

<!-- Insert dimensioned baseline CAD model -->

| Parameter | Value |
|---|---:|
| Effective handle length | 16 in |
| Handle width | 0.450 in |
| Handle thickness | 0.500 in |
| Material | M42 steel |

### 2.2 Analytical Model

The torque wrench was initially modelled as a 
cantilever beam subjected to a transverse point load.

<!-- Insert free-body diagram -->

The analytical model was developed in MATLAB to 
calculate:

- Maximum bending stress
- Load point deflection
- Static safety factor
- Fracture safety factor
- Fatigue safety factor
- Weight and material cost

<!-- Insert analytical equations and derivations -->

### 2.3 Finite Element Analysis

A static structural analysis was conducted in ANSYS 
to assess the structural response of the baseline 
geometry.

<!-- Insert loading and boundary condition diagram -->

<!-- Insert normal stress contour -->

<!-- Insert directional deformation contour -->

### 2.4 Baseline Results

| Parameter | Analytical | FEM |
|---|---:|---:|
| Maximum normal stress (psi) | 35,556 | 45,735 |
| Load point deflection (in) | 0.4214 | 0.466 |
| Static safety factor | 10.41 | — |
| Fracture safety factor | 1.06 | — |
| Fatigue safety factor | 4.22 | — |

### 2.5 Discussion

<!-- Discuss the difference between analytical 
and FEM stress results. -->

<!-- Discuss the difference between analytical 
and FEM deflection results. -->

The baseline design failed to satisfy the minimum 
deflection and fracture safety factor requirements. 
This motivated further investigation into alternative 
materials and handle geometries.

---

## 03. Material Selection

Granta EduPack was used to investigate alternative 
materials based on their mechanical, economic and 
environmental properties.

### 3.1 Material Screening

The following materials were investigated:

- AISI 4130 steel
- Aluminium 7075-T6
- AISI 8620 steel
- AISI 4340 steel

<!-- Insert material comparison table -->

<!-- Insert Granta material selection charts -->

### 3.2 Material Selection Methodology

Material selection considered the relationship 
between stiffness, strength, fracture toughness 
and fatigue resistance.

Where material properties were provided as ranges, 
conservative values were selected for preliminary 
design calculations.

<!-- Explain the material performance index and
why AISI 4340 was selected. -->

### 3.3 Selected Material

AISI 4340 steel was selected for further development.

| Material property | Design value |
|---|---:|
| Young's modulus | 30.5 Mpsi |
| Poisson's ratio | 0.32 |
| Yield strength | 217 ksi |
| Fracture toughness | 71.9 ksi√in |
| Fatigue strength at 100,000 cycles | 104 ksi |
| Density | 0.284 lb/in³ |
| Material cost | $3/lb |

<!-- Specify exact heat treatment and Granta source -->

---

## 04. Geometry Optimisation

A parametric analytical model was developed in 
MATLAB to investigate the influence of material 
properties and handle dimensions on structural 
performance.

### 4.1 Design Variables

- Effective handle length
- Handle width
- Handle thickness
- Material selection

### 4.2 Design Constraints

Each design iteration was evaluated against the 
minimum deflection, static strength, fracture 
and fatigue requirements.

<!-- Insert MATLAB design feasibility plots -->

<!-- Insert comparison of design iterations -->

### 4.3 Final Geometry

| Parameter | Value |
|---|---:|
| Effective handle length | 18 in |
| Handle width | 0.455 in |
| Handle thickness | 0.260 in |
| Square drive | 0.375 in |

<!-- Insert final dimensioned CAD drawing -->

<!-- Insert isometric CAD render -->

---

## 05. Final Design Verification

### 5.1 Finite Element Model

<!-- Insert final mesh -->

<!-- Insert loads and boundary conditions -->

### 5.2 Normal Stress Distribution

<!-- Insert longitudinal normal stress contour -->

### 5.3 Load Point Deflection

<!-- Insert directional deformation contour -->

### 5.4 Additional Failure Analysis

<!-- Insert von Mises stress contour -->

<!-- Insert maximum principal stress contour -->

<!-- Insert fatigue assessment -->

### 5.5 Mesh Convergence

<!-- Insert mesh convergence table and plots -->

### 5.6 Results Summary

| Parameter | Analytical | FEM | Requirement |
|---|---:|---:|---:|
| Deflection (in) | 1.041 | 1.0854 | ≥ 1 |
| Normal stress (psi) | 66,880 | 63,000 | — |
| Static safety factor | 3.245 | TBD | ≥ 2 |
| Fracture safety factor | 2.708 | TBD | ≥ 2 |
| Fatigue safety factor | 1.555 | TBD | ≥ 1.5 |

### 5.7 Discussion

<!-- Discuss agreement between analytical and 
FEM results, stress concentrations and limitations. -->

---

## 06. Economic and Environmental Assessment

### 6.1 Design Comparison

| Parameter | Baseline | Improved |
|---|---:|---:|
| Material | M42 | AISI 4340 |
| Analytical handle weight (lb) | 1.044 | 0.605 |
| Estimated handle material cost | $6.26 | $1.81 |
| Recyclability | Yes | Yes |
| Machinability | Average | Average |
| Freshwater corrosion resistance | Acceptable | Acceptable |

<!-- Update weight and cost using final CAD volume -->

### 6.2 Manufacturing Considerations

<!-- Discuss manufacturing processes, heat 
treatment, tolerances and surface finish. -->

### 6.3 Sustainability

<!-- Discuss material utilisation, recyclability, 
manufacturing energy and product lifespan. -->

---

## 07. Engineering Reflection

### 7.1 Commercial Design Considerations

<!-- Discuss additional environmental, economic, 
safety, ergonomic and aesthetic considerations. -->

### 7.2 Additional Engineering Knowledge

<!-- Discuss additional knowledge and skills 
required to manufacture and commercialise the design. -->

### 7.3 Acquiring Engineering Knowledge

<!-- Discuss standards, technical literature, 
industry experts, suppliers and experimental testing. -->

### 7.4 Lifelong Learning

<!-- Reflect on the importance of continuous 
professional development throughout an 
engineering career. -->

---

## 08. Conclusions

<!-- Summarise the design improvements, final 
performance, limitations and recommended future work. -->
