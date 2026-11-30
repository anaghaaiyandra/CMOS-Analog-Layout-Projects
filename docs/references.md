# Technical References & Literature Review

This document compiles the textbooks, IEEE papers, and university lecture notes used to derive the hand calculations, design the current mirror topologies, and plan the physical layout in this repository.

## 1. Current Mirror Theory & Output Resistance

| Source | Focus Area | How It Applied to This Project |
| :--- | :--- | :--- |
| **B. Razavi**, *Design of Analog CMOS Integrated Circuits*, 2nd ed., McGraw-Hill, Ch. 5 ([PDF](https://kolegite.com/EE_library/books_and_lectures/%D0%90%D0%BD%D0%B0%D0%BB%D0%BE%D0%B3%D0%BE%D0%B2%D0%B0%20%D1%81%D1%85%D0%B5%D0%BC%D0%BE%D1%82%D0%B5%D1%85%D0%BD%D0%B8%D0%BA%D0%B0/%D0%A3%D1%87%D0%B5%D0%B1%D0%BD%D0%B8%D1%86%D0%B8%20%D0%BE%D1%82%20%D0%93%D0%B5%D0%BE%D1%80%D0%B3%D0%B8%20%D0%93%D0%B5%D0%BE%D1%80%D0%B3%D0%B8%D0%B5%D0%B2/Design-of-Analog-CMOS-Integrated-Circuits.pdf)) | Basic & cascode current mirrors, channel-length modulation, small-signal $r_{out}$ | Used for square-law sizing ($W/L = 10$), calculating $V_{DSAT} \approx 0.41\text{ V}$, deriving $r_{out} = 1/(\lambda I_D)$ (`200 kΩ` / `100 kΩ`), and analyzing cascode shielding ($r_{out} \approx g_m r_o^2$). |

## 2. Wide-Swing Cascode Headroom Optimization

| Source | Focus Area | How It Applied to This Project |
| :--- | :--- | :--- |
| **B. D. Miser**, *Design of a Wide-Swing Cascode Beta-Multiplier Current Reference* (citing Baker, Li & Boyce) ([Thesis PDF](https://trace.tennessee.edu/server/api/core/bitstreams/471b3dcd-58a8-4126-a330-999d2d218ed7/content)) | High-swing / wide-swing cascode biasing and minimum compliance voltage | Guided the modification from the standard cascode ($V_{OUT,\min} = V_{TH} + 2V_{OV} \approx 1.22\text{ V}$) to the wide-swing cascode ($V_b = V_{TH} + 2V_{OV} \approx 1.22\text{ V}$, reducing $V_{OUT,\min}$ to $2V_{DSAT} \approx 0.80\text{ V}$). |

## 3. Device Matching & Analog Physical Layout

| Source | Focus Area | How It Applied to This Project |
| :--- | :--- | :--- |
| **M. J. M. Pelgrom, A. C. J. Duinmaijer, & A. P. G. Welbers**, "Matching Properties of MOS Transistors," *IEEE J. Solid-State Circuits*, vol. 24, no. 5, pp. 1433–1439, Oct. 1989 ([IEEE PDF](https://ewh.ieee.org/r5/denver/sscs/References/1989_10_Pelgrom.pdf)) | Statistical $V_{TH}$ and $\beta$ mismatch ($\sigma^2 \propto 1/WL$), spatial gradients | Establishes why larger gate area ($W \times L$), identical unit-cell orientation, and compact spacing are required to minimize mirror current mismatch. |
| **B. E. Boser**, "EE240B: Advanced Analog Integrated Circuits — Matching," UC Berkeley ([Course PDF](https://people.eecs.berkeley.edu/~boser/courses/240B/lectures/M13%20Matching.pdf)) | Practical Pelgrom mismatch coefficients and process variation budgeting | Connects Pelgrom's mismatch model to practical CMOS device sizing and systematic vs. random variation trade-offs. |
| **A. Hastings**, *The Art of Analog Layout*, Prentice Hall ([Reference](https://www.scribd.com/document/449469701/The-Art-of-Analog-Layout-pdf)) | Common-centroid (`ABBA`) placement, interdigitation, dummy devices, guard rings | Reference for the planned physical layout phase (matched unit fingers, dummy edges, `VSS` substrate guard rings, and DRC/LVS signoff). |
