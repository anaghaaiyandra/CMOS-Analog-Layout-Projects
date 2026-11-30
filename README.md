
# CMOS Analog Circuit Design and Layout Projects

**Focus:** Analog IC Design | CMOS VLSI | Physical Layout  
**Tools:** Cadence Virtuoso | Linux  
**Status:** In Progress

## Overview

This repository documents my independent learning and implementation of CMOS analog circuit design and physical layout techniques using Cadence Virtuoso.

The primary objective is to develop practical understanding of transistor-level circuit design, MOSFET operation, device sizing, current matching, layout symmetry, routing, and physical verification.

This project builds upon my academic exposure to Cadence Virtuoso through CMOS VLSI Design coursework.

---

## Project 1: CMOS Current Mirror Design and Layout

**Status:** In Progress  
**EDA Tool:** Cadence Virtuoso

### Objectives

- Understand MOSFET operating regions and biasing.
- Design a transistor-level CMOS current mirror.
- Analyse reference and output current behaviour.
- Investigate transistor sizing and current matching.
- Develop a physical layout with attention to device placement and routing.
- Explore Design Rule Check (DRC) and Layout Versus Schematic (LVS) verification.

### Planned Implementation

1. Review MOSFET fundamentals and current mirror operation.
2. Develop the transistor-level schematic in Cadence Virtuoso.
3. Perform operating-point and DC sweep simulations.
4. Analyse current accuracy and output compliance.
5. Implement the physical layout.
6. Apply appropriate matching and symmetry techniques.
7. Perform DRC/LVS verification where supported by the available PDK and tool flow.

### Expected Deliverables

- Circuit schematic
- Device sizing and design calculations
- Simulation results and plots
- Physical layout screenshots
- Verification reports, where available
- Design observations and conclusions

---

## Future Work

### Project 2: CMOS Differential Amplifier

- Differential pair design
- Current-mirror active load
- Biasing and operating-point analysis
- AC and transient simulations
- Symmetric physical layout

### Project 3: Two-Stage CMOS Operational Amplifier

- Gain-stage implementation
- Frequency response analysis
- Stability and phase-margin evaluation
- Power and transient analysis

### Project 4: CMOS Standard Cell Layout

- CMOS inverter
- NAND and NOR gates
- 2:1 multiplexer
- D latch and D flip-flop

---

## Technical Areas

- CMOS transistor fundamentals
- Analog circuit design
- MOSFET biasing and sizing
- Current mirrors and differential amplifiers
- Physical layout and device matching
- Design Rule Checking (DRC)
- Layout Versus Schematic (LVS)
- Linux-based engineering workflows

---

## Repository Structure

```text
CMOS-Analog-Layout-Projects/
│
├── README.md
│
├── Project-1-Current-Mirror/
│   ├── README.md
│   ├── schematics/
│   ├── simulations/
│   ├── layouts/
│   └── verification/
│
├── Project-2-Differential-Amplifier/
│   └── README.md
│
├── Project-3-Two-Stage-CMOS-OpAmp/
│   └── README.md
│
└── Project-4-CMOS-Standard-Cells/
    └── README.md
```

---

## Learning Approach

Each completed design will be documented with:

- Circuit theory and design calculations
- Transistor-level schematic
- Simulation methodology and results
- Physical layout implementation
- Verification results
- Design challenges and observations

**Note:** This repository is an ongoing learning project. Planned activities and expected results are not represented as completed work. Verification status will be updated only after the corresponding checks have been performed.
