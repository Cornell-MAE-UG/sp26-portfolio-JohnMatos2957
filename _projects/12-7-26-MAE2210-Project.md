---
layout: project
title: MAE 2210 Refrigerant Project
description: Replacing R-134a with R-1234yf
technologies: [None]
image: /assets/images/Refrigeration-Cycle.png
---

The objective of this problem was to modify an existing refrigerant system which used refrigerant R-134a to use R-1234yf instead. The new system is required to have the same cooling capacity and the same evaporator and condenser saturation temperatures as the original.

The original cooling capacity of the system was 6.50 kW, and the saturation temperatures for the evaporator and condenser were 5 C and 50 C respectively.

I began by calculating the new saturation pressures at the same temperatures, which would define the operating pressures for the evaporator and condenser:

$5^\circ\text{C}: P_1 = P_{sat}(5)=3.73\ bar$

$50^\circ\text{C}: P_2 = P_{sat}(50)=13.02\ bar$

$r_p=\frac{P_2}{P_1}=\frac{13.02}{3.73}=3.491$

Above are the new operating pressures for the evaporator and condenser, as well as the pressure ratio r.

Below is an R-1234yf state table for the various states in the refrigerating process and the necessary properties for calculations:

| State | P (bar) | T (Celsius) | State/Quality (x) | h (kJ/kg) | v (m^3/kg) | s (kJ/kg K) |
|---|---|---|---|---|---|---|
| 1 | 3.73 | 5 | 1 | 366.52 | 0.0482 | 1.5987 |
| 2s | 13.02 | 50 | 0.9722 | 388.59 | - | 1.5987 |
| 2 | 13.02 | 50 | superheated | 395.95 | - | - |
| 3 | 13.02 | 50 | 0 | 269.85 | - | - |
| 4 | 3.73 | 5 | 0.3959 | 269.85 | - | - |
_____________________________________________________


The following was done to find the R-1234yf mass-flow, compressor-power, COP, condenser-heat-rejection, and compressor-inlet-volume-flow:

$q_e = h_1 - h_4 = 366.52-269.85 = 96.67\ \frac{kJ}{kg}$

$\dot{m} = \frac{\dot{Q_e}}{q_e} = \frac{6.5\ kW}{96.67\ \frac{kJ}{kg}} = 0.0674\ \frac{kg}{s}$

$\dot{W_C} = \dot{m} (h_2 - h_1) = 0.0674(395.95-366.52) = 1.979\  kW$

$COP_R = \frac{\dot{Q_e}}{\dot{W_C}} = \frac{6.5\ kW}{1.979\ kW} = 3.285$

$\dot{Q_C} = \dot{Q_e} + \dot{W_C} = 6.5\ kW + 1.979\ kW = 8.479\ kW$

$\dot{V_1} = \dot{m}v_1 = (0.0674\ \frac{kg}{s})(0.0482\ \frac{m^3}{kg})(3600\ \frac{s}{h}) = 11.695\ \frac{m^3}{h}$


| Quantities | R-134a | R-1234yf |
|:---|---:|---:|
| Evaporator pressure (bar) | 3.626 | 3.73 |
| Condenser pressure (bar) | 13.189 | 13.02 |
| Refrigeration effect (kJ/kg) | 129.2 | 96.67 |
| Refrigerant mass flow rate (kg/s) | 0.05031 | 0.0674 |
| Compressor discharge enthalpy (kJ/kg) |  286.22 | 395.95 |
| Compressor power (kW) | 1.79 | 1.979 |
| Cooling COP | 3.63 | 3.285 |
| Condenser heat rejection (kW) | 8.29 | 8.479 |
| Compressor inlet volume flow (m^3/h) | 10.19 | 11.695 |
| Compressor pressure ratio | 3.64 | 3.491 |
_____________________________________________________

In order to convert the system from using R-134a to R-1234yf, it is necessary to change the components of the system, mainly the expansion valve and the compressor. Even though temperatures remained constant, a different refrigerant has a different saturation pressure at the same temperature. Therefore, the expansion valve must be designed in order to handle these different pressures to obtain the desired output. Furthermore, the new system has a 33.97% increase in mass flux compared to the original, so the compressor and evaporator must also be adjusted in order to account for this larger amount of refrigerant cycling through them. The inlet volume ratio of the compressor must be 14.77% larger in order to maintain the same cooling capacity as required by the problem.