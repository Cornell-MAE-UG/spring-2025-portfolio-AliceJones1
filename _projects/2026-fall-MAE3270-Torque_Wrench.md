---
layout: project
title: Torque Wrench Design & Optimisation
description: Design and structural optimisation of a non-ratcheting, 3/8-inch drive horizontally indicating torque wrench rated for 600 in-lbf.
technologies: Fusion 360, ANSYS, MATLAB, Granta EduPack
image:
---

### 5.1 The Baseline Design
5.1.1 Results
1.Results from hand calculation of base design showing maximum normal stress (any-where) and deflection of the load point.
MATLAB Implementation

```matlab
    name = 'M42 Steel';
    M = 600;
    L = 16;
    h = 0.45;
    b = 0.5;
    a = 0.04;
    Fracture_Factor = 1.12;
    E = 32E6;    
    nu = 0.29;      
    su = 370E3;          
    KIC = 15.9E3;             
    sfatigue = 150E3;        
    rho = 0.29;            
    cost = 6;               
    recyclable = 'yes';
    fresh_water_resistance = 'acceptable';
    machinability = 'average';
    F = M/L;
    I = b*h^3/12;
    load_point_deflection = F*L^3/(3*E*I)
    max_normal_stress = M*(h/2)/I
    safety_factor_strength=su/max_normal_stress
    KI = Fracture_Factor * max_normal_stress *sqrt(pi*a)
    safety_factor_crack_growth= KIC/KI
    T_max = M
    T_min = M*-1
    sigma_max = max_normal_stress
    sigma_min = -1*max_normal_stress
    mean_stress = 0.5*(sigma_min+sigma_max)
    aternating_stress = 0.5*(sigma_max-sigma_min)
    safety_factor_fatigue = sfatigue/aternating_stress
    weight = rho * b*h*L
    material_cost = cost*weight
```

```text
    Load_point_deflection = 0.4214
    Max_normal_stress = 3.55556e4
```

Deflection of the load point = 0.4214 inches  
Maximum normal stress = 3556 psi = 35.56 ksi  
Both values agree with the outputs given in Part 2 of LastHW_F26.pdf



2.Results from FEM calculation of base design. From the FEM find the maximum normal stress (anywhere) and deflection of the load point.

<figure style="text-align: center;">
  <img src="{{ '/assets/images/max_stress_torque_wrench.png' | relative_url }}"
       alt="FEM Baseline Max Normal Stress (ksi)"
       style="width: 150%; border-radius: 5px;">
  <figcaption>
    Figure 1: FEM Baseline Max Normal Stress (psi).
  </figcaption>
</figure>

Maximum Normal Stress (anywhere) was 96156 psi


<figure style="text-align: center;">
  <img src="{{ '/assets/images/baseline_deformation_torque_wrench.png' | relative_url }}"
       alt="FEM Baseline Deformation (inches)"
       style="width: 150%; border-radius: 5px;">
  <figcaption>
    Figure 2: FEM Baseline Deformation (inches).
  </figcaption>
</figure>

Maximum Deformation (anywhere) was 0.4667 inches.

## 5.1.2 Questions
1. How do the FEM and hand calculated maximum normal stresses compare? If they
differ significantly, why?
2. How do the FEM and hand calculated displacements compare? If they differ, why?
5.2 Your Design
5.2.1 Results
1. Image(s) of CAD model. Must show all key dimensions.
2. Describe material used and its relevant mechanical properties.
3. Diagram communicating how loads and boundary conditions were applied to your FEM
model.
4. Contour plot of maximum normal stress from FEM
5. Summarize results from FEM calculation showing maximum normal stress (anywhere)
and load point deflection
6. Give weight in lb, cost in USD and summarize recyclability, machinability and corrosion
resistance of your design.
5
5.2.2 Reflection
This design would clearly be just a first step. A lot of other factors would come into the
process and a lot to know. Address the questions below with a few lines for each question.
1. What other environmental, economic, safety or aesthetic factors would you consider in
a design that you were going to manufacture and sell?
2. What additional information, knowledge and skills would you need to acquire to fully
design, cost and manufacture such a torque wrench?
3. Beyond Google searching and AI queries, and if your job depended on it, how would
you go about acquiring the requisite knowledge and skills and where might you find
needed information?
4. As you consider the above questions, why do you think that lifelong learning is es-
sential for engineers? How do you envision yourself approaching continuous learning
throughout your career?