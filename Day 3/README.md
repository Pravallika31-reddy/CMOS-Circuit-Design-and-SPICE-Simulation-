# Day 03 – CMOS Inverter Characteristics and Switching Threshold

**Course:** VSD – CMOS Circuit Design and SPICE Simulations using SKY130

**Tools:** Ngspice 45.2 · SkyWater SKY130 PDK · TT corner · 27 °C

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [MOSFET as a Switch and CMOS Inverter Operation](#2-mosfet-as-a-switch-and-cmos-inverter-operation)
3. [Voltage Transfer Characteristics of CMOS Inverter](#3-voltage-transfer-characteristics-of-cmos-inverter)
4. [SPICE Deck Creation and Simulation Setup](#4-spice-deck-creation-and-simulation-setup)
5. [Static Behaviour and Switching Threshold](#5-static-behaviour-and-switching-threshold)
6. [Analytical Derivation of Switching Threshold](#6-analytical-derivation-of-switching-threshold)
7. [Effect of PMOS and NMOS Transistor Sizing](#7-effect-of-pmos-and-nmos-transistor-sizing)
8. [Lab 1 – CMOS Inverter DC Analysis Using SKY130](#8-lab-1--cmos-inverter-dc-analysis-using-sky130)
9. [Dynamic Behaviour of CMOS Inverter](#9-dynamic-behaviour-of-cmos-inverter)
10. [Lab 2 – CMOS Inverter Transient Analysis Using SKY130](#10-lab-2--cmos-inverter-transient-analysis-using-sky130)
11. [Rise Time, Fall Time and Propagation Delay](#11-rise-time-fall-time-and-propagation-delay)
12. [Results and Conclusion](#12-results-and-conclusion)
13. [References](#references)

---

## 1. Introduction

A CMOS inverter is a fundamental building block of digital integrated circuits. It consists of complementary NMOS and PMOS transistors that produce an output opposite to the applied input.

**Objective:** understand the static and dynamic behaviour of a CMOS inverter, analyse its Voltage Transfer Characteristic (VTC), derive the switching threshold and study the effect of transistor sizing through SPICE simulations.

**Topics covered**

- MOSFET as a switch
- CMOS inverter operation
- NMOS and PMOS voltage relationships
- Voltage Transfer Characteristic (VTC) and its construction
- SPICE deck creation
- Static behaviour and switching threshold derivation
- Effect of transistor sizing
- DC and transient simulations using SKY130
- Rise time, fall time and propagation delay

---

## 2. MOSFET as a Switch and CMOS Inverter Operation

A MOSFET can be modelled as a voltage-controlled switch whose state depends on the gate-to-source voltage.

### NMOS Transistor

<p align="center"><i>V</i><sub>GS</sub> &gt; <i>V</i><sub>Tn</sub> → NMOS ON &nbsp;&nbsp;&nbsp;&nbsp; <i>V</i><sub>GS</sub> &lt; <i>V</i><sub>Tn</sub> → NMOS OFF</p>

- ON: a conducting path with finite resistance.
- OFF: approximately an open switch.

### PMOS Transistor

<p align="center"><i>V</i><sub>SG</sub> &gt; |<i>V</i><sub>Tp</sub>| → PMOS ON &nbsp;&nbsp;&nbsp;&nbsp; <i>V</i><sub>SG</sub> &lt; |<i>V</i><sub>Tp</sub>| → PMOS OFF</p>

### Comparison of NMOS and PMOS

| Parameter | NMOS | PMOS |
|---|---|---|
| Channel carriers | Electrons | Holes |
| ON condition in an inverter | HIGH input | LOW input |
| OFF condition in an inverter | LOW input | HIGH input |
| Network | Pull-down | Pull-up |
| Carrier mobility | Higher | Lower |
| Strong logic level | Logic 0 | Logic 1 |

### CMOS Inverter Circuit

- Both gate terminals are connected to the input.
- Both drain terminals are connected to the output.
- The PMOS source and bulk are connected to V<sub>DD</sub>.
- The NMOS source and bulk are connected to ground.
- A load capacitance is connected between the output and ground.

<img width="1918" height="671" alt="Screenshot 2026-12-20 142744" src="https://github.com/user-attachments/assets/7841b958-3ac1-46c8-bddd-a1dc495133b2" />


*Reference circuit and equivalent switching models .*

### Case 1 – Input HIGH (<i>V</i><sub>in</sub> = <i>V</i><sub>DD</sub>)

<p align="center"><i>V</i><sub>GSn</sub> = <i>V</i><sub>DD</sub> → NMOS ON &nbsp;&nbsp;&nbsp;&nbsp; <i>V</i><sub>GSp</sub> = <i>V</i><sub>DD</sub> − <i>V</i><sub>DD</sub> = 0 → PMOS OFF</p>

The load capacitance discharges to ground through the NMOS, so <i>V</i><sub>out</sub> = 0 V.

### Case 2 – Input LOW (<i>V</i><sub>in</sub> = 0 V)

<p align="center"><i>V</i><sub>GSn</sub> = 0 → NMOS OFF &nbsp;&nbsp;&nbsp;&nbsp; <i>V</i><sub>GSp</sub> = 0 − <i>V</i><sub>DD</sub> = −<i>V</i><sub>DD</sub> → PMOS ON</p>

The load capacitance charges from V<sub>DD</sub> through the PMOS, so <i>V</i><sub>out</sub> = <i>V</i><sub>DD</sub>.

### Truth Table

| Input | PMOS | NMOS | Capacitor | Output |
|---|---|---|---|---|
| 0 | ON | OFF | Charges | 1 |
| 1 | OFF | ON | Discharges | 0 |

The CMOS inverter performs the logical NOT operation.

---

## 3. Voltage Transfer Characteristics of CMOS Inverter

The VTC gives the steady-state relationship between input and output voltage:

<p align="center"><i>V</i><sub>out</sub> = <i>f</i>(<i>V</i><sub>in</sub>)</p>

It is obtained by sweeping the input from 0 V to V<sub>DD</sub> and recording the output.

### Terminal Voltage Relationships

**NMOS** (source at ground, V<sub>SS</sub> = 0):

<p align="center"><i>V</i><sub>GSn</sub> = <i>V</i><sub>in</sub> − <i>V</i><sub>SS</sub> = <i>V</i><sub>in</sub> &nbsp;&nbsp;&nbsp;&nbsp; <i>V</i><sub>DSn</sub> = <i>V</i><sub>out</sub> − <i>V</i><sub>SS</sub> = <i>V</i><sub>out</sub></p>

**PMOS** (source at V<sub>DD</sub>):

<p align="center"><i>V</i><sub>GSp</sub> = <i>V</i><sub>in</sub> − <i>V</i><sub>DD</sub> &nbsp;&nbsp;&nbsp;&nbsp; <i>V</i><sub>DSp</sub> = <i>V</i><sub>out</sub> − <i>V</i><sub>DD</sub></p>

Using positive magnitudes:

<p align="center"><i>V</i><sub>SGp</sub> = <i>V</i><sub>DD</sub> − <i>V</i><sub>in</sub> &nbsp;&nbsp;&nbsp;&nbsp; <i>V</i><sub>SDp</sub> = <i>V</i><sub>DD</sub> − <i>V</i><sub>out</sub></p>

| Parameter | NMOS | PMOS |
|---|---|---|
| Gate voltage | <i>V</i><sub>in</sub> | <i>V</i><sub>in</sub> |
| Drain voltage | <i>V</i><sub>out</sub> | <i>V</i><sub>out</sub> |
| Source voltage | 0 V | <i>V</i><sub>DD</sub> |
| Gate-to-source voltage | <i>V</i><sub>in</sub> | <i>V</i><sub>in</sub> − <i>V</i><sub>DD</sub> |
| Drain-to-source voltage | <i>V</i><sub>out</sub> | <i>V</i><sub>out</sub> − <i>V</i><sub>DD</sub> |

### Graphical Construction of the VTC

1. **NMOS characteristics:** plot <i>I</i><sub>DSn</sub> vs <i>V</i><sub>DSn</sub> for several gate voltages. Since the source is grounded, <i>V</i><sub>DSn</sub> is the output voltage.
2. **PMOS characteristics:** plot <i>I</i><sub>DSp</sub> vs <i>V</i><sub>DSp</sub> and transform to the common output axis using
   <p align="center"><i>V</i><sub>out</sub> = <i>V</i><sub>DSp</sub> + <i>V</i><sub>DD</sub></p>
3. **Superimpose** the NMOS and PMOS current magnitudes on the same output-voltage axis. At steady state the currents are equal:
   <p align="center"><i>I</i><sub>DSn</sub> = −<i>I</i><sub>DSp</sub></p>
   Each intersection gives the output voltage for one input voltage.
4. **Plot** the resulting (<i>V</i><sub>in</sub>, <i>V</i><sub>out</sub>) pairs to obtain the VTC.

### Operating Regions

| Region | NMOS | PMOS | Output behaviour |
|---|---|---|---|
| 1 | Cutoff | Linear | Output HIGH |
| 2 | Saturation | Linear | Output starts decreasing |
| 3 | Saturation | Saturation | Rapid output transition |
| 4 | Linear | Saturation | Output approaches LOW |
| 5 | Linear | Cutoff | Output LOW |

- **Region 1:** input is low, NMOS is off and PMOS connects the output to V<sub>DD</sub>.
- **Region 2:** NMOS begins conducting and the output starts to fall.
- **Region 3:** both transistors conduct; a small change in input causes a large change in output.
- **Region 4:** the pull-down network strengthens and the output approaches ground.
- **Region 5:** PMOS is off and NMOS connects the output to ground.

---

## 4. SPICE Deck Creation and Simulation Setup

A SPICE deck is a text file containing the circuit connections, device models, component values, sources and simulation commands.

| Section | Description |
|---|---|
| Model description | Defines simulation parameters |
| Technology library | Includes transistor device models |
| Netlist description | Specifies circuit connections |
| Component values | Transistor dimensions and load capacitance |
| Voltage sources | Supply and input voltages |
| Simulation commands | Required analysis |
| Control block | Runs the simulation and plotting commands |

### Including the SKY130 Library

```spice
.lib "sky130_fd_pr/models/sky130.lib.spice" tt
```

The `tt` corner selects typical NMOS and typical PMOS conditions.

### Transistor Terminal Order

SKY130 transistor subcircuits use the order **Drain → Gate → Source → Bulk**.

**PMOS**

```spice
XM1 out in vdd vdd sky130_fd_pr__pfet_01v8 w=0.84 l=0.15
```

| Terminal | Connection |
|---|---|
| Drain | `out` |
| Gate | `in` |
| Source | `vdd` |
| Bulk | `vdd` |

**NMOS**

```spice
XM2 out in 0 0 sky130_fd_pr__nfet_01v8 w=0.36 l=0.15
```

| Terminal | Connection |
|---|---|
| Drain | `out` |
| Gate | `in` |
| Source | Ground |
| Bulk | Ground |

### Load Capacitance

```spice
Cload out 0 50fF
```

The load capacitance models interconnect capacitance, parasitics and the input capacitance of following gates. It determines how quickly the output can charge and discharge.

### Simulation Flow

```text
Circuit Design → SPICE Netlist → Technology Library → Simulation → Waveforms → Result Analysis
```

### Ngspice Commands

| Command | Description |
|---|---|
| `ngspice` | Launch the simulator |
| `source <file>` | Load a netlist |
| `run` | Execute the simulation |
| `setplot` | List available datasets |
| `setplot dc1` | Select the first DC dataset |
| `setplot tran1` | Select the first transient dataset |
| `display` | List available vectors |
| `plot out vs in` | Plot the VTC |
| `plot out in` | Plot input and output against time |
| `quit` | Exit the simulator |

---

## 5. Static Behaviour and Switching Threshold

Static analysis evaluates the steady-state characteristics of the inverter. Parameters of interest are the switching threshold, output HIGH and LOW voltages, voltage gain, noise margins and transistor sizing. This day focuses on the switching threshold and the effect of sizing.

### Switching Threshold

The switching threshold <i>V</i><sub>M</sub> is the input voltage at which input and output are equal:

<p align="center"><i>V</i><sub>in</sub> = <i>V</i><sub>out</sub> = <i>V</i><sub>M</sub></p>

**Graphical determination**

1. Obtain the VTC.
2. Draw the diagonal <i>V</i><sub>out</sub> = <i>V</i><sub>in</sub>.
3. Find the intersection of the diagonal with the VTC.
4. The input voltage at the intersection is <i>V</i><sub>M</sub>.

For a symmetric inverter the target is the supply midpoint:

<p align="center"><i>V</i><sub>M</sub> = <i>V</i><sub>DD</sub>/2 &nbsp;&nbsp;&nbsp; (2.5 V supply: 1.25 V &nbsp;|&nbsp; 1.8 V supply: 0.9 V)</p>

A switching threshold near the midpoint supports balanced switching behaviour.

### Threshold Voltage vs Switching Threshold

| Parameter | Threshold voltage | Switching threshold |
|---|---|---|
| Symbol | <i>V</i><sub>T</sub> | <i>V</i><sub>M</sub> |
| Applies to | Individual MOSFET | CMOS inverter |
| Definition | Voltage associated with strong inversion | Voltage at which input equals output |
| Depends on | Device and process parameters | Relative strengths of NMOS and PMOS |
| Obtained from | Id–Vgs characteristics | Voltage transfer characteristic |

### Current at the Switching Threshold

Both transistors conduct, creating a direct path from V<sub>DD</sub> to ground. This produces short-circuit current during switching, and if the input is held at <i>V</i><sub>M</sub> the conduction continues as a DC current.

---

## 6. Analytical Derivation of Switching Threshold

At the switching threshold, <i>V</i><sub>in</sub> = <i>V</i><sub>out</sub> = <i>V</i><sub>M</sub>. Under DC conditions the load capacitor draws no current, so KCL at the output node gives:

<p align="center"><i>I</i><sub>DSp</sub> + <i>I</i><sub>DSn</sub> = 0 &nbsp;&nbsp;⇒&nbsp;&nbsp; |<i>I</i><sub>DSp</sub>| = <i>I</i><sub>DSn</sub></p>

### Step 1 – Drain Current Equation

From the velocity saturation model of Day 2, assuming velocity-limited operation and neglecting channel-length modulation:

<p align="center"><i>I</i><sub>D</sub> = μ<i>C</i><sub>ox</sub>(<i>W</i>/<i>L</i>) [ (<i>V</i><sub>GS</sub> − <i>V</i><sub>T</sub>)<i>V</i><sub>DSAT</sub> − <i>V</i><sub>DSAT</sub><sup>2</sup>/2 ]</p>

Gain factors:

<p align="center"><i>K</i><sub>n</sub> = μ<sub>n</sub><i>C</i><sub>ox</sub>(<i>W</i><sub>n</sub>/<i>L</i><sub>n</sub>) = <i>K</i>′<sub>n</sub>(<i>W</i><sub>n</sub>/<i>L</i><sub>n</sub>) &nbsp;&nbsp;&nbsp;&nbsp; <i>K</i><sub>p</sub> = μ<sub>p</sub><i>C</i><sub>ox</sub>(<i>W</i><sub>p</sub>/<i>L</i><sub>p</sub>) = <i>K</i>′<sub>p</sub>(<i>W</i><sub>p</sub>/<i>L</i><sub>p</sub>)</p>

### Step 2 – NMOS Current

With <i>V</i><sub>GSn</sub> = <i>V</i><sub>M</sub>:

<p align="center"><i>I</i><sub>DSn</sub> = <i>K</i><sub>n</sub> [ (<i>V</i><sub>M</sub> − <i>V</i><sub>Tn</sub>)<i>V</i><sub>DSATn</sub> − <i>V</i><sub>DSATn</sub><sup>2</sup>/2 ]</p>

<p align="center"><i>I</i><sub>DSn</sub> = <i>K</i><sub>n</sub><i>V</i><sub>DSATn</sub> [ <i>V</i><sub>M</sub> − <i>V</i><sub>Tn</sub> − <i>V</i><sub>DSATn</sub>/2 ]</p>

### Step 3 – PMOS Current

With <i>V</i><sub>SGp</sub> = <i>V</i><sub>DD</sub> − <i>V</i><sub>M</sub> and positive magnitudes for the PMOS threshold and saturation voltage:

<p align="center">|<i>I</i><sub>DSp</sub>| = <i>K</i><sub>p</sub> [ (<i>V</i><sub>DD</sub> − <i>V</i><sub>M</sub> − |<i>V</i><sub>Tp</sub>|)|<i>V</i><sub>DSATp</sub>| − |<i>V</i><sub>DSATp</sub>|<sup>2</sup>/2 ]</p>

<p align="center">|<i>I</i><sub>DSp</sub>| = <i>K</i><sub>p</sub>|<i>V</i><sub>DSATp</sub>| [ <i>V</i><sub>DD</sub> − <i>V</i><sub>M</sub> − |<i>V</i><sub>Tp</sub>| − |<i>V</i><sub>DSATp</sub>|/2 ]</p>

### Step 4 – Equate the Currents

<p align="center"><i>K</i><sub>n</sub><i>V</i><sub>DSATn</sub> [ <i>V</i><sub>M</sub> − <i>V</i><sub>Tn</sub> − <i>V</i><sub>DSATn</sub>/2 ] = <i>K</i><sub>p</sub>|<i>V</i><sub>DSATp</sub>| [ <i>V</i><sub>DD</sub> − <i>V</i><sub>M</sub> − |<i>V</i><sub>Tp</sub>| − |<i>V</i><sub>DSATp</sub>|/2 ]</p>

Define the relative drive strength:

<p align="center"><i>R</i> = (<i>K</i><sub>p</sub>|<i>V</i><sub>DSATp</sub>|) / (<i>K</i><sub>n</sub><i>V</i><sub>DSATn</sub>) = [ (<i>W</i><sub>p</sub>/<i>L</i><sub>p</sub>) <i>K</i>′<sub>p</sub> |<i>V</i><sub>DSATp</sub>| ] / [ (<i>W</i><sub>n</sub>/<i>L</i><sub>n</sub>) <i>K</i>′<sub>n</sub> <i>V</i><sub>DSATn</sub> ]</p>

### Step 5 – Solve for <i>V</i><sub>M</sub>

<p align="center"><i>V</i><sub>M</sub> − <i>V</i><sub>Tn</sub> − <i>V</i><sub>DSATn</sub>/2 = <i>R</i> [ <i>V</i><sub>DD</sub> − <i>V</i><sub>M</sub> − |<i>V</i><sub>Tp</sub>| − |<i>V</i><sub>DSATp</sub>|/2 ]</p>

<p align="center"><i>V</i><sub>M</sub>(1 + <i>R</i>) = <i>V</i><sub>Tn</sub> + <i>V</i><sub>DSATn</sub>/2 + <i>R</i> [ <i>V</i><sub>DD</sub> − |<i>V</i><sub>Tp</sub>| − |<i>V</i><sub>DSATp</sub>|/2 ]</p>

<p align="center"><b><i>V</i><sub>M</sub> = [ <i>V</i><sub>Tn</sub> + <i>V</i><sub>DSATn</sub>/2 + <i>R</i>(<i>V</i><sub>DD</sub> − |<i>V</i><sub>Tp</sub>| − |<i>V</i><sub>DSATp</sub>|/2) ] / (1 + <i>R</i>)</b></p>

When <i>V</i><sub>DD</sub> is much larger than the threshold and saturation-voltage terms, these offsets can be neglected:

<p align="center"><i>V</i><sub>M</sub> ≈ (<i>R</i> × <i>V</i><sub>DD</sub>) / (1 + <i>R</i>)</p>

### Condition for a Symmetric Inverter

With balanced drive strength and matched offsets (<i>V</i><sub>Tn</sub> = |<i>V</i><sub>Tp</sub>|, <i>V</i><sub>DSATn</sub> = |<i>V</i><sub>DSATp</sub>|), <i>R</i> = 1 and

<p align="center"><i>V</i><sub>M</sub> = <i>V</i><sub>DD</sub>/2</p>

### PMOS-to-NMOS Sizing Ratio

Rearranging the current balance for a desired <i>V</i><sub>M</sub>:

<p align="center">(<i>W</i><sub>p</sub>/<i>L</i><sub>p</sub>) / (<i>W</i><sub>n</sub>/<i>L</i><sub>n</sub>) = [ <i>K</i>′<sub>n</sub><i>V</i><sub>DSATn</sub>(<i>V</i><sub>M</sub> − <i>V</i><sub>Tn</sub> − <i>V</i><sub>DSATn</sub>/2) ] / [ <i>K</i>′<sub>p</sub>|<i>V</i><sub>DSATp</sub>|(<i>V</i><sub>DD</sub> − <i>V</i><sub>M</sub> − |<i>V</i><sub>Tp</sub>| − |<i>V</i><sub>DSATp</sub>|/2) ]</p>

For equal channel lengths the left side reduces to <i>W</i><sub>p</sub>/<i>W</i><sub>n</sub>, which gives the PMOS width needed for a target switching threshold.

---

## 7. Effect of PMOS and NMOS Transistor Sizing

### Why Is the PMOS Made Wider?

Electron mobility exceeds hole mobility:

<p align="center">μ<sub>n</sub> &gt; μ<sub>p</sub> &nbsp;&nbsp;⇒&nbsp;&nbsp; <i>K</i><sub>n</sub> &gt; <i>K</i><sub>p</sub> &nbsp;&nbsp;(for equal dimensions)</p>

With equal dimensions this leads to:

- stronger NMOS pull-down and faster discharging,
- weaker PMOS pull-up and slower charging,
- unequal rise and fall delays,
- a switching threshold below the supply midpoint.

Widening the PMOS (with the NMOS width and both lengths unchanged) restores balance. A simple mobility-matching condition is

<p align="center">μ<sub>n</sub>(<i>W</i><sub>n</sub>/<i>L</i><sub>n</sub>) = μ<sub>p</sub>(<i>W</i><sub>p</sub>/<i>L</i><sub>p</sub>) &nbsp;&nbsp;⇒&nbsp;&nbsp; <i>W</i><sub>p</sub>/<i>W</i><sub>n</sub> ≈ μ<sub>n</sub>/μ<sub>p</sub> &nbsp;&nbsp;(equal lengths)</p>

The actual ratio depends on the technology, operating conditions and design goals.

### Case 1 – Equal Widths (2.5 V reference)

| Parameter | Value |
|---|---:|
| Supply voltage | 2.5 V |
| NMOS width / length | 0.375 µm / 0.25 µm |
| PMOS width / length | 0.375 µm / 0.25 µm |
| <i>W</i><sub>n</sub>/<i>L</i><sub>n</sub> = <i>W</i><sub>p</sub>/<i>L</i><sub>p</sub> | 1.5 |
| <i>W</i><sub>p</sub>/<i>W</i><sub>n</sub> | 1 |

### Case 2 – PMOS Width 2.5× the NMOS Width

<p align="center"><i>W</i><sub>p</sub> = 2.5 × 0.375 = 0.9375 µm &nbsp;&nbsp;&nbsp;&nbsp; <i>W</i><sub>p</sub>/<i>L</i><sub>p</sub> = 0.9375/0.25 = 3.75</p>

The NMOS aspect ratio stays at 1.5.

### Comparison of VTCs

<img width="1785" height="861" alt="Screenshot 2026-12-20 153749" src="https://github.com/user-attachments/assets/85e0d7e6-83d1-4f73-93f4-83c190815286" />


*Reference simulation from the VSD workshop (V<sub>DD</sub> = 2.5 V). X-axis: input voltage. Y-axis: output voltage.*

**Left graph – equal widths**

- The NMOS has the stronger drive because of higher electron mobility.
- The output starts falling at a lower input voltage, so the VTC shifts left.
- The switching threshold is approximately 0.98–0.99 V.

**Right graph – PMOS width increased to 0.9375 µm**

- The PMOS pull-up is stronger, so a higher input voltage is needed before the NMOS overcomes it.
- The VTC shifts right.
- The switching threshold rises to approximately 1.2 V.

| Parameter | Equal widths | Increased PMOS width |
|---|---:|---:|
| NMOS width | 0.375 µm | 0.375 µm |
| PMOS width | 0.375 µm | 0.9375 µm |
| NMOS <i>W</i>/<i>L</i> | 1.5 | 1.5 |
| PMOS <i>W</i>/<i>L</i> | 1.5 | 3.75 |
| <i>W</i><sub>p</sub>/<i>W</i><sub>n</sub> | 1 | 2.5 |
| Switching threshold | ≈ 0.98 V | ≈ 1.2 V |
| Supply midpoint | 1.25 V | 1.25 V |
| Difference from midpoint | 0.27 V | 0.05 V |

<p align="center">Δ<i>V</i><sub>M</sub> = 1.2 − 0.98 = 0.22 V</p>

Increasing the PMOS width moves the switching threshold toward the supply midpoint.

### Other Width Ratios (fixed channel lengths)

| Ratio | NMOS width | PMOS width | NMOS <i>W</i>/<i>L</i> | PMOS <i>W</i>/<i>L</i> |
|---|---:|---:|---:|---:|
| 1× | 0.375 µm | 0.375 µm | 1.5 | 1.5 |
| 2× | 0.375 µm | 0.750 µm | 1.5 | 3.0 |
| 2.5× | 0.375 µm | 0.9375 µm | 1.5 | 3.75 |
| 3× | 0.375 µm | 1.125 µm | 1.5 | 4.5 |
| 4× | 0.375 µm | 1.500 µm | 1.5 | 6.0 |
| 5× | 0.375 µm | 1.875 µm | 1.5 | 7.5 |

### Why Not Increase the PMOS Width Indefinitely?

- Larger transistor area.
- Higher gate and diffusion capacitance.
- Heavier loading on the previous logic stage.
- Higher dynamic power consumption.
- The switching threshold shifts too far toward V<sub>DD</sub>.

The ratio is chosen by balancing speed, power, area and switching symmetry.

---

## 8. Lab 1 – CMOS Inverter DC Analysis Using SKY130

**Objective:** obtain the VTC of a CMOS inverter with the SKY130 PDK and determine its approximate switching threshold.

| Parameter | Value |
|---|---:|
| Simulator | Ngspice 45.2 |
| Technology / corner | SKY130 / TT |
| Supply voltage | 1.8 V |
| Temperature | 27 °C |
| NMOS width | 0.36 µm |
| PMOS width | 0.84 µm |
| Channel length | 0.15 µm |
| Load capacitance | 50 fF |

### Aspect Ratios

<p align="center"><i>W</i><sub>n</sub>/<i>L</i><sub>n</sub> = 0.36/0.15 = 2.4 &nbsp;&nbsp;&nbsp; <i>W</i><sub>p</sub>/<i>L</i><sub>p</sub> = 0.84/0.15 = 5.6 &nbsp;&nbsp;&nbsp; <i>W</i><sub>p</sub>/<i>W</i><sub>n</sub> = 0.84/0.36 ≈ 2.33</p>

The PMOS is about 2.33× wider than the NMOS to balance pull-up and pull-down strength.

### SPICE Netlist

**Netlist:** [`spice/inverter_dc.spice`](spice/inverter_dc.spice)

```spice
* CMOS Inverter DC Analysis

.temp 27

* Including SKY130 Library
.lib "sky130_fd_pr/models/sky130.lib.spice" tt

* Netlist Description
XM1 out in vdd vdd sky130_fd_pr__pfet_01v8 w=0.84 l=0.15
XM2 out in 0 0 sky130_fd_pr__nfet_01v8 w=0.36 l=0.15

* Load Capacitance
Cload out 0 50fF

* Voltage Sources
Vdd vdd 0 1.8V
Vin in 0 1.8V

* Simulation Commands
.op
.dc Vin 0 1.8 0.01

.control
run
setplot dc1
display
plot out vs in
.endc

.end
```

**Run:** `ngspice spice/inverter_dc.spice` (the library path must match your SKY130 installation).

### DC Sweep

`.dc Vin 0 1.8 0.01` sweeps the input from 0 V to 1.8 V in 0.01 V steps:

<p align="center"><i>N</i> = (1.8 − 0)/0.01 + 1 = 181 points</p>

The output changes rapidly near the switching threshold, so the fine step gives better resolution of the transition region.

### Result

<img width="1783" height="957" alt="Screenshot 2026-12-20 153135" src="https://github.com/user-attachments/assets/b11b1a29-60df-4657-8a00-9fe2ab4c77c9" />


*X-axis: input voltage (0–1.8 V). Y-axis: output voltage (0–1.8 V). The red curve is the inverter output.*

- **LOW input:** NMOS is off and PMOS is on, so the output stays near 1.8 V.
- **Transition:** both transistors conduct and the output falls steeply between about 0.8 V and 1.0 V.
- **HIGH input:** NMOS is on and PMOS is off, so the output approaches 0 V.

| <i>V</i><sub>in</sub> | <i>V</i><sub>out</sub> |
|---|---:|
| 0 V | 1.8 V |
| 0.5 V | 1.8 V |
| 0.7 V | 1.77 V |
| 0.8 V | 1.60 V |
| 0.9 V | 0.63 V |
| 1.0 V | 0.09 V |
| 1.2 V | 0.01 V |
| 1.8 V | ≈ 0 V |

*Values are estimated from the waveform.*

### Extraction of the Switching Threshold

The switching threshold is where <i>V</i><sub>out</sub> = <i>V</i><sub>in</sub>.

```spice
setplot dc1
plot v(out) v(in) vs v(in)
```

For a numerical crossing:

```spice
let diffio = v(out)-v(in)
meas dc vm find v(in) when diffio=0 cross=1
```

<p align="center"><i>V</i><sub>M,ideal</sub> = 1.8/2 = 0.9 V &nbsp;&nbsp;&nbsp; <i>V</i><sub>M</sub> ≈ 0.88 V &nbsp;&nbsp;&nbsp; Δ<i>V</i><sub>M</sub> = 0.90 − 0.88 = 0.02 V = 20 mV</p>

**Observations**

- The inverter produces complementary logic levels.
- Output HIGH ≈ 1.8 V and output LOW ≈ 0 V.
- The steep transition indicates high voltage gain.
- <i>V</i><sub>M</sub> is close to half the supply, so the selected sizes give a fairly balanced characteristic.

### Reference vs SKY130 Results

| Parameter | Reference (lecture) | SKY130 |
|---|---:|---:|
| Supply voltage | 2.5 V | 1.8 V |
| NMOS width | 0.375 µm | 0.36 µm |
| PMOS width | 0.9375 µm | 0.84 µm |
| Channel length | 0.25 µm | 0.15 µm |
| NMOS <i>W</i>/<i>L</i> | 1.5 | 2.4 |
| PMOS <i>W</i>/<i>L</i> | 3.75 | 5.6 |
| <i>W</i><sub>p</sub>/<i>W</i><sub>n</sub> | 2.5 | 2.33 |
| Supply midpoint | 1.25 V | 0.90 V |
| Switching threshold | ≈ 1.2 V | ≈ 0.88 V |

The values differ because the two setups use different supply voltages, device dimensions, width ratios and technology models (threshold voltage, mobility, oxide capacitance, saturation velocity). Normalised to the supply they agree closely:

<p align="center">Reference: <i>V</i><sub>M</sub>/<i>V</i><sub>DD</sub> = 1.2/2.5 = 0.48 &nbsp;&nbsp;&nbsp; SKY130: <i>V</i><sub>M</sub>/<i>V</i><sub>DD</sub> = 0.88/1.8 ≈ 0.489</p>

---

## 9. Dynamic Behaviour of CMOS Inverter

Dynamic behaviour describes the response to a time-varying input. The output load capacitance needs a finite time to charge and discharge, so switching speed depends on the transistor drive strength and the load.

### Charging of the Load Capacitance

When the input goes HIGH to LOW, the PMOS turns on, the NMOS turns off, and current flows from V<sub>DD</sub> into the load. With a first-order RC model:

<p align="center"><i>V</i><sub>out</sub>(<i>t</i>) = <i>V</i><sub>DD</sub> [ 1 − e<sup>−<i>t</i>/(<i>R</i><sub>p</sub><i>C</i><sub>L</sub>)</sup> ] &nbsp;&nbsp;&nbsp;&nbsp; τ<sub>p</sub> = <i>R</i><sub>p</sub><i>C</i><sub>L</sub></p>

### Discharging of the Load Capacitance

When the input goes LOW to HIGH, the NMOS turns on, the PMOS turns off, and the load discharges through the NMOS:

<p align="center"><i>V</i><sub>out</sub>(<i>t</i>) = <i>V</i><sub>DD</sub> e<sup>−<i>t</i>/(<i>R</i><sub>n</sub><i>C</i><sub>L</sub>)</sup> &nbsp;&nbsp;&nbsp;&nbsp; τ<sub>n</sub> = <i>R</i><sub>n</sub><i>C</i><sub>L</sub></p>

### Effect of Load Capacitance

<p align="center"><i>Q</i> = <i>C</i><sub>L</sub><i>V</i><sub>DD</sub> &nbsp;&nbsp;&nbsp; <i>I</i> = <i>C</i><sub>L</sub>(d<i>V</i><sub>out</sub>/d<i>t</i>) &nbsp;&nbsp;&nbsp; <i>t</i> ≈ <i>C</i><sub>L</sub>Δ<i>V</i>/<i>I</i> &nbsp;&nbsp;(constant current)</p>

| Load capacitance | Charging time | Discharging time | Propagation delay |
|---|---|---|---|
| Lower | Decreases | Decreases | Decreases |
| Higher | Increases | Increases | Increases |

---

## 10. Lab 2 – CMOS Inverter Transient Analysis Using SKY130

**Objective:** analyse the time-domain switching of the inverter and observe the charging and discharging of the load capacitance.

Transistor dimensions, supply and load capacitance are unchanged. The DC input source is replaced with a periodic pulse source.

| Parameter | DC analysis | Transient analysis |
|---|---|---|
| Input source | DC voltage | Pulse voltage |
| Command | `.dc` | `.tran` |
| X-axis | Input voltage | Time |
| Y-axis | Output voltage | Input and output voltages |
| Purpose | Switching threshold | Switching speed |

### SPICE Netlist

**Netlist:** [`spice/inverter_tran.spice`](spice/inverter_tran.spice)

```spice
* CMOS Inverter Transient Analysis

.temp 27

* Including SKY130 Library
.lib "sky130_fd_pr/models/sky130.lib.spice" tt

* Netlist Description
XM1 out in vdd vdd sky130_fd_pr__pfet_01v8 w=0.84 l=0.15
XM2 out in 0 0 sky130_fd_pr__nfet_01v8 w=0.36 l=0.15

* Load Capacitance
Cload out 0 50fF

* Voltage Sources
Vdd vdd 0 1.8V

Vin in 0 PULSE(0V 1.8V 0 0.1ns 0.1ns 2ns 4ns)

* Simulation Commands
.tran 1n 10n

.control
run
plot v(out) v(in)
.endc

.end
```

**Run:** `ngspice spice/inverter_tran.spice`

### Input Pulse

General syntax: `PULSE(V1 V2 TD TR TF PW PER)`

| Parameter | Description | Value |
|---|---|---:|
| V1 | Initial voltage | 0 V |
| V2 | Pulsed voltage | 1.8 V |
| TD | Initial delay | 0 ns |
| TR | Rise time | 0.1 ns |
| TF | Fall time | 0.1 ns |
| PW | Pulse width | 2 ns |
| PER | Period | 4 ns |

<p align="center"><i>f</i> = 1/<i>T</i> = 1/(4 × 10<sup>−9</sup> s) = 250 MHz</p>

### Transient Command

`.tran 1n 10n`: the first value is the output time step and the second is the total duration (10 ns). Ngspice uses adaptive internal time steps during the analysis.

### Result

<img width="1823" height="967" alt="Screenshot 2026-12-20 153445" src="https://github.com/user-attachments/assets/f194f505-a3fc-470d-bacf-5a1d1cdd7817" />


*X-axis: time (ns). Y-axis: voltage. Blue: input. Red: output. V<sub>DD</sub> = 1.8 V.*

| Approx. interval | Input | Output | Operation |
|---|---|---|---|
| 0–2.1 ns | Rises to HIGH | Falls to LOW | Discharging |
| 2.1–4 ns | Falls to LOW | Rises to HIGH | Charging |
| 4–6.1 ns | Rises to HIGH | Falls to LOW | Discharging |
| 6.1–8 ns | Falls to LOW | Rises to HIGH | Charging |
| 8–10 ns | Rises to HIGH | Falls to LOW | Discharging |

**Why are the output edges curved?** The load capacitance prevents the output from changing instantly. The PMOS needs finite time to charge it and the NMOS needs finite time to discharge it, because the currents are limited by the transistors' effective resistance and drive strength. This gives curved transitions and a finite propagation delay.

**Observations**

- The output is complementary to the input and swings between about 0 V and 1.8 V.
- Transitions occur after a finite propagation delay.
- The rising output edge is slower than the falling edge.
- The 50 fF load strongly influences charging and discharging.

---

## 11. Rise Time, Fall Time and Propagation Delay

### Rise Time

Time for the output to rise from 10 % to 90 % of its final value. For V<sub>DD</sub> = 1.8 V the thresholds are 0.18 V and 1.62 V.

<p align="center"><i>t</i><sub>r</sub> = <i>t</i><sub>90%</sub> − <i>t</i><sub>10%</sub> ≈ 2.2<i>R</i><sub>p</sub><i>C</i><sub>L</sub></p>

### Fall Time

Time for the output to fall from 90 % to 10 % (1.62 V to 0.18 V).

<p align="center"><i>t</i><sub>f</sub> = <i>t</i><sub>10%</sub> − <i>t</i><sub>90%</sub> ≈ 2.2<i>R</i><sub>n</sub><i>C</i><sub>L</sub></p>

### Propagation Delay

Measured between the 50 % points of input and output. For V<sub>DD</sub> = 1.8 V, <i>V</i><sub>50%</sub> = 0.9 V.

<p align="center"><i>t</i><sub>pHL</sub> = <i>t</i><sub>out,50% falling</sub> − <i>t</i><sub>in,50% rising</sub> ≈ 0.69<i>R</i><sub>n</sub><i>C</i><sub>L</sub></p>

<p align="center"><i>t</i><sub>pLH</sub> = <i>t</i><sub>out,50% rising</sub> − <i>t</i><sub>in,50% falling</sub> ≈ 0.69<i>R</i><sub>p</sub><i>C</i><sub>L</sub></p>

<p align="center"><i>t</i><sub>p</sub> = (<i>t</i><sub>pHL</sub> + <i>t</i><sub>pLH</sub>)/2</p>

### Delay Estimated from the SKY130 Waveform

| Parameter | Input crossing | Output crossing | Delay |
|---|---:|---:|---:|
| High-to-low (<i>t</i><sub>pHL</sub>) | 4.05 ns | 4.34 ns | 0.29 ns |
| Low-to-high (<i>t</i><sub>pLH</sub>) | 6.15 ns | 6.49 ns | 0.34 ns |

<p align="center"><i>t</i><sub>p</sub> = (0.29 + 0.34)/2 = 0.315 ns ≈ 315 ps</p>

These are visual estimates from the transient waveform.

### Accurate Measurement in Ngspice

Use a finer time resolution:

```spice
.tran 1p 10n 0 1p
```

Then run:

```spice
* High-to-low propagation delay
meas tran tphl trig v(in) val=0.9 rise=2 targ v(out) val=0.9 fall=2

* Low-to-high propagation delay
meas tran tplh trig v(in) val=0.9 fall=2 targ v(out) val=0.9 rise=2

* Rise time
meas tran trise trig v(out) val=0.18 rise=2 targ v(out) val=1.62 rise=2

* Fall time
meas tran tfall trig v(out) val=1.62 fall=2 targ v(out) val=0.18 fall=2

* Average propagation delay
let tpavg = (tphl + tplh)/2
print tpavg
```

### Reference Simulation (Lecture, Equal Widths)

| Parameter | Value |
|---|---:|
| NMOS / PMOS width | 0.375 µm / 0.375 µm |
| Channel length | 0.25 µm |
| Width ratio | 1 |
| Supply voltage | 2.5 V |
| Switching threshold | ≈ 0.99 V |
| Rise delay | 148 ps |
| Fall delay | 71 ps |

<p align="center"><i>t</i><sub>p</sub> = (148 + 71)/2 = 109.5 ps &nbsp;&nbsp;&nbsp; Delay ratio = 148/71 ≈ 2.08</p>

**Why is the rise delay larger than the fall delay?** The PMOS charges the load and the NMOS discharges it. For equal dimensions the PMOS has a higher effective resistance because of lower hole mobility, so charging takes longer. Widening the PMOS lowers its resistance and balances the two delays.

These reference values belong to the 2.5 V lecture configuration. The SKY130 simulation uses different dimensions, models and loading.

---

## 12. Results and Conclusion

### Summary of SKY130 Results

| Parameter | Result |
|---|---:|
| Supply voltage | 1.8 V |
| NMOS width | 0.36 µm |
| PMOS width | 0.84 µm |
| Channel length | 0.15 µm |
| NMOS <i>W</i>/<i>L</i> | 2.4 |
| PMOS <i>W</i>/<i>L</i> | 5.6 |
| <i>W</i><sub>p</sub>/<i>W</i><sub>n</sub> | 2.33 |
| Load capacitance | 50 fF |
| DC sweep points | 181 |
| Output HIGH / LOW | ≈ 1.8 V / ≈ 0 V |
| Supply midpoint | 0.9 V |
| Estimated switching threshold | ≈ 0.88 V |
| Input pulse period / frequency | 4 ns / 250 MHz |
| Transient duration | 10 ns |
| Estimated <i>t</i><sub>pHL</sub> | ≈ 290 ps |
| Estimated <i>t</i><sub>pLH</sub> | ≈ 340 ps |
| Estimated average <i>t</i><sub>p</sub> | ≈ 315 ps |

### Key Learnings

- NMOS and PMOS transistors as voltage-controlled switches.
- Charging and discharging behaviour of a CMOS inverter.
- Construction of the VTC and its five operating regions.
- Analytical expression for the switching threshold.
- PMOS-to-NMOS sizing relationship and its effect on <i>V</i><sub>M</sub>.
- DC and transient simulation with the SKY130 PDK.
- Rise time, fall time and propagation delay.
- Relationship between transistor sizing, load capacitance and switching speed.

### Conclusion

The static and dynamic characteristics of a CMOS inverter were analysed using Ngspice and the SKY130 PDK. The DC simulation verified voltage inversion and gave a switching threshold of about 0.88 V for a 1.8 V supply. The sizing study showed that widening the PMOS strengthens the pull-up and shifts the VTC toward higher input voltages. The transient simulation confirmed complementary switching and showed how load capacitance and drive strength set the propagation delay. Appropriate transistor sizing is therefore essential for balanced switching and efficient CMOS circuit performance.

---

## References

1. VSD – CMOS Circuit Design and SPICE Simulations using SKY130
2. SkyWater SKY130 Process Design Kit
3. Ngspice Circuit Simulator
