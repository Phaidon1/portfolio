---
layout: project
title: Automobile A/C Conversion from R-134a to R-1234yf
description: MAE 2210 Thermodynamics project, Fall 2026
technologies: [Thermodynamics, Vapor-compression refrigeration, CoolProp]
featured: true
image: /assets/images/ac-r1234yf-ph-diagram.png
imagealt: Pressure-enthalpy diagram of the R-1234yf refrigeration cycle, showing states 1, 2s, 2, 3 and 4 around the vapor dome.
---

## Goal

An automobile air-conditioning system designed for R-134a was redesigned to use R-1234yf, a refrigerant with much lower global warming potential. The new system had to deliver the same 6.50 kW of cooling at the same evaporator (5 °C) and condenser (50 °C) saturation temperatures. The aim was to find what changes when only the refrigerant changes.

## Method

I modelled the system as an ideal vapor-compression cycle (compressor, condenser, expansion valve, evaporator) with a compressor isentropic efficiency of 0.75. I applied steady-flow mass and energy balances to each component and evaluated R-1234yf properties with CoolProp. One result was that the ideal compression ends inside the vapor dome (quality 0.971), so the isentropic discharge state had to be found from quality rather than from the superheated tables.

## Results

| Quantity | R-134a | R-1234yf | Change |
|---|---:|---:|---:|
| Refrigeration effect (kJ/kg) | 129.20 | 96.71 | −25.1 % |
| Mass flow rate (kg/s) | 0.05031 | 0.06721 | +33.6 % |
| Compressor power (kW) | 1.79 | 1.98 | +10.6 % |
| Cooling COP | 3.63 | 3.28 | −9.5 % |
| Condenser heat rejection (kW) | 8.29 | 8.48 | +2.3 % |
| Compressor inlet volume flow (m³/h) | 10.19 | 11.67 | +14.5 % |

## What I learned

R-1234yf absorbs less heat per kilogram in the evaporator, so 34 % more mass has to circulate for the same cooling. That means the compressor needs about 14.5 % more displacement and 10.6 % more power, and the expansion valve has to be resized for the larger flow. Even when the cooling duty and temperatures stay the same, changing the refrigerant changes the hardware.
