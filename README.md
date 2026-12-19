# Field-Oriented and V/f Control of a Three-Phase Induction Machine

Torque and speed control of an induction machine using a three-phase, two-level voltage source inverter.

**Development environment:** MATLAB/Simulink R2021b

## Control Components (Simulink)

- **Maximum Torque per Ampere (MTPA)** – Optimal D-Q current reference calculation.
- **D-Q Current Controllers** – Integrated controllers for current regulation.
- **Space Vector Modulation (SVM)** – Switching vector-based inverter control.
- **Current-Based Rotor Flux Estimation** – Calculation of rotor flux magnitude and angle.
- **V/f Control** – Voltage-to-frequency control for speed regulation.
- **Clarke, Park and Inverse Park Transformations** – Coordinate transformations for vector control.
- **Infinite Impulse Response (IIR) Filter** – Parameterizable filter based on cutoff frequency.

## Hardware Components (Simscape)

- Two-Level Three-Phase Voltage Source Inverter.
- Three-Phase Induction Machine.

## Implemented Control Strategies

- **Field-Oriented Control (FOC):** Closed-loop vector control using the D-Q reference frame, enabling independent control of torque and rotor flux.
- **V/f Control:** Scalar voltage-to-frequency control, maintaining an approximately constant air-gap flux over the operating speed range.

Both control strategies are implemented to investigate and compare the torque and speed control performance of the induction machine.

## Figures

![Figure 1](img/UF_control_sim.png)

![Figure 2](img/Field_oriented_control_sim.png)

![Figure 3](img/YKQEYD_Arnoczy_PREZ_page-0001.jpg)

![Figure 4](img/YKQEYD_Arnoczy_PREZ_page-0002.jpg)

![Figure 5](img/YKQEYD_Arnoczy_PREZ_page-0003.jpg)

![Figure 6](img/YKQEYD_Arnoczy_PREZ_page-0004.jpg)

![Figure 7](img/YKQEYD_Arnoczy_PREZ_page-0005.jpg)

![Figure 8](img/YKQEYD_Arnoczy_PREZ_page-0006.jpg)

![Figure 9](img/YKQEYD_Arnoczy_PREZ_page-0007.jpg)

![Figure 10](img/YKQEYD_Arnoczy_PREZ_page-0008.jpg)

![Figure 11](img/YKQEYD_Arnoczy_PREZ_page-0009.jpg)

![Figure 12](img/YKQEYD_Arnoczy_PREZ_page-0010.jpg)

![Figure 13](img/YKQEYD_Arnoczy_PREZ_page-0011.jpg)

![Figure 14](img/YKQEYD_Arnoczy_PREZ_page-0012.jpg)

![Figure 15](img/YKQEYD_Arnoczy_PREZ_page-0013.jpg)

![Figure 16](img/YKQEYD_Arnoczy_PREZ_page-0014.jpg)

![Figure 17](img/YKQEYD_Arnoczy_PREZ_page-0015.jpg)

![Figure 18](img/YKQEYD_Arnoczy_PREZ_page-0016.jpg)

![Figure 19](img/YKQEYD_Arnoczy_PREZ_page-0017.jpg)

![Figure 20](img/YKQEYD_Arnoczy_PREZ_page-0018.jpg)

![Figure 21](img/YKQEYD_Arnoczy_PREZ_page-0019.jpg)