---
layout: project
title: MAE 2210 Refrigerant Project
description: Replacing R-134a with R-1234yf
technologies: [None]
image: /assets/images/MacadamiaCracker.jpg
---

The objective of this problem was to modify an existing refrigerant system which used refrigerant R-134a to use R-1234yf instead. The new system must have the same cooling capacity and the same evaporator and condenser saturation temperatures as the original.

The original cooling capacity of the system was 6.50 kW, and the saturation temperatures for the evaporator and condenser were 5 C and 50 C respectively.

I began by calculating the new saturation pressures at the same temperatures, which would define the operating pressures for the evaporator and condenser:

$5^\circ\text{C}: P_{sat}=3.73\ bar$

$50^\circ\text{C}: P_{sat}=13.02\ bar$

$r_p=\frac{P_2}{P_1}=\frac{13.02}{3.73}=3.491$

Above are the new operating pressures for the evaporator and condenser, as well as the pressure ratio r.

Below is a a complete R-1234yf state table for the various states in the refrigerating process:

| State | P (bar) | T (Celsius) | State or Quality (x) | h (kJ/kg) | v (m^3/kg) | s (kJ/kg K) |
|---|---|---|---|---|---|---|
| 1 | 3.73 | 5 | 1 | 366.52 | 0.0482 | 1.5987 |
| 2s | 13.02 | 50 | 0.9722 | 388.59 | - | 1.5987 |
| 2 | 13.02 | 50 | superheated | 395.95 | - | - |
| 3 | 13.02 | 50 | 0 | 269.85 | - | - |
| 4 | 3.73 | 5 | 0.3959 | 269.85 | - | - |

The above Macadamia nut cracker was made with an IP65 Mini Linear Actuator, producing a force of approximately 751 Newtons with a stroke length of 1 inch, taking into account all the previous parameters such as size and strength needed to break the nut.

Using the moments about the hinge and an arbitrary nut distance of 30 mm from the hinge, I calculated the distance of the actuator to be around 9 cm, or around 3.5 inches from the hinge.

This design is much more usable than the previous one, as it is smaller and does not require any applied force from a user. All the force needed is generated from the linear actuator, allowing for people of all strengths to utilize it.