---
layout: project
title: Torque Wrench Design & Optimisation
description: Design and structural optimisation of a non-ratcheting, 3/8-inch drive horizontally indicating torque wrench rated for 600 in-lbf.
technologies: Fusion 360, ANSYS, MATLAB, Granta EduPack
---

### 5.1 The Baseline Design


#### 5.1.1 Analytical Results


The baseline torque wrench design was evaluated analytically using beam bending theory to determine the maximum normal stress and deflection at the load application point.


##### 5.1.1.1 Hand Calculations


I developed a MATLAB script to calculate the structural performance, factors of safety, weight and material cost of the baseline design.


<details markdown="1">
<summary><strong>View MATLAB Source Code</strong></summary>


```matlab
        name = 'M42 Steel';
        M = 600;                    % Applied moment (in-lbf)
        L = 16;                     % Handle length (in)
        h = 0.45;                   % Handle height (in)
        b = 0.5;                    % Handle thickness (in)
        a = 0.04;                   % Crack length (in)
        Fracture_Factor = 1.12;
        E = 32E6;                   % Young's modulus (psi)
        nu = 0.29;                  % Poisson's ratio
        su = 370E3;                 % Ultimate tensile strength (psi)
        KIC = 15.9E3;               % Fracture toughness (psi*sqrt(in))
        sfatigue = 150E3;            % Fatigue strength (psi)
        rho = 0.29;                 % Density (lb/in^3)
        cost = 6;                   % Material cost ($/lb)
        recyclable = 'yes';
        fresh_water_resistance = 'acceptable';
        machinability = 'average';
        F = M/L;
        I = b*h^3/12;
        load_point_deflection = F*L^3/(3*E*I)
        max_normal_stress = M*(h/2)/I
        safety_factor_strength = su/max_normal_stress
        KI = Fracture_Factor*max_normal_stress*sqrt(pi*a);
        safety_factor_crack_growth = KIC/KI
        T_max = M;
        T_min = -M;
        sigma_max = max_normal_stress;
        sigma_min = -max_normal_stress;
        mean_stress = 0.5*(sigma_min + sigma_max);
        alternating_stress = 0.5*(sigma_max - sigma_min);
        safety_factor_fatigue = sfatigue/alternating_stress
        weight = rho*b*h*L
        material_cost = cost*weight
```


</details>  


##### Analytical Results


| Parameter     |   Calculated Value |
|:----------    |   -----------------:|
| Load point deflection     |   0.4214 in |
| Maximum normal stress     |   35.56 ksi |


Both values agree with the outputs provided in Part 2 of `LastHW_F26.pdf`.


---


##### 5.1.1.2 Finite Element Analysis


Finite element analysis (FEA) was performed using ANSYS on the baseline design to evaluate the maximum normal stress and the deflection of the torque wrench.


###### Maximum Normal Stress


<figure style="text-align: center; margin: 25px 0;">
  <img src="{{ '/assets/images/max_stress_torque_wrench.png' | relative_url }}"
       alt="Baseline FEM normal stress distribution"
       style="width: 100%; border-radius: 5px;">
  <figcaption style="font-size: 0.9em; color: #777; margin-top: 8px;">
    Figure 1: Maximum Noraml Stress of the baseline design (psi).
  </figcaption>
</figure>


The maximum normal stress obtained from the finite element model was **96.156 ksi**.


###### Total Deflection


<figure style="text-align: center; margin: 25px 0;">
  <img src="{{ '/assets/images/baseline_deformation_torque_wrench.png' | relative_url }}"
       alt="Baseline FEM total deflection"
       style="width: 100%; border-radius: 5px;">
  <figcaption style="font-size: 0.9em; color: #777; margin-top: 8px;">
    Figure 2: Total deflection of the baseline design (in).
  </figcaption>
</figure>


The total deflection obtained from the finite element model was **0.4667 in**.


---


#### 5.1.2 Comparison of Analytical and FEM Results


| Parameter | Analytical | FEM | Percentage Difference* |
|:----------|-----------:|----:|-----------------------:|
| Maximum normal stress | 35.56 ksi | 96.156 ksi | 170.4% |
| Deflection | 0.4214 in | 0.4667 in | 10.75% |


##### 5.1.2.1 FEM vs Hand Calculations Maximum Normal Stress
The maximum normal stress of the FEM model is more than 2.5 times higher than the maximum normal stress I calculated by hand. In the FEM model stress concentrations appear near the base of the driver. This difference is due to the fact that the hand calculations ignores the geometry change at this point. If however we probe the stresses, along the path of the handle, I can see a stress value that is much closer to our hand calculations (approximately 35 ksi)

