---
layout: project
title: Ithica Bridge Portfolio Problem
description: Bridge Design
technologies:
  - N/A
featured: true   # change to true to always show this project on your home page
image: /assets/images/Bridge-Info.jpg
imagealt: Collected info and sketches on proposed bridge design.
---

For this project, the primary objective is to design a bridge within a set of specifications including width, height and maximum deflection under a defined load. We are also tasked to dedicate an effort to minimizing weight. Within those specifications, we have the ability to set the configuration of the bridges members, and their material and shape.

In order to meet these requirements, I chose to design a relatively simple configuration of the members, the symmetrical Warren truss displayed in the info below, because it is well regarded as a relatively optimal design, while not being overly complicated. Furthermore, it has a relatively low number of members, which I hoped would reduce weight, due to no zero force members. 

![Google Drawing containing bridge info]({{ "/assets/images/Bridge-Info.jpg" | relative_url }}){: .inline-image-l}

From here, I chose to select structural steel (AMST-A36) in a W36x135 flange to be my members. The cross section is traced above with details on material and design from course materials. With a design that met the immediate requirements, I moved to setting up the calculations for deflection and factor of safety below.

It is important to remember that the bridge is composed of a pair of trusses, and that the distributed 30kN load is split between them. 

Density of the structural steel is given as 7860 kg/m^3, weight can be found by multiplying it by the cross sectional area given as 39.7in^2 to get 201kg/m or 1.972kN/m. Multiplying again by the total length of all members 73.94m (2 trusses times the sum of 5 4m members and 6 (2^2+2^2)^0.5=2.828m members) gives a total weight of 14862kg for the combination of both trusses.

With the weight calculated it is best to move to calculating the deflection using the unit load method. The method assumes that the maximum deflection is located in the center of the truss, and sums the applied force from each member and divides it by E*A.

It is important to calculated the applied load from pedestrian traffic. 30kN is split across both trusses into 15kN along the bottom members. For this, members can be treated as bearing the forces nearest them, so B and C both bear 15kN*4m/12m or 5kN, while A and D bear 2.5kN.

Self weight for each member is split between both ends as a downward force, but depends on member length. Horizontal 4m members have 1.972kN/m*4m for 3.944kN per node and diagonal 2.828m members have 2.788kN per node. Forces are downwards.

E*A can be calculated as 0.0257m^2*200*10^9Pa or 5.14*10^6kN.

Deflection will be calculated at F, being in the center of the truss.

Due to symmetry, AB, EF, AE, EB, and BF will be calculated and doubled instead of CD, FG, GD, CG, and FC.

AB, BC, CD, EF, and FG have L=4m, others have L=2.828m.

Finding the product of length, real, and virtual force in T/C for each member gives for the sum of AB, BC, EF, AE, EB, BF (all but BC are doubled) as 1395.08kNm. Maximum force is in BC as 66.65kN.

Maximum deflection at F is 1395.08kNm/5.14*10^6kN, giving 0.271mm. This is far below the limit of 25mm, and thus meets the requirements.

Factor of safety is the members yield strength in tension given as 250MPa divided by the stress. Stress is the 66.65kN load divided by the 0.0257m^2 cross sectional area. Factor of safety is thus 96.4, which far exceeds the requirement of 2.

A way to confirm this deflection is by checking it against the estimate for midspan reflection, PL^3/48EA. Total load is 72.9kN+15kN for one truss, L=12m, E*A=5.14*10^6kN. Deflection is thus approximately 0.616mm, which is well within the same order of magnitude.