---
layout: project
title: Automotive Air-Conditioning Refrigerant Conversion
description: Comparison of two automotive refrigerants effect on compressor sizing and cooling performance
technologies:
  - Vapor compressor cycle analysis
  - Refrigerant Property Tables
featured: true   # change to true to always show this project on your home page
image: /assets/images/front image.png
imagealt: Diagram of the automotive refrigeration cycle showing the compressor, condenser, expansion valve, and evaporator.
---

> 📄 **Example page.** Replace all of it with your own project. The Latin text below is
> filler, here to show what a finished page looks like.

For my Cornell thermodynamics project, I analyzed how replacing R-134a with R-1234yf would affect an automotive air-conditioning system. Upon class directions, I held cooling capacity at 6.50 kW and kept the evaporator and condenser temperatures fixed so I could isolate the effect of changing refrigerants.

Using refrigerant property tables, I calculated the conditions at each point in the cycle. Each kilogram of R-1234yf absorbed less heat in the evaporator, so the system needed 33.7% more refrigerant mass flow to provide the same cooling. At the same compressor speed and volumetric efficiency, that translated to 14.6% more compressor displacement.

Compressor power rose from 1.79 to 1.98 kW. The expansion valve also had to pass the higher mass flow across a smaller pressure drop, making valve capacity another consideration for the conversion.

[Read the full thermodynamics report (PDF)]({{ '/assets/thermodynamics-report.pdf' | relative_url }})