##### 5.1.2.2 FEM vs Hand Calculations Displacement
The maximum displacement of the FEM model and the calculations I did by hand were more similar (0.4667 inches compared to 0.4214 inches) which is an increase of around 10.7%. 

---

### 5.1 My Design
#### 5.1.1 Results
##### 5.1.1.1 CAD Model
<figure style="text-align: center; margin: 25px 0;">
  <img src="{{ '/assets/images/cad-my-design.png' | relative_url }}"
       alt="CAD of New Design"
       style="width: 100%; border-radius: 5px;">
  <figcaption style="font-size: 0.9em; color: #777; margin-top: 8px;">
    Figure 3: CAD of New Design.
  </figcaption>
</figure>


##### 5.1.1.2 Material Used and Properties
In my new design I used Low alloy Steel, AISI 4340, Quenched and Tempered. Material properties were taken from Granta Edupack, with the "worse" bound taken from the given range (see below).

| Material Property | Value |
|:----------|-----------:|
| Young's Modulus | 30.5 Mpsi |
| Poison's Ratio | 0.32 |
| Yield Strength | 217 ksi |
| Fracture Toughness | 71.9 ksi sqrt(in) |
| Fatigue Strength (10^5 cycles) | 71.9 ksi sqrt(in) |


##### 5.1.1.3 FEM Setup
<figure style="text-align: center; margin: 25px 0;">
  <img src="{{ '/assets/images/ansys-set-up.png' | relative_url }}"
       alt="New Design ANSYS Setup"
       style="width: 100%; border-radius: 5px;">
  <figcaption style="font-size: 0.9em; color: #777; margin-top: 8px;">
    Figure 4: New Design ANSYS Setup.
  </figcaption>
</figure>
To set up my FEM analsysis, I created a displacement for the outer faces of the top section of the driver and set those equal to 0 in. And then I created a force acting on the face at the end of the wrench handle (18 inches from the centre of the driver). To calculate the force required to act at that point, I divided the required torque 600 in-lbf by the effective lever arm (18 inches).

##### 5.1.1.4 Contour Plot of Maximum Normal Stress From FEM
<figure style="text-align: center; margin: 25px 0;">
  <img src="{{ '/assets/images/my-design-fem-max-normal-stress.png' | relative_url }}"
       alt="Contour Plot of Maximum Normal Stress from FEM"
       style="width: 100%; border-radius: 5px;">
  <figcaption style="font-size: 0.9em; color: #777; margin-top: 8px;">
    Figure 5: Contour Plot of Maximum Normal Stress from FEM.
  </figcaption>
</figure>

<figure style="text-align: center; margin: 25px 0;">
  <img src="{{ '/assets/images/my-design-fem-max-normal-stress-2.png' | relative_url }}"
       alt="Close Up Contour Plot of Maximum Normal Stress from FEM"
       style="width: 100%; border-radius: 5px;">
  <figcaption style="font-size: 0.9em; color: #777; margin-top: 8px;">
    Figure 6: Close Up Contour Plot of Maximum Normal Stress from FEM.
  </figcaption>
</figure>


##### 5.1.1.5 Summary of FEM Calculations

###### Maximum Normal Stress


<figure style="text-align: center; margin: 25px 0;">
  <img src="{{ '/assets/images/max-normal-stress.png' | relative_url }}"
       alt="New Design Maximum Normal Stress"
       style="width: 100%; border-radius: 5px;">
  <figcaption style="font-size: 0.9em; color: #777; margin-top: 8px;">
    Figure 7: New Design Maximum Normal Stress (psi).
  </figcaption>
</figure>


The maximum normal stress obtained from the finite element model was **80.258 ksi**.


###### Total Deflection


<figure style="text-align: center; margin: 25px 0;">
  <img src="{{ '/assets/images/total-deflection.png' | relative_url }}"
       alt="New Design Total Deflection"
       style="width: 100%; border-radius: 5px;">
  <figcaption style="font-size: 0.9em; color: #777; margin-top: 8px;">
    Figure 7: New Design Total Deflection (in).
  </figcaption>
</figure>


The total deflection obtained from the finite element model was **1.0858 in**.

##### 5.1.1.6 Weight, Cost, Recyclability, Machinability and Corrosion resistance

Taking the volume of my torque wrench from CAD: 2.258 in^3...

| Design Property | Value |
|:----------|-----------:|
| Weight | 0.6413 lbs |
| Cost | $0.57 |
| Recyclability | Yes |
| Machinability | Easy |
| Durability to Freshwater | Acceptable |

As suggested by Professor Zehnder, instead of being too cncerned about stress corrosion cracking, I looked at durability against freshwater which was acceptable for this material. This is due to the fact that stress corrosion cracking may be more of an issue under sustained loading which you would not have in a tool.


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
