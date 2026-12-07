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
add this in at the end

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



## Final Design and Recommendations










[Read the full report (PDF)]({{ '/assets/thermodynamics-report.pdf' | relative_url }})
[Read the Assignment (PDF)]({{ '/assets/ENGRD2020_FA26_PortfolioPB (2).pdf' | relative_url }})

<script defer src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-chtml.js"></script>