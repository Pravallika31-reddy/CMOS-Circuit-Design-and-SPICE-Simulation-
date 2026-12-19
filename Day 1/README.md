# Day 01 – CMOS Circuit Design and SPICE Simulation using SKY130

**Technology:** SKY130 PDK  
**Simulator:** Ngspice 45.2  
**Analysis:** DC Sweep Analysis  

## Overview

Day 01 focuses on MOSFET device physics, CMOS circuit characterization, threshold voltage, body effect, drain current modelling and the simulation of NMOS output characteristics using the SKY130 PDK.

## Table of Contents

- [Introduction to CMOS and SPICE](#1-introduction-to-cmos-and-spice)
- [Standard Cell Characterization](#2-standard-cell-characterization)
- [NMOS Device Fundamentals](#3-nmos-device-fundamentals)
- [Threshold Voltage and Body Effect](#4-threshold-voltage-and-body-effect)
- [NMOS Drain Current](#5-nmos-drain-current)
- [Pinch-Off and Saturation](#6-pinch-off-and-saturation)
- [SPICE Modelling](#7-spice-modelling)
- [SKY130 NMOS Simulation](#8-sky130-nmos-simulation)
- [Equation Quick Reference](#9-equation-quick-reference)
- [Key Learnings](#10-key-learnings)

---

## 1. Introduction to CMOS and SPICE

SPICE (Simulation Program with Integrated Circuit Emphasis) enables transistor-level simulation and electrical characterization of integrated circuits before fabrication.

A CMOS inverter consists of complementary PMOS and NMOS transistors connected between V<sub>DD</sub> and ground.

The PMOS forms the pull-up network, while the NMOS forms the pull-down network.

| Input | PMOS | NMOS | Output |
|:-----:|:----:|:----:|:------:|
| 0 | ON | OFF | 1 |
| 1 | OFF | ON | 0 |

### Origin of Cell Delay

The finite time required to charge and discharge the output load capacitance introduces propagation delay.

> **I = C<sub>L</sub> (dV/dt)**  
> **Δt ≈ C<sub>L</sub> ΔV / I**

The switching delay depends on the load capacitance, transistor driving capability and operating conditions.

### Applications of SPICE

- Transistor-level circuit simulation
- Voltage and current analysis
- Propagation delay measurement
- Power consumption estimation
- Standard cell characterization
- PVT analysis

---

## 2. Standard Cell Characterization

Standard cell characterization determines the timing, power and electrical characteristics of a cell under different input transitions, output loads and operating conditions.

### 2.1 Clock Buffer Tree

<img width="1160" height="365" alt="image" src="https://github.com/user-attachments/assets/1eabfa12-91a8-406c-80be-49a89f4fca25" />


*Figure 1. Two-level clock buffer tree and load capacitance calculation.*

The clock distribution network consists of two levels of buffering with identical buffers at the second level.

The load driven by each buffer is determined by the capacitances connected directly to its output.

### 2.2 Load Capacitance Calculation

**Given specifications**

- C₁ = C₂ = C₃ = C₄ = 25 fF
- C<sub>buf1</sub> = C<sub>buf2</sub> = 30 fF

| Node | Expression | Calculation | Total Load |
|:----:|------------|-------------|:----------:|
| A | C<sub>buf1</sub> + C<sub>buf2</sub> | 30 + 30 | 60 fF |
| B | C₁ + C₂ | 25 + 25 | 50 fF |
| C | C₃ + C₄ | 25 + 25 | 50 fF |

### Observations

- Node A drives two second-level buffers.
- Nodes B and C drive two flip-flops each.
- Both second-level branches experience equal capacitive loading.
- Balanced loading helps reduce differences in branch delays.

### 2.3 Timing Parameters

| Parameter | Expression |
|-----------|------------|
| Propagation Delay | t<sub>p</sub> = (t<sub>pLH</sub> + t<sub>pHL</sub>)/2 |
| Rise Time | t<sub>r</sub> = t<sub>90%</sub> − t<sub>10%</sub> |
| Fall Time | t<sub>f</sub> = t<sub>10%</sub> − t<sub>90%</sub> |
| Slew | Transition time between specified voltage levels |

### 2.4 Delay Lookup Table

The delay of a standard cell is characterized as a function of input slew and output load capacitance.

| Input Slew / Load | 10 fF | 30 fF | 50 fF | 70 fF | 90 fF | 110 fF |
|-------------------|-------|-------|-------|-------|-------|--------|
| 20 ps | X1 | X2 | X3 | X4 | X5 | X6 |
| 40 ps | X7 | X8 | X9 | X10 | X11 | X12 |
| 60 ps | X13 | X14 | X15 | X16 | X17 | X18 |
| 80 ps | X19 | X20 | X21 | X22 | X23 | X24 |

Each entry represents a characterized delay obtained through SPICE simulation.

For intermediate load values, interpolation is used to estimate the delay.

For example, at 40 ps input slew and 60 fF output load,

> **Delay = (X₉ + X₁₀)/2**

The characterized timing values are stored in Liberty (`.lib`) files and subsequently used during Static Timing Analysis (STA).

### 2.5 PVT Analysis

| Parameter | Description |
|-----------|-------------|
| Process | Manufacturing variations |
| Voltage | Supply voltage variations |
| Temperature | Operating temperature variations |

PVT characterization helps evaluate circuit performance across different operating conditions.

---

## 3. NMOS Device Fundamentals

An NMOS transistor is a four-terminal voltage-controlled semiconductor device in which electrons are the primary charge carriers during conduction.

### 3.1 Physical Structure

- P-type substrate
- Heavily doped N+ source and drain regions
- Silicon dioxide (SiO₂) gate insulation
- Gate electrode
- Device isolation regions

### 3.2 Device Terminals

| Terminal | Symbol | Function |
|----------|:------:|----------|
| Gate | G | Controls channel formation |
| Source | S | Supplies electrons |
| Drain | D | Collects electrons |
| Body | B | Establishes substrate potential |

### 3.3 NMOS and PMOS Comparison

| Parameter | NMOS | PMOS |
|-----------|------|------|
| Body | P-type | N-type |
| Source and Drain | N+ | P+ |
| Charge Carriers | Electrons | Holes |
| Carrier Mobility | Higher | Lower |
| CMOS Function | Pull-down | Pull-up |

---

## 4. Threshold Voltage and Body Effect

### 4.1 Channel Formation

When a positive voltage is applied to the gate of an NMOS transistor, holes are repelled from the semiconductor surface, creating a depletion region.

Further increase in gate voltage attracts electrons towards the oxide-semiconductor interface, resulting in strong inversion.

<!-- Insert strong inversion screenshot -->

| Condition | Device Behaviour |
|-----------|------------------|
| V<sub>GS</sub> = 0 | No strong inversion channel |
| 0 < V<sub>GS</sub> < V<sub>T</sub> | Depletion and weak inversion |
| V<sub>GS</sub> ≈ V<sub>T</sub> | Onset of strong inversion |
| V<sub>GS</sub> > V<sub>T</sub> | Conducting inversion channel |

### 4.2 Threshold Voltage

Threshold voltage represents the gate-to-source voltage associated with the onset of strong inversion.

The effective gate voltage above threshold is called the overdrive voltage.

> **V<sub>OV</sub> = V<sub>GS</sub> − V<sub>T</sub>**

### 4.3 Body Effect

Body effect refers to the variation in threshold voltage due to a potential difference between the source and body terminals.

> **V<sub>SB</sub> = V<sub>S</sub> − V<sub>B</sub>**

| Body Bias | Threshold Voltage |
|-----------|-------------------|
| V<sub>SB</sub> = 0 | V<sub>T</sub> = V<sub>T0</sub> |
| V<sub>SB</sub> > 0 | V<sub>T</sub> > V<sub>T0</sub> |

### Threshold Voltage Equation

> **V<sub>T</sub> = V<sub>T0</sub> + γ[√(2∣φ<sub>F</sub>∣ + V<sub>SB</sub>) − √(2∣φ<sub>F</sub>∣)]**

| Parameter | Expression |
|-----------|------------|
| Body-Effect Coefficient | γ = √(2qε<sub>si</sub>N<sub>A</sub>) / C<sub>ox</sub> |
| Thermal Voltage | φ<sub>t</sub> = k<sub>B</sub>T/q |
| Fermi Potential | ∣φ<sub>F</sub>∣ = φ<sub>t</sub> ln(N<sub>A</sub>/n<sub>i</sub>) |
| Oxide Capacitance | C<sub>ox</sub> = ε<sub>ox</sub>/t<sub>ox</sub> |

**Observation:** Increasing reverse body bias increases depletion width and threshold voltage, reducing the drain current at a fixed gate voltage.

---

## 5. NMOS Drain Current

### 5.1 Resistive Region of Operation

An NMOS transistor operates in the linear or resistive region when a continuous inversion channel exists between its source and drain.

**Operating conditions**

> V<sub>GS</sub> > V<sub>T</sub>  
> 0 ≤ V<sub>DS</sub> < V<sub>GS</sub> − V<sub>T</sub>

### 5.2 Channel Charge Distribution

The channel potential varies along the channel length from source to drain.

| Position | Channel Potential |
|----------|-------------------|
| Source | V(0) = 0 |
| Intermediate Point | V(x) |
| Drain | V(L) = V<sub>DS</sub> |

The inversion charge per unit area is

> **Q<sub>i</sub>(x) = −C<sub>ox</sub>[V<sub>GS</sub> − V<sub>T</sub> − V(x)]**

As the channel potential increases towards the drain, the magnitude of inversion charge decreases.

### 5.3 Current Transport Mechanisms

| Drift Current | Diffusion Current |
|---------------|-------------------|
| Driven by electric field | Driven by concentration gradient |
| Depends on carrier mobility | Depends on diffusion coefficient |
| Dominant in the ideal strong-inversion model | Significant in weak inversion |

### 5.4 Drain Current Derivation

Using the gradual channel approximation and constant carrier mobility,

**Drift velocity magnitude**

> v<sub>d</sub> = μ<sub>n</sub> (dV/dx)

**Drain current**

> I<sub>D</sub> = W ∣Q<sub>i</sub>(x)∣ v<sub>d</sub>

Substituting the inversion charge and drift velocity,

> I<sub>D</sub> = μ<sub>n</sub>C<sub>ox</sub>W [V<sub>GS</sub> − V<sub>T</sub> − V(x)] (dV/dx)

Separating the variables and integrating from source to drain,

> ∫₀ᴸ I<sub>D</sub> dx = μ<sub>n</sub>C<sub>ox</sub>W ∫₀<sup>VDS</sup> [(V<sub>GS</sub> − V<sub>T</sub>) − V] dV

Evaluating the integral,

> I<sub>D</sub>L = μ<sub>n</sub>C<sub>ox</sub>W [(V<sub>GS</sub> − V<sub>T</sub>)V<sub>DS</sub> − V<sub>DS</sub>²/2]

The transistor gain factor is

> **K<sub>n</sub> = μ<sub>n</sub>C<sub>ox</sub>(W/L)**

Therefore, the drain current in the linear region is

> **I<sub>D</sub> = K<sub>n</sub>[(V<sub>GS</sub> − V<sub>T</sub>)V<sub>DS</sub> − V<sub>DS</sub>²/2]**

### 5.5 Numerical Analysis

| Parameter | Value |
|-----------|:-----:|
| V<sub>GS</sub> | 1 V |
| V<sub>DS</sub> | 0.05 V |
| V<sub>T</sub> | 0.45 V |
| V<sub>OV</sub> | 0.55 V |

Since 0.05 V < 0.55 V, the transistor operates in the linear region.

> I<sub>D</sub>/K<sub>n</sub> = [(1 − 0.45)(0.05) − (0.05)²/2] V²  
> I<sub>D</sub>/K<sub>n</sub> = (0.0275 − 0.00125) V²  
> **I<sub>D</sub>/K<sub>n</sub> = 0.02625 V²**

### 5.6 Small Drain Voltage Approximation

For V<sub>DS</sub> ≪ V<sub>GS</sub> − V<sub>T</sub>, the quadratic term becomes negligible.

> **I<sub>D</sub> ≈ K<sub>n</sub>(V<sub>GS</sub> − V<sub>T</sub>)V<sub>DS</sub>**

Comparing with Ohm's law,

> **R<sub>ON</sub> ≈ 1/[K<sub>n</sub>(V<sub>GS</sub> − V<sub>T</sub>)]**

**Observation:** At sufficiently small drain voltages, NMOS behaves approximately as a voltage-controlled resistor.

---

## 6. Pinch-Off and Saturation

### 6.1 Pinch-Off Phenomenon

As V<sub>DS</sub> increases, the gate-to-drain voltage decreases, reducing the inversion charge near the drain terminal.

Pinch-off occurs when V<sub>GD</sub> becomes equal to V<sub>T</sub>.

> V<sub>GD</sub> = V<sub>GS</sub> − V<sub>DS</sub>  
> V<sub>GD</sub> = V<sub>T</sub>  
> **V<sub>DS(sat)</sub> = V<sub>GS</sub> − V<sub>T</sub>**



### Operating Region Analysis

**Given:** V<sub>GS</sub> = 1 V and V<sub>T</sub> = 0.45 V

| VDS (V) | VGD (V) | Operating Region |
|:-------:|:-------:|------------------|
| 0.05 | 0.95 | Linear |
| 0.15 | 0.85 | Linear |
| 0.25 | 0.75 | Linear |
| 0.35 | 0.65 | Linear |
| 0.45 | 0.55 | Linear |
| 0.55 | 0.45 | Pinch-off boundary |
| 0.65 | 0.35 | Saturation |
| 0.75 | 0.25 | Saturation |
| 0.85 | 0.15 | Saturation |
| 0.95 | 0.05 | Saturation |

Drain current continues after pinch-off because the electric field sweeps electrons through the drain-side depletion region.

### 6.2 Saturation Current Derivation

At the onset of saturation,

> V<sub>DS</sub> = V<sub>GS</sub> − V<sub>T</sub>

Substituting into the linear-region equation,

> I<sub>D</sub> = K<sub>n</sub>[(V<sub>GS</sub> − V<sub>T</sub>)² − (V<sub>GS</sub> − V<sub>T</sub>)²/2]

Simplifying,

> **I<sub>D</sub> = ½ K<sub>n</sub>(V<sub>GS</sub> − V<sub>T</sub>)²**

Therefore,

> **I<sub>D</sub> = ½ μ<sub>n</sub>C<sub>ox</sub>(W/L)(V<sub>GS</sub> − V<sub>T</sub>)²**

### 6.3 Channel Length Modulation

Increasing drain voltage extends the drain depletion region towards the source, reducing the effective conducting channel length.

> **L<sub>eff</sub> = L − ΔL**

The modified saturation current equation is

> **I<sub>D</sub> = ½ K<sub>n</sub>(V<sub>GS</sub> − V<sub>T</sub>)²(1 + λV<sub>DS</sub>)**

Here, λ represents the channel length modulation coefficient.

### 6.4 Operating Regions Summary

| Region | Operating Condition | Behaviour |
|--------|---------------------|-----------|
| Cutoff | VGS < VT | Ideally OFF |
| Linear | VGS > VT and VDS < VGS − VT | Resistive |
| Saturation | VGS > VT and VDS ≥ VGS − VT | Approximate current source |

---

## 7. SPICE Modelling

A SPICE netlist describes circuit connectivity, device dimensions, technology models and simulation instructions.

### 7.1 SPICE Simulation Flow


| Step | Process | Description |
|:----:|---------|-------------|
| 01 | Circuit Design | Define transistor connections and dimensions. |
| 02 | Netlist Preparation | Describe circuit components and nodes. |
| 03 | Model Integration | Include SKY130 technology models. |
| 04 | Simulation Setup | Specify operating conditions and DC sweep parameters. |
| 05 | Ngspice Execution | Calculate node voltages and branch currents. |
| 06 | Waveform Analysis | Plot I<sub>D</sub> vs V<sub>DS</sub> characteristics. |
| 07 | Result Interpretation | Analyze linear and saturation regions. |

### 7.2 MOSFET Syntax

```spice
Mname Drain Gate Source Bulk ModelName W=Width L=Length
```

The standard MOSFET terminal order is **Drain, Gate, Source and Bulk (D-G-S-B)**.

### 7.3 Technology Model Parameters

| Parameter | Description |
|-----------|-------------|
| VTH0 | Zero-bias threshold voltage parameter |
| TOXE | Electrical oxide thickness |
| U0 | Low-field carrier mobility |
| K1 | First-order body-effect coefficient |
| K2 | Second-order body-effect coefficient |
| EPSROX | Relative permittivity of gate oxide |
| XJ | Junction depth |
| NDEP | Channel doping concentration |

### 7.4 SPICE Directives

| Directive | Purpose |
|-----------|---------|
| `.model` | Defines an individual device model |
| `.lib` | Loads a selected model library section |
| `.include` | Includes an external file |
| `.op` | Performs DC operating-point analysis |
| `.dc` | Performs DC sweep analysis |
| `.tran` | Performs transient analysis |
| `.end` | Terminates the netlist |

### 7.5 Effect of Transistor Sizing

> **I<sub>D</sub> ∝ W/L**

Under fixed bias conditions in the long-channel model, increasing W/L increases the current-driving capability.

Transistor sizing also influences propagation delay, capacitance, area and switching power.

---

## 8. SKY130 NMOS Simulation

### 8.1 Objective

To simulate and analyze the I<sub>D</sub>–V<sub>DS</sub> characteristics of a SKY130 NMOS transistor for different gate voltages using Ngspice.

### 8.2 Inspecting NMOS Model Parameters

```bash
cd ~/sky130CircuitDesignWorkshop/design/sky130_fd_pr/cells/nfet_01v8/
```

```bash
less sky130_fd_pr__nfet_01v8__tt.pm3.spice
```

<img width="1727" height="987" alt="Screenshot 2026-12-18 231009" src="https://github.com/user-attachments/assets/a4e345c8-632e-476f-aebe-cbce7f32087c" />

*Figure 2. SKY130 NMOS compact model and process parameters.*

The transistor model contains electrical and physical parameters used by Ngspice to calculate device characteristics.

### Model Parameters Identified

| Parameter | Value |
|-----------|-------|
| Device Type | NMOS |
| Model Level | 54 |
| Model Version | 4.5 |
| TOXM | 4.148 × 10⁻⁹ m |
| EPSROX | 3.9 |
| XJ | 1.5 × 10⁻⁷ m |
| NDEP | 1.7 × 10¹⁷ cm⁻³ |
| K1 | 0.54086565 |
| K2 | −0.026724591 |

The displayed model definition includes geometry and process-dependent parameters used to represent practical transistor behaviour.

### 8.3 Inspecting the Process Corner

```bash
less sky130_fd_pr__nfet_01v8__tt.corner.spice
```

The `tt` designation represents the Typical-Typical process corner.

### 8.4 Simulation Specifications

| Parameter | Value |
|-----------|-------|
| Technology | SKY130 |
| Simulator | Ngspice 45.2 |
| Device | sky130_fd_pr__nfet_01v8 |
| Process Corner | TT |
| Supply Voltage | 1.8 V |
| Channel Width | 5 µm |
| Channel Length | 2 µm |
| W/L Ratio | 2.5 |
| Gate Resistance | 55 Ω |
| Analysis | Nested DC Sweep |

### 8.5 SPICE Netlist

**File:** `day1_nfet_idvds_L2_W5.spice`

```spice
*Model Description
.param temp=27

*Including sky130 library files
.lib "sky130_fd_pr/models/sky130.lib.spice" tt

*Netlist Description
XM1 Vdd n1 0 0 sky130_fd_pr__nfet_01v8 w=5 l=2

R1 n1 in 55

Vdd vdd 0 1.8V
Vin in 0 1.8V

*Simulation commands

.op
.dc Vdd 0 1.8 0.1 Vin 0 1.8 0.2

.control
run
display
setplot dc1
.endc

.end
```

### Netlist Description

| Statement | Function |
|-----------|----------|
| `.param temp=27` | Defines a parameter named temp |
| `.lib` | Includes the SKY130 model library |
| `tt` | Selects the typical process corner |
| `XM1` | Instantiates the SKY130 NMOS subcircuit |
| `R1` | Defines the gate resistance |
| `Vdd` | Drain voltage source |
| `Vin` | Gate voltage source |
| `.op` | Calculates the DC operating point |
| `.dc` | Performs nested DC sweep analysis |
| `run` | Executes the simulation |
| `display` | Lists available simulation vectors |
| `setplot dc1` | Selects the DC sweep dataset |

The `X` prefix represents a subcircuit instance, whereas the `M` prefix represents a primitive MOSFET model.

### 8.6 DC Sweep Configuration

```spice
.dc Vdd 0 1.8 0.1 Vin 0 1.8 0.2
```

| Sweep | Start | Stop | Step Size | Points |
|-------|------:|-----:|----------:|-------:|
| VDS | 0 V | 1.8 V | 0.1 V | 19 |
| Gate Supply | 0 V | 1.8 V | 0.2 V | 10 |

The inner sweep varies the drain voltage while the outer sweep varies the gate supply voltage.

**Total DC Sweep Points**

> N<sub>VDS</sub> = (1.8 − 0)/0.1 + 1 = 19  
> N<sub>VGS</sub> = (1.8 − 0)/0.2 + 1 = 10  
> **N<sub>total</sub> = 19 × 10 = 190**

### 8.7 Running the Simulation

```bash
cd ~/sky130CircuitDesignWorkshop/design
ngspice day1_nfet_idvds_L2_W5.spice
```

### 8.8 Plotting the Output Characteristics

```spice
plot -vdd#branch
```

The negative sign compensates for the SPICE voltage-source current convention and displays the current delivered by the drain supply as a positive quantity.

### 8.9 Simulation Results

<img width="1673" height="981" alt="Screenshot 2026-12-18 231904" src="https://github.com/user-attachments/assets/321ad70d-dab2-45be-bc3f-c3b6bac2002f" />


*Figure 3. Simulated SKY130 NMOS drain current characteristics for different gate voltages.*

The simulation generates a family of drain current curves corresponding to different gate supply voltages.

| Axis | Parameter | Unit |
|------|-----------|------|
| X-axis | Drain-to-source voltage | V |
| Y-axis | Drain current | µA |

### Approximate Waveform Readings

The following current values were estimated from the plotted curves at V<sub>DS</sub> = 1.8 V.

| VGS (V) | Approximate ID (µA) |
|:-------:|:-------------------:|
| 0.8 | 20 |
| 1.0 | 60 |
| 1.2 | 120 |
| 1.4 | 195 |
| 1.6 | 280 |
| 1.8 | 380 |

*Values are visually estimated from the waveform. Exact values require numerical extraction from Ngspice.*

### Observations

- Drain current increases with gate-to-source voltage.
- At low drain voltages, the transistor exhibits approximately linear behaviour.
- As drain voltage increases, the current approaches saturation.
- The saturation current increases with gate overdrive voltage.
- A finite positive slope is observed in the saturation region, consistent with channel length modulation and other compact-model effects.
- Lower gate-voltage curves overlap near the zero-current axis.
- The highest plotted drain current is approximately 380 µA at VGS = VDS = 1.8 V.

### Theoretical and Simulated Comparison

| Characteristic | Long-Channel Theory | SKY130 Simulation |
|----------------|---------------------|-------------------|
| Low VDS | Approximately linear current | Approximately linear behaviour |
| Increasing VGS | Higher drain current | Higher drain current |
| Saturation | Constant current in the ideal model | Slight increase in current |
| Subthreshold Current | Neglected | Included in the compact model |
| Device Model | Simplified analytical equations | Technology-dependent compact model |

---

## 9. Equation Quick Reference

| Parameter | Mathematical Expression |
|:----------|:------------------------|
| Oxide Capacitance | C<sub>ox</sub> = ε<sub>ox</sub>/t<sub>ox</sub> |
| Thermal Voltage | φ<sub>t</sub> = k<sub>B</sub>T/q |
| Fermi Potential | ∣φ<sub>F</sub>∣ = φ<sub>t</sub> ln(N<sub>A</sub>/n<sub>i</sub>) |
| Body-Effect Coefficient | γ = √(2qε<sub>si</sub>N<sub>A</sub>)/C<sub>ox</sub> |
| Overdrive Voltage | V<sub>OV</sub> = V<sub>GS</sub> − V<sub>T</sub> |
| Inversion Charge | Q<sub>i</sub>(x) = −C<sub>ox</sub>[V<sub>OV</sub> − V(x)] |
| Drift Velocity | v<sub>d</sub> = μ<sub>n</sub>∣E∣ |
| Gain Factor | K<sub>n</sub> = μ<sub>n</sub>C<sub>ox</sub>(W/L) |
| Linear Current | I<sub>D</sub> = K<sub>n</sub>[V<sub>OV</sub>V<sub>DS</sub> − V<sub>DS</sub>²/2] |
| Small VDS Approximation | I<sub>D</sub> ≈ K<sub>n</sub>V<sub>OV</sub>V<sub>DS</sub> |
| ON Resistance | R<sub>ON</sub> ≈ 1/(K<sub>n</sub>V<sub>OV</sub>) |
| Pinch-Off Voltage | V<sub>DS(sat)</sub> = V<sub>OV</sub> |
| Saturation Current | I<sub>D</sub> = ½ K<sub>n</sub>V<sub>OV</sub>² |
| Channel Length Modulation | I<sub>D</sub> = ½ K<sub>n</sub>V<sub>OV</sub>²(1 + λV<sub>DS</sub>) |
| Propagation Delay | t<sub>p</sub> = (t<sub>pLH</sub> + t<sub>pHL</sub>)/2 |
| Switching Delay | Δt ≈ C<sub>L</sub>ΔV/I |

---

## 10. Key Learnings

- Understood the relationship between transistor driving strength, load capacitance and propagation delay.
- Explored NMOS construction, channel formation and body effect.
- Derived the linear and saturation region drain current equations.
- Analyzed pinch-off and channel length modulation.
- Examined SKY130 transistor model parameters.
- Performed nested DC sweep analysis using Ngspice.
- Compared analytical MOSFET characteristics with simulated SKY130 device behaviour.

---

## Conclusion

The SKY130 NMOS simulation demonstrated the transition from resistive operation to saturation as the drain voltage increased. The simulated characteristics showed an increase in drain current with gate voltage and a finite slope in saturation.

The experiment established the relationship between MOSFET device physics, transistor-level modelling and electrical circuit characterization.

---

## References

- VSD – CMOS Circuit Design and SPICE Simulations using SKY130
- [Ngspice Circuit Simulator](https://ngspice.sourceforge.io/)
- [SkyWater SKY130 PDK](https://github.com/google/skywater-pdk)
- [VLSI System Design](https://www.vlsisystemdesign.com/)
- [Day 01 Reference Repository](https://github.com/ananyarf/CMOS_and_SPICE/tree/main/Day-01)
