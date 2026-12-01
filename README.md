# CMOS Current Mirror Circuit Design, Simulation & Physical Layout

**Domain:** Analog IC Design | CMOS VLSI | Physical Layout  
**EDA Tools:** LTspice | Electric VLSI (`mocmos`, MOSIS SUBM)  
**Status:** Completed (Schematic, DC Sweep Verification, Physical Layout, DRC & LVS Passed)

## Overview

This repository documents the end-to-end transistor-level design, hand analysis, SPICE simulation, and physical layout verification of **CMOS NMOS current mirrors**. It progresses through four simulated topologies in **LTspice** (**1:1 basic**, **1:2 scaled**, **standard cascode**, and **wide-swing cascode**) and culminates in a **DRC- and LVS-clean physical layout** of the 1:1 NMOS current mirror in **Electric VLSI**.

## 1. Circuit Architectures & Device Sizing (LTspice)

* **Supply & Reference:** `VDD = 1.8 V`, `Iref = 100 µA`, all bulk terminals tied to `GND`
* **SPICE Model:** Level-1 NMOS (`VTO = 0.4 V`, `KP = 120 µA/V²`, `LAMBDA = 0.05 V⁻¹`)
* **Topologies Simulated:**
  1. **Basic 1:1 Mirror:** `M1`, `M2` with `W = 10 µm`, `L = 1 µm` (`W/L = 10`)
  2. **Scaled 1:2 Mirror:** `M1` (`W1 = 10 µm`), `M2` (`W2 = 20 µm`), `L = 1 µm`
  3. **Standard Cascode 1:1 Mirror:** `M1`–`M4` (`M3` stacked on `M1`, `M4` stacked on `M2`), all `W = 10 µm`, `L = 1 µm`
  4. **Wide-Swing Cascode 1:1 Mirror:** `M1`–`M4` (`W = 10 µm`, `L = 1 µm`), `M1`/`M2` gates tied to `M3` drain, `M3`/`M4` gates biased at `Vb = 1.22 V`

## 2. Hand Calculations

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

## 3. LTspice Simulation Results & Comparison

A DC sweep is applied to `V2` (output drain bias) from `0 V` to `1.8 V` in `10 mV` steps:

    .model NMOS_MOD NMOS (LEVEL=1 VTO=0.4 KP=120u LAMBDA=0.05)
    .dc V2 0 1.8 0.01

| Topology | `W2` | Target `Iout` | Min. Compliance ($V_{OUT,\min}$) | Saturation Behavior | Output Resistance ($r_{out}$) |
| :--- | :---: | :---: | :---: | :--- | :---: |
| **Basic 1:1 Mirror** | `10 µm` | `100 µA` | `~0.41 V` | `~97 µA – 105 µA` across `0.41–1.8 V` | `~200 kΩ` |
| **Scaled 1:2 Mirror** | `20 µm` | `200 µA` | `~0.41 V` | `~195 µA – 210 µA` across `0.41–1.8 V` | `~100 kΩ` |
| **Standard Cascode 1:1** | `10 µm` | `100 µA` | `~1.22 V` | Flat at `100 µA` above `~1.22 V` | $\approx g_m r_o^2$ ($\text{M}\Omega$ range) |
| **Wide-Swing Cascode 1:1** | `10 µm` | `100 µA` | `~0.80 V` | Flat at `100 µA` starting at `~0.80 V` | $\approx g_m r_o^2$ ($\text{M}\Omega$ range) |

[images/schematic.png](images/schematic.png)
[images/dc_sweep_id_m2.png](images/dc_sweep_id_m2.png)
[images/dc_sweep_1to2.png](images/dc_sweep_1to2.png)
[images/cascode_schematic.png](images/cascode_schematic.png)
[images/dc_sweep_cascode.png](images/dc_sweep_cascode.png)
[images/wide_swing_schematic.png](images/wide_swing_schematic.png)
[images/dc_sweep_wide_swing.png](images/dc_sweep_wide_swing.png)

## 4. Physical Layout & Verification (Electric VLSI)

The **1:1 NMOS current mirror** was implemented and verified in **Electric VLSI** using the `mocmos` technology (`scale = 200.0 nm`, MOSIS SUBM design rules):

* **Schematic (`current_mirror{sch}`):** Matched `nMos` pair (`W = 20`, `L = 2`, $W/L = 10$) with `IREF`, `IOUT`, and `gnd` exports (`Ground` characteristic).
* **Physical Layout (`current_mirror{lay}`):**
  * Matched `M1` and `M2` `nMos` transistors aligned horizontally with identical orientation.
  * Shared `gnd` substrate tap (`pAct`) wired in **Metal-1** to both `M1` and `M2` source `nAct` contacts.
  * **Polysilicon-1** gate-to-gate bus with a **Metal-1-to-Polysilicon-1 (`m1p`)** contact tying `M1` gate to `M1` drain (`IREF`).
* **Design Rule Check (DRC):** Passed full hierarchical DRC (`0 errors, 0 warnings`).
* **Layout Versus Schematic (NCC / LVS):** Passed hierarchical NCC (`exports match, topologies match` across `current_mirror{sch}` and `current_mirror{lay}`).

[images/electric_schematic.png](images/electric_schematic.png)
[images/electric_layout.png](images/electric_layout.png)
[images/electric_lvs_pass.png](images/electric_lvs_pass.png)

## Repository Structure

    ├── README.md
    ├── cmos_current_mirror.asc
    ├── cascode_current_mirror.asc
    ├── wide_swing_cascode.asc
    ├── cmos_current_mirror.jelib
    ├── docs/
    │   ├── references.md
    │   ├── current_mirrors_notes.pdf
    │   └── cascode_current_mirror_notes.pdf
    └── images/
        ├── schematic.png
        ├── dc_sweep_id_m2.png
        ├── dc_sweep_1to2.png
        ├── cascode_schematic.png
        ├── dc_sweep_cascode.png
        ├── wide_swing_schematic.png
        ├── dc_sweep_wide_swing.png
        ├── electric_schematic.png
        ├── electric_layout.png
        └── electric_lvs_pass.png

## References

For textbooks, IEEE papers, and lecture notes used in the circuit derivations and layout methodology, see [docs/references.md](docs/references.md).
