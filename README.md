
# CMOS Current Mirror Circuit Design and Simulation

**Domain:** Analog IC Design | CMOS VLSI  
**EDA Tool:** LTspice  
**Status:** Completed (1:1 & 1:2 Schematic and DC Sweep Verification)

## Overview

This repository contains the transistor-level design, hand analysis, and SPICE simulation of a **CMOS NMOS current mirror** in **LTspice**. The project verifies MOSFET operating regions, ratioed current scaling (`1:1` and `1:2`), minimum output compliance voltage ($V_{DSAT}$), and finite output resistance ($r_{out}$) due to channel-length modulation.

## Circuit Architecture & Device Sizing

* **Topology:** 2-transistor NMOS current mirror (`M1` diode-connected reference, `M2` mirror output, bulk terminals tied to `GND`)
* **Supply & Reference:** `VDD = 1.8 V`, `Iref = 100 µA`
* **Device Dimensions:**
  * Reference `M1`: `W1 = 10 µm`, `L1 = 1 µm` (`W/L = 10`)
  * Output `M2`: `W2 = 10 µm` (`1:1` mirror) and `W2 = 20 µm` (`1:2` mirror), `L2 = 1 µm`
* **SPICE Model:** Level-1 NMOS (`VTO = 0.4 V`, `KP = 120 µA/V²`, `LAMBDA = 0.05 V⁻¹`)

## Hand Calculations

Using the square-law saturation equation $I_D = \frac{1}{2} \mu_n C_{ox} \frac{W}{L} (V_{GS} - V_{TH})^2$:

* **Overdrive / Compliance Voltage ($V_{DSAT}$):**
  $$V_{OV} = V_{DSAT} = \sqrt{\frac{2 I_{REF}}{KP \cdot (W/L)_1}} = \sqrt{\frac{2 \times 100\,\mu\text{A}}{120\,\mu\text{A/V}^2 \times 10}} \approx 0.408\text{ V}$$
* **Reference Gate-Source Voltage ($V_{GS1}$):**
  $$V_{GS1} = V_{DS1} = V_{TH} + V_{OV} \approx 0.40 + 0.408 = 0.808\text{ V}$$
* **Small-Signal Output Resistance ($r_{out} = \frac{1}{\lambda I_D}$):**
  * For `1:1` (`100 µA`): $r_{out} \approx \frac{1}{0.05 \times 100\,\mu\text{A}} = 200\text{ k}\Omega$
  * For `1:2` (`200 µA`): $r_{out} \approx \frac{1}{0.05 \times 200\,\mu\text{A}} = 100\text{ k}\Omega$

## Simulation Setup

A DC sweep is applied to `V2` (connected to `M2` drain) from `0 V` to `1.8 V` in `10 mV` steps:

    .model NMOS_MOD NMOS (LEVEL=1 VTO=0.4 KP=120u LAMBDA=0.05)
    .dc V2 0 1.8 0.01

### Schematic

<img width="921" height="378" alt="schematic" src="https://github.com/user-attachments/assets/65e864bb-e7c6-4f6a-84ca-dc270c940589" />


## Simulation Results & Comparison

| Configuration | `M2` Width (`W2`) | Target `Iout` | `VDSAT` | Simulated `Iout` (`0.41–1.8 V`) | Output Resistance ($r_{out}$) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **1:1 Mirror** | `10 µm` | `100 µA` | `~0.41 V` | `~97 µA – 105 µA` (`100 µA` at `~0.81 V`) | `~200 kΩ` |
| **1:2 Mirror** | `20 µm` | `200 µA` | `~0.41 V` | `~195 µA – 210 µA` (`200 µA` at `~0.81 V`) | `~100 kΩ` |

### 1:1 Mirror (`W2 = 10 µm`)

<img width="1912" height="416" alt="dc_sweep_id_m2" src="https://github.com/user-attachments/assets/549fe0dd-e366-402d-ba9f-905954423282" />


### 1:2 Scaled Mirror (`W2 = 20 µm`)

<img width="1908" height="415" alt="dc_sweep_1to2" src="https://github.com/user-attachments/assets/04f93673-f9fd-47f6-ba25-18611601a29d" />


### Key Observations

* **Ratio Scaling:** Doubling `W2` from `10 µm` to `20 µm` doubles `Id(M2)` from `100 µA` to `200 µA` at `V2 ≈ 0.81 V` (`Vds2 = Vds1`).
* **Constant Compliance Voltage:** `VDSAT` remains `~0.41 V` in both cases because `Vgs` is fixed by the reference branch (`M1` and `Iref`).
* **Output Resistance Trade-Off:** Doubling `Iout` halves $r_{out}$ (`200 kΩ` → `100 kΩ`), visible as a steeper absolute saturation slope (`µA/V`) in the `1:2` curve.

## Repository Structure

    ├── README.md
    ├── cmos_current_mirror.asc
    └── images/
        ├── schematic.png
        ├── dc_sweep_id_m2.png
        └── dc_sweep_1to2.png

## Planned Extensions

* Implement a **Cascode Current Mirror** to boost $r_{out}$ ($\approx g_m r_o^2$) and compare its saturation flatness against the basic mirror
* Translate the verified schematic to physical layout with matching/symmetry (common-centroid `ABBA`, dummy fingers, guard rings) and DRC/LVS verification using open-source EDA tools (Electric VLSI / Magic + SKY130)
