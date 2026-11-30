
# CMOS Analog Circuit Design and Simulation Projects

**Focus:** Analog IC Design | CMOS VLSI | Circuit Simulation  
**Tools:** LTspice (Active) | Open-Source Layout Tools — Electric VLSI / Magic (Planned)  
**Status:** In Progress

## Overview

This repository documents my independent learning and implementation of CMOS analog circuit design and transistor-level simulation using **LTspice**, building on my academic exposure to **Cadence Virtuoso** through 5th-semester CMOS VLSI Design coursework.

The primary objective is to develop practical intuition for MOSFET operation, device sizing ($W/L$), biasing, current matching, and output-resistance trade-offs through SPICE simulation, with planned extensions to physical layout and DRC/LVS verification using open-source EDA flows.

## Project 1: CMOS Current Mirror Circuit Design and Simulation

**Status:** In Progress  
**EDA Tool:** LTspice

### Objectives

* Understand MOSFET operating regions (cutoff, triode, saturation) and DC biasing.
* Design a transistor-level CMOS current mirror in LTspice.
* Analyze reference and output current behavior across varying load and bias conditions.
* Investigate transistor sizing ($W/L$), channel-length modulation, and current matching accuracy.
* Evaluate output compliance voltage and output resistance.

### Planned Implementation

1. Review MOSFET fundamentals, saturation conditions ($V_{DS} \ge V_{GS} - V_{TH}$), and current mirror operation.
2. Build the transistor-level CMOS current mirror schematic in LTspice (`.asc`).
3. Perform DC operating-point (`.op`) and DC sweep (`.dc`) simulations.
4. Analyze current-mirror ratio accuracy, output resistance, and compliance range across $W/L$ variations.
5. Document simulation plots, sizing calculations, and design observations.
6. *(Future Phase)* Extend the verified schematic to physical layout and DRC/LVS checks using Electric VLSI or Magic (SKY130).

### Expected Deliverables

* LTspice circuit schematic (`.asc`)
* Device sizing and hand calculations
* Operating-point and DC sweep simulation plots
* Design observations and conclusions

## Future Work

### Project 2: CMOS Differential Pair & Current-Mirror Load (LTspice)

* Differential gain, common-mode rejection, and tail-current biasing analysis

### Project 3: Physical Layout & Verification (Electric VLSI / Magic + SKY130)

* CMOS inverter and current mirror physical layout
* Matching/symmetry techniques (interdigitation, common-centroid, guard rings)
* Design Rule Check (DRC) and Layout Versus Schematic (LVS) verification

## Technical Areas

* CMOS transistor fundamentals
* Analog circuit design and SPICE simulation (LTspice)
* MOSFET biasing and $W/L$ sizing
* Current mirrors and differential amplifiers
* Physical layout, device matching, DRC, and LVS (planned)

## Learning Approach

Each completed design will be documented with:

* Circuit theory and hand calculations
* Transistor-level schematic (`.asc`)
* Simulation methodology, waveforms, and results
* Design challenges and observations

**Note:** This repository is an ongoing learning project. Planned activities and expected results are not represented as completed work, and verification or layout status will be updated only after the corresponding checks have been performed.
