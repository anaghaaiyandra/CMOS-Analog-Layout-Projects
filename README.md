
# CMOS Current Mirror Circuit Design and Simulation

**Domain:** Analog IC Design | CMOS VLSI  
**EDA Tool:** LTspice  
**Status:** Completed (Schematic & DC Sweep Verification)

## Overview

This repository contains the transistor-level design, hand analysis, and SPICE simulation of a **1:1 NMOS current mirror** in **LTspice**. The goal is to verify MOSFET operating regions, current-mirror matching accuracy, minimum output compliance voltage ($V_{DSAT}$), and finite output resistance ($r_{out}$) due to channel-length modulation.

## Circuit Architecture & Device Sizing

* **Topology:** Basic 2-transistor NMOS current mirror (`M1` diode-connected reference, `M2` mirror output, both bulk terminals tied to `GND`)
* **Supply & Reference:** `VDD = 1.8 V`, `Iref = 100 µA`
* **Device Dimensions:** `W = 10 µm`, `L = 1 µm` (`W/L = 10`) for both `M1` and `M2`
* **SPICE Model:** Level-1 NMOS (`VTO = 0.4 V`, `KP = 120 µA/V²`, `LAMBDA = 0.05 V⁻¹`)

## Hand Calculations

Using the square-law saturation equation $I_D = \frac{1}{2} \mu_n C_{ox} \frac{W}{L} (V_{GS} - V_{TH})^2$:

* **Overdrive / Compliance Voltage ($V_{DSAT}$):**
  $$V_{OV} = V_{DSAT} = \sqrt{\frac{2 I_{REF}}{KP \cdot (W/L)}} = \sqrt{\frac{2 \times 100\,\mu\text{A}}{120\,\mu\text{A/V}^2 \times 10}} \approx 0.408\text{ V}$$
* **Reference Gate-Source Voltage ($V_{GS1}$):**
  $$V_{GS1} = V_{DS1} = V_{TH} + V_{OV} \approx 0.40 + 0.408 = 0.808\text{ V}$$
* **Small-Signal Output Resistance ($r_{out}$):**
  $$r_{out} = \frac{1}{\lambda I_D} = \frac{1}{0.05\text{ V}^{-1} \times 100\,\mu\text{A}} = 200\text{ k}\Omega$$

## Simulation Setup

A DC sweep is applied to the output voltage source `V2` (connected to `M2` drain) from `0 V` to `1.8 V` in `10 mV` steps:

    .model NMOS_MOD NMOS (LEVEL=1 VTO=0.4 KP=120u LAMBDA=0.05)
    .dc V2 0 1.8 0.01

### Schematic

<img width="921" height="378" alt="schematic" src="https://github.com/user-attachments/assets/a043e09b-2ce5-4064-ac30-2fff9b9f13e5" />


## Simulation Results & Observations

<img width="1912" height="416" alt="dc_sweep_id_m2" src="https://github.com/user-attachments/assets/6bf03203-ec9b-4230-ba29-b7e8830e38f0" />


* **Triode Region (`0 V` to `~0.41 V`):** `Id(M2)` rises steeply with `V2` until `Vds2` exceeds $V_{DSAT} \approx 0.41\text{ V}$, matching the theoretical compliance limit.
* **Exact 1:1 Current Match (`V2 ≈ 0.81 V`):** At `V2 ≈ 0.81 V`, `Vds2 = Vds1`, and `Id(M2)` equals `100 µA` (`1:1` mirror ratio).
* **Channel-Length Modulation (`0.41 V` to `1.8 V`):** Across the saturation region, `Id(M2)` increases slightly from `~97 µA` to `~105 µA` due to `LAMBDA = 0.05`, confirming a finite output resistance of $r_{out} \approx 200\text{ k}\Omega$.

## Repository Structure

    ├── README.md
    ├── cmos_current_mirror.asc
    └── images/
        ├── schematic.png
        └── dc_sweep_id_m2.png

## Planned Extensions

* Evaluate `1:2` and `1:4` current scaling by adjusting `M2` width (`W = 20 µm`, `40 µm`)
* Implement a cascode current mirror to increase $r_{out}$ and reduce channel-length modulation error
* Translate the verified schematic to physical layout with matching/symmetry (interdigitation, guard rings) and DRC/LVS verification using open-source EDA tools (Electric VLSI / Magic + SKY130)
