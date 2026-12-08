---
layout: project
title: Pedestrian Bridge Design
description: Designing and iterating a pedestrian bridge based on requirements given to find the most efficent use of material
technologies:
  - Material Properties
  - Truss Configurations
  - Beam Dimensions 
featured: true   # change to true to always show this project on your home page
image: /assets/images/Bridge-cover-image.png
imagealt: Real-world bridge truss design.

---
## Introduction

For a closing project of ENGRD 2020(Statics and Mechanics of Solids), we were asked to design a pedestrian bridge while following parameters shown below. 

![Design Requirements]({{ '/assets/images/Design-requirements.png' | relative_url }})
Loading Conditions:
1. The bridge must support a uniformly distributed pedestrian load equivalent to a 30
kN total vertical load.
2. The loading must be transferred symmetrically to the two longitudinal trusses.
3. Include the self-weight of the truss members in your final design verification.


In addition, the design must be:
1. Rigid
2. Constructed from straight members connected by idealized pin joints.
3. Symmetrical about the centerline of the bridge.


## Executive Summary

After several iterations and calculations, I have decided to propose:
- 4 panel Pratt Truss
- 2.5 m height
- 12.0 m span
- All members composed of 6061 - T6 Aluminum
- Cross Section: 25.0 x 25.0 mm hollow squares, with wall thickness = 2.0 mm

**Bridge Weight** = 41.01 kg

**Factor of Safety** = 4.83

**Maximum deflection** = 14.87 mm

## Initial truss Design

![Initial truss design]({{ '/assets/images/Initialtrussdesign.png' | relative_url }})

## Free Body Diagrams
![FBDimage]({{ '/assets/images/FBDimage.png' | relative_url }})

*As shown above, I will be assuming the bridge weight to be zero at this time to assist in material and cross section selection calculations. 

**FBD Results**

![FBDresults]({{ '/assets/images/FBDresults.png' | relative_url }})

## Calculations
![mtdsec1]({{ '/assets/images/mtdsec1.png' | relative_url }})
![mtdsec2]({{ '/assets/images/mtdsec2.png' | relative_url }})

**Summary Table**

![mtdsecfin]({{ '/assets/images/mtdsecfin.png' | relative_url }})

## Material and Cross Section Selections

**Material Properties from textbook**

![materialprops]({{ '/assets/images/materialprops.png' | relative_url }})

**Trials**

![trials]({{ '/assets/images/trials.png' | relative_url }})



I chose these two materials, and I iterated the cross sectional calculations online using repetitive formulas through Google Sheets. Eventually, it was shown that aluminum was the better option due to it being so much less dense with similar yield strength. Trial 6 was the lightest design to pass the FS test.

**I will be moving foward with trial 6 material and cross section.**

Below are a copy of my hand calculations for both trial 1 and 2.

![mtlhand1]({{ '/assets/images/mtlhand1.png' | relative_url }})
![mtlhand2]({{ '/assets/images/mtlhand2.png' | relative_url }})


## Self Weight Calculation

**Before self-weight, the**
$$
FS_{min} = 4.91
$$

**Including self-weight, the**
$$
FS_{min} = 4.83
$$

**Calculations**

Each member's weight is calculated using:
$$
W_i = \rho A L_i g
$$

For the aluminum selected in Trial 6,

$$
\rho = 2710\ \mathrm{kg/m^3},
\qquad
A = 0.000184\ \mathrm{m^2},
\qquad
g = 9.81\ \mathrm{m/s^2}.
$$

![selfw1]({{ '/assets/images/selfw1.png' | relative_url }})

**Total downward load at each joint**

![jointload]({{ '/assets/images/jointload.png' | relative_url }})

![jointload2]({{ '/assets/images/jointload2.png' | relative_url }})

**Updated Support Reactions and Member Forces** 

![membcalcfin]({{ '/assets/images/membcalcfin.png' | relative_url }})

![sscalcs1]({{ '/assets/images/sscalcs1.png' | relative_url }})
![sscalcs2]({{ '/assets/images/sscalcs2.png' | relative_url }})

## Vertical Deflection Calculation

**The total vertical deflection is**
$$
\delta_b = 14.574 mm 
$$

**This passes the requirement of < 25.00 mm**

This was calculated with the "Unit Load" method
![deflect1]({{ '/assets/images/deflect1.png' | relative_url }})
![unitload1]({{ '/assets/images/unitload1.png' | relative_url }})
![deflect2]({{ '/assets/images/deflect2.png' | relative_url }})





## Final Design and Recommendations

For my final design, I have landed on a two symmetrical 4-panel Pratt Trusses spanning 12.0 m and with a height of 2.5 m. The Pratt Truss configuration provides a symmetric, triangular design that makes method of joints calculations simple and allows the diagonal beams to be in tension. The required bridge width is 2.0 m. All members use 6061 - T6 Aluminum square hollow sections that are 25.0 x 25.0 mm with 2.0 mm thick walls. Using these dimensions and materials, the factor of safety was 4.83 when self weight was included. The maximum vertical deflection at the center was 14.57 mm. These calculations included self weight and passed all neccesary checks while ignoring deck mass, pin mass, and any other parts that may be included, buckling was ignored at the professors direction.

**Final Diagram**

![finaldesign]({{ '/assets/images/finaldesign.png' | relative_url }})
^Two of these trusses spaced by 2.0 m






[Read the Assignment (PDF)]({{ '/assets/ENGRD2020_FA26_PortfolioPB (2).pdf' | relative_url }}) |
[Calculations Spreadsheet (xlsx)]({{ '/assets/PortfolioCalculations.xlsx' | relative_url }})

<script defer src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-chtml.js"></script>