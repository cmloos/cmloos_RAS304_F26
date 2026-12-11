---
layout: default
title: Power Budget
---

# Power Budget

**Team Number:** [103]  
**Project Name:** [Robotic Arm Controller]  
**Team Member Name:** [Connor Loos]  
**Version:** 1 (BOM dated 11/4/2026)

## Overview

This power budget adds up the current that every powered part in the Bill of Materials could draw, then checks that the regulator and the wall supply can deliver it. The design has a single regulated rail: a wall supply feeds barrel jack J4, and an LM7805 linear regulator turns it into +5 V for the PIC18F56Q71 Curiosity Nano and the indicator parts. A 25% safety margin is applied to the rail, as in the example budget.

## All Major Components

| Component Name | Part Number | Supply Voltage Range | Qty. | Max Current per Unit (mA) | Total Current (mA) |
|---|---|---|---|---|---|
| PIC18F56Q71 Curiosity Nano | EV01G21A | +1.8 V to +5.5 V (VTG) | 1 | 500 | 500 |
| Green LED, SMD 0402 (D1–D3) | 599-1A80-147F | +5 V rail | 3 | 20 (assumed) | 60 |
| NTC thermistor, 100 Ω (R1–R3) | ERT-J1VA101J | +5 V rail | 3 | 5 (assumed) | 15 |
| LM7805 quiescent current | LM7805CT/NOPB | +7.5 V to +35 V | 1 | 8 | 8 |
| Passive parts: J4, F1, J1–J3, C1, C2 | See BOM | n/a | 1 | 0 | 0 |

The Nano figure is the 500 mA limit on the board's VBUS supply. It is a worst case, since the microcontroller itself draws far less. The LM7805 quiescent current flows from the input supply, not from the 5 V rail.

## +5 V Power Rail

| Component Name | Part Number | Supply Voltage Range | Qty. | Max Current per Unit (mA) | Total Current (mA) |
|---|---|---|---|---|---|
| PIC18F56Q71 Curiosity Nano | EV01G21A | +1.8 V to +5.5 V (VTG) | 1 | 500 | 500 |
| Green LED, SMD 0402 (D1–D3) | 599-1A80-147F | +5 V rail | 3 | 20 | 60 |
| NTC thermistor, 100 Ω (R1–R3) | ERT-J1VA101J | +5 V rail | 3 | 5 | 15 |
| | | | | **Subtotal** | **575 mA** |
| | | | | **Safety Margin** | **25%** |
| | | | | **Total Current Required on +5 V Rail** | **718.75 mA** |

| Regulator | Part Number | Input Voltage Range | Qty. | Max Current (mA) | Total Current (mA) |
|---|---|---|---|---|---|
| +5 V regulator | LM7805CT/NOPB | +7.5 V to +35 V | 1 | 1000 | 1000 |
| | | | | **Total Remaining Current Available on +5 V Rail** | **281.25 mA** |

The LM7805 is rated up to 1.5 A, but its dropout specification is given at 1 A and it is thermally limited, so 1000 mA is used.

## External Power Source 1

| | Component Name | Part Number | Output Voltage | Max Current (mA) |
|---|---|---|---|---|
| **Power Source 1 Selection** | Plug-in wall supply via barrel jack J4 | Your supply; jack 474-PRT-00119 | +9 V (assumed) | 2000 (assumed) |
| **Power Rails Connected to External Power Source 1** | +5 V regulator | LM7805CT/NOPB | +5 V | 1000 |
| | | **Total Remaining Current Available on External Power Source 1** | | **1000 mA** |

| Estimate | Value |
|---|---|
| Draw from the source (rail requirement + LM7805 quiescent) | 726.75 mA |
| Source current remaining | 1273.25 mA |

## LM7805 Thermal Check

A linear regulator turns the difference between its input and output voltage into heat, so the wall supply voltage matters here.

| Quantity | Value |
|---|---|
| Power dissipated at the required current ((9 V − 5 V) × 718.75 mA) | 2.88 W |
| Thermal resistance, junction to air, TO-220 with no heatsink | 65 °C/W |
| Estimated junction temperature rise | about 187 °C |

## Conclusions

- **Current:** The +5 V rail needs 718.75 mA including margin, which leaves 281.25 mA of headroom on the 1000 mA regulator. A wall supply rated for at least 1 A covers the 726.75 mA estimated draw.
- **Heat:** At worst-case current the LM7805 would dissipate about 2.9 W from a 9 V supply. Without a heatsink that exceeds the regulator's 125 °C operating limit, so it would go into thermal shutdown. The worst case is pessimistic because the Nano is budgeted at its 500 mA limit, but a heatsink, a lower input voltage (the LM7805 needs at least 7.5 V), or a measured current draw would settle it.
- **Not included:** The BOM has no motors, motor drivers, or battery, and any load plugged into headers J1–J3 is not counted. A battery-life section is not needed because the design has no battery.
