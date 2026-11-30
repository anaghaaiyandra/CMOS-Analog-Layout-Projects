# CMOS Current Mirror Circuit Design and Simulation

**Domain:** Analog IC Design | CMOS VLSI  
**EDA Tool:** LTspice  
**Status:** Completed (Basic 1:1, Scaled 1:2, Standard Cascode & Wide-Swing Cascode Verified)

## Overview

This repository contains the transistor-level design, hand analysis, and SPICE verification of **CMOS NMOS current mirrors** in **LTspice**. It progresses through four topologies—**1:1 basic**, **1:2 scaled**, **standard cascode**, and **wide-swing (low-voltage) cascode**—to evaluate MOSFET operating regions, ratioed current scaling, minimum output compliance voltage ($V_{OUT,\min}$), and output-resistance ($r_{out}$) vs. voltage-headroom trade-offs.

## Circuit Architectures & Device Sizing

* **Supply & Reference:** `VDD = 1.8 V`, `Iref = 100 µA`, all bulk terminals tied to `GND`
* **SPICE Model:** Level-1 NMOS (`VTO = 0.4 V`, `KP = 120 µA/V²`, `LAMBDA = 0.05 V⁻¹`)
* **Topologies Simulated:**
  1. **Basic 1:1 Mirror:** `M1`, `M2` with `W = 10 µm`, `L = 1 µm` (`W/L = 10`)
  2. **Scaled 1:2 Mirror:** `M1` (`W1 = 10 µm`), `M2` (`W2 = 20 µm`), `L = 1 µm`
  3. **Standard Cascode 1:1 Mirror:** `M1`–`M4` (`M3` stacked on `M1`, `M4` stacked on `M2`), all `W = 10 µm`, `L = 1 µm`
  4. **Wide-Swing Cascode 1:1 Mirror:** `M1`–`M4` (`W = 10 µm`, `L = 1 µm`), `M1`/`M2` gates tied to `M3` drain, `M3`/`M4` gates biased at `Vb = 1.22 V`

## Hand Calculations

Using $I_D = \frac{1}{2} \mu_n C_{ox} \frac{W}{L} (V_{GS} - V_{TH})^2$ in saturation:

* **Overdrive Voltage ($V_{OV} = V_{DSAT}$):**
  $$V_{OV} = \sqrt{\frac{2 I_{REF}}{KP \cdot (W/L)_1}} = \sqrt{\frac{2 \times 100\,\mu\text{A}}{120\,\mu\text{A/V}^2 \times 10}} \approx 0.408\text{ V}$$
* **Gate-Source Bias ($V_{GS}$):**
  $$V_{GS} = V_{TH} + V_{OV} \approx 0.40 + 0.408 = 0.808\text{ V}$$
* **Compliance Voltage & Output Resistance:**
  * **Basic 1:1 Mirror:** $V_{OUT,\min} = V_{DSAT} \approx 0.41\text{ V}$; $r_{out} = \frac{1}{\lambda I_D} = 200\text{ k}\Omega$
  * **Basic 1:2 Mirror:** $V_{OUT,\min} \approx 0.41\text{ V}$; $r_{out} = \frac{1}{\lambda (200\,\mu\text{A})} = 100\text{ k}\Omega$
  * **Standard Cascode:** $V_{OUT,\min} = V_{TH} + 2V_{OV} \approx 1.22\text{ V}$; $r_{out} \approx g_m r_o^2$ ($\text{M}\Omega$ range)
  * **Wide-Swing Cascode:** $V_{OUT,\min} = 2V_{DSAT} \approx 0.82\text{ V}$ (with $V_b = V_{TH} + 2V_{OV} \approx 1.22\text{ V}$); $r_{out} \approx g_m r_o^2$ ($\text{M}\Omega$ range)

## Simulation Setup

A DC sweep is applied to `V2` (output drain bias) from `0 V` to `1.8 V` in `10 mV` steps:

    .model NMOS_MOD NMOS (LEVEL=1 VTO=0.4 KP=120u LAMBDA=0.05)
    .dc V2 0 1.8 0.01

## Simulation Results & Comparison

| Topology | `W2` | Target `Iout` | Min. Compliance ($V_{OUT,\min}$) | Saturation Behavior | Output Resistance ($r_{out}$) |
| :--- | :---: | :---: | :---: | :--- | :---: |
| **Basic 1:1 Mirror** | `10 µm` | `100 µA` | `~0.41 V` | `~97 µA – 105 µA` across `0.41–1.8 V` | `~200 kΩ` |
| **Scaled 1:2 Mirror** | `20 µm` | `200 µA` | `~0.41 V` | `~195 µA – 210 µA` across `0.41–1.8 V` | `~100 kΩ` |
| **Standard Cascode 1:1** | `10 µm` | `100 µA` | `~1.22 V` | Flat at `100 µA` above `~1.22 V` | $\approx g_m r_o^2$ ($\text{M}\Omega$ range) |
| **Wide-Swing Cascode 1:1** | `10 µm` | `100 µA` | `~0.80 V` | Flat at `100 µA` starting at `~0.80 V` | $\approx g_m r_o^2$ ($\text{M}\Omega$ range) |

### 1. Basic Mirror (`1:1` and `1:2`)

[images/schematic.png](images/schematic.png)
[images/dc_sweep_id_m2.png](images/dc_sweep_id_m2.png)
[images/dc_sweep_1to2.png](images/dc_sweep_1to2.png)

### 2. Standard Cascode Mirror (`1:1`)

[images/cascode_schematic.png](images/dc_sweep_cascode.png)

### 3. Wide-Swing Cascode Mirror (`1:1`)

[images/wide_swing_schematic.png](images/dc_sweep_wide_swing.png)

### Key Engineering Takeaways

* **Ratio Scaling:** Doubling `W2` (`10 µm` → `20 µm`) doubles `Iout` (`100 µA` → `200 µA`) while keeping `VDSAT` constant (`~0.41 V`), at the cost of halving $r_{out}$ (`200 kΩ` → `100 kΩ`).
* **Cascode Shielding vs. Headroom:** Stacking `M3` and `M4` shields `M2`'s drain from `Vout` swings, eliminating nearly all current drift, at the cost of raising $V_{OUT,\min}$ from `~0.41 V` to `~1.22 V`.
* **Wide-Swing Cascode Improvement:** Decoupling `M3`/`M4` gates to `Vb = 1.22 V` and driving `M1`/`M2` gates from `M3` drain recovers **~0.4 V** of output swing ($V_{OUT,\min}$ drops from `~1.22 V` to **`~0.80 V`**) while preserving the flat $g_m r_o^2$ saturation curve.

## Repository Structure

    ├── README.md
    ├── cmos_current_mirror.asc
    ├── cascode_current_mirror.asc
    ├── wide_swing_cascode.asc
    └── images/
        ├── schematic.png
        ├── dc_sweep_id_m2.png
        ├── dc_sweep_1to2.png
        ├── cascode_schematic.png
        ├── dc_sweep_cascode.png
        ├── wide_swing_schematic.png
        └── dc_sweep_wide_swing.png

## Planned Extension

* Translate the verified 1:1 current mirror schematic to physical layout with matching/symmetry (common-centroid `ABBA`, dummy fingers, guard rings) and DRC/LVS verification using open-source EDA tools (Electric VLSI / Magic + SKY130)

## References

For textbooks, IEEE papers, and lecture notes used in the circuit derivations and planned layout methodology, see [docs/references.md](docs/references.md).
