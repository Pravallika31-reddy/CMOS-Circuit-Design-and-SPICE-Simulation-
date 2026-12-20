# Day 02 – Velocity Saturation and NMOS Device Characteristics

**Course:** VSD – CMOS Circuit Design and SPICE Simulations using SKY130

**Tools:** Ngspice 45.2 · SkyWater SKY130 PDK · TT corner · 27 °C

---

## Table of Contents

1. [Objective](#1-objective)
2. [NMOS Drain Current Characteristics](#2-nmos-drain-current-characteristics)
3. [Long-Channel vs Short-Channel MOSFETs](#3-long-channel-vs-short-channel-mosfets)
4. [Velocity Saturation](#4-velocity-saturation)
5. [Drain Current Derivation with Velocity Saturation](#5-drain-current-derivation-with-velocity-saturation)
6. [Unified Drain Current Model](#6-unified-drain-current-model)
7. [SPICE Setup and Technology Files](#7-spice-setup-and-technology-files)
8. [Lab 1 – Long-Channel Id–Vds](#8-lab-1--long-channel-nmos-idvds)
9. [Lab 2 – Short-Channel Id–Vds](#9-lab-2--short-channel-nmos-idvds)
10. [Lab 3 – Id–Vgs Transfer Characteristic](#10-lab-3--nmos-idvgs)
11. [Threshold Voltage Estimation and Results](#11-threshold-voltage-estimation-and-results)
12. [Conclusion](#12-conclusion)
13. [References](#references)

---

## 1. Objective

Study the electrical characteristics of long-channel and short-channel MOSFETs and analyse how velocity saturation affects drain current. The theory is verified with DC sweep simulations in Ngspice using the SKY130 PDK.

**Topics covered**

- NMOS drain current characteristics
- Long-channel vs short-channel comparison
- Velocity saturation at low and high electric fields
- Drain current derivation including velocity saturation
- Unified MOSFET drain current model
- Effect of technology scaling
- SKY130 NMOS simulation in Ngspice
- Threshold voltage estimation

---

## 2. NMOS Drain Current Characteristics

An NMOS transistor is a voltage-controlled device. A sufficiently positive gate voltage attracts electrons to the silicon–oxide interface, forming a conducting channel between source and drain. The drain current depends on the terminal voltages, device dimensions and process parameters.

### Key Parameters

| Symbol | Description |
|---|---|
| <i>I</i><sub>D</sub> | Drain current |
| <i>V</i><sub>GS</sub> | Gate-to-source voltage |
| <i>V</i><sub>DS</sub> | Drain-to-source voltage |
| <i>V</i><sub>T</sub> | Threshold voltage |
| <i>V</i><sub>GT</sub> | Gate overdrive voltage |
| <i>W</i>, <i>L</i> | Channel width, channel length |
| <i>W</i>/<i>L</i> | Aspect ratio |
| μ<sub>n</sub> | Electron mobility |
| <i>C</i><sub>ox</sub> | Oxide capacitance per unit area |
| λ | Channel-length modulation parameter |

<p align="center"><i>V</i><sub>GT</sub> = <i>V</i><sub>GS</sub> − <i>V</i><sub>T</sub></p>

<p align="center"><i>K</i>′<sub>n</sub> = μ<sub>n</sub><i>C</i><sub>ox</sub> &nbsp;&nbsp;&nbsp;&nbsp; <i>K</i><sub>n</sub> = μ<sub>n</sub><i>C</i><sub>ox</sub>(<i>W</i>/<i>L</i>)</p>

*Example:* for <i>V</i><sub>GS</sub> = 1.5 V and <i>V</i><sub>T</sub> = 0.5 V, <i>V</i><sub>GT</sub> = 1 V.

### Terminals

| Terminal | Role |
|---|---|
| Gate | Controls channel formation |
| Drain | Collects the drain current |
| Source | Supplies electrons |
| Bulk | Body connection |

### Operating Regions

**Cutoff** (<i>V</i><sub>GS</sub> &lt; <i>V</i><sub>T</sub>): no strong-inversion channel, so <i>I</i><sub>D</sub> ≈ 0.

**Linear (resistive)** (<i>V</i><sub>DS</sub> &lt; <i>V</i><sub>GS</sub> − <i>V</i><sub>T</sub>):

<p align="center"><i>I</i><sub>D</sub> = μ<sub>n</sub><i>C</i><sub>ox</sub>(<i>W</i>/<i>L</i>) [ (<i>V</i><sub>GS</sub> − <i>V</i><sub>T</sub>)<i>V</i><sub>DS</sub> − <i>V</i><sub>DS</sub><sup>2</sup>/2 ]</p>

For small <i>V</i><sub>DS</sub>:

<p align="center"><i>I</i><sub>D</sub> ≈ <i>K</i><sub>n</sub>(<i>V</i><sub>GS</sub> − <i>V</i><sub>T</sub>)<i>V</i><sub>DS</sub> &nbsp;&nbsp;&nbsp;&nbsp; <i>R</i><sub>ON</sub> ≈ 1 / [<i>K</i><sub>n</sub>(<i>V</i><sub>GS</sub> − <i>V</i><sub>T</sub>)]</p>

Increasing <i>V</i><sub>GS</sub> lowers the channel resistance, so the device acts as a voltage-controlled resistor.

**Saturation** (<i>V</i><sub>DS</sub> ≥ <i>V</i><sub>GS</sub> − <i>V</i><sub>T</sub>): the inversion charge at the drain end falls to zero (pinch-off).

<p align="center"><i>I</i><sub>D</sub> = (1/2) μ<sub>n</sub><i>C</i><sub>ox</sub>(<i>W</i>/<i>L</i>)(<i>V</i><sub>GS</sub> − <i>V</i><sub>T</sub>)<sup>2</sup></p>

**Channel-length modulation:** beyond pinch-off the pinch-off point moves toward the source, so <i>L</i><sub>eff</sub> = <i>L</i> − Δ<i>L</i> and the current rises slightly:

<p align="center"><i>I</i><sub>D</sub> = (<i>K</i>′<sub>n</sub>/2)(<i>W</i>/<i>L</i>)(<i>V</i><sub>GS</sub> − <i>V</i><sub>T</sub>)<sup>2</sup>(1 + λ<i>V</i><sub>DS</sub>)</p>

The small upward slope in the saturation region of the output characteristic reflects finite output conductance.

---

## 3. Long-Channel vs Short-Channel MOSFETs

Two NMOS devices with the same aspect ratio are compared to isolate the effect of channel length.

| Parameter | Long channel | Short channel |
|---|---|---|
| Width | 1.8 µm | 0.375 µm |
| Length | 1.2 µm | 0.25 µm |
| <i>W</i>/<i>L</i> | 1.5 | 1.5 |
| Maximum <i>I</i><sub>D</sub> | ≈ 410 µA | ≈ 205 µA |

Despite identical <i>W</i>/<i>L</i>, the drain current characteristics differ significantly.

<img width="1282" height="688" alt="Screenshot 2026-12-19 105201" src="https://github.com/user-attachments/assets/d9d6e409-8f46-4871-b457-40fcaa7e2988" />


*Reference waveforms from the VSD workshop. V<sub>DS</sub> is swept from 0 V to 2.5 V for several V<sub>GS</sub> values. Left: long channel (scale to 450 µA). Right: short channel (scale to 250 µA).*

### Drain Current at <i>V</i><sub>DS</sub> = 2.5 V

| <i>V</i><sub>GS</sub> | Long channel | Increase | Short channel | Increase |
|---|---|---|---|---|
| 1.0 V | 50 µA | — | 45 µA | — |
| 1.5 V | 145 µA | 95 µA | 100 µA | 55 µA |
| 2.0 V | 270 µA | 125 µA | 155 µA | 55 µA |
| 2.5 V | 410 µA | 140 µA | 205 µA | 50 µA |

- **Long channel:** the spacing between curves grows with <i>V</i><sub>GS</sub>, consistent with <i>I</i><sub>D</sub> ∝ (<i>V</i><sub>GS</sub> − <i>V</i><sub>T</sub>)<sup>2</sup>.
- **Short channel:** the spacing becomes nearly uniform, consistent with <i>I</i><sub>D</sub> ∝ (<i>V</i><sub>GS</sub> − <i>V</i><sub>T</sub>).

<p align="center">Current reduction = [(410 − 205) / 410] × 100 = 50 %</p>

This difference is associated with high-field effects, chiefly velocity saturation, which limit the validity of the square-law model.

---

## 4. Velocity Saturation

Velocity saturation occurs when the carrier drift velocity approaches a maximum value as the electric field increases.

<p align="center"><i>E</i><sub>avg</sub> = <i>V</i><sub>DS</sub> / <i>L</i></p>

At a fixed drain voltage, a shorter channel produces a higher average field. For <i>V</i><sub>DS</sub> = 2.5 V:

| Parameter | Long channel | Short channel |
|---|---|---|
| Length | 1.2 µm | 0.25 µm |
| <i>V</i><sub>DS</sub> | 2.5 V | 2.5 V |
| <i>E</i><sub>avg</sub> | 2.08 V/µm | 10 V/µm |

The short-channel device sees about 4.8× the average field. (The actual field varies along the channel.)

**Low field:** velocity is proportional to field, <i>v</i><sub>n</sub> = μ<sub>n</sub><i>E</i>. The slope of the velocity–field curve is the mobility.

**High field:** increased lattice scattering makes the velocity approach <i>v</i><sub>sat</sub>, and further increases in field produce little increase in velocity.

### Simplified Piecewise Model

<p align="center"><i>v</i><sub>n</sub> = μ<sub>n</sub><i>E</i> / [1 + (<i>E</i>/<i>E</i><sub>c</sub>)] &nbsp;&nbsp; for <i>E</i> ≤ <i>E</i><sub>c</sub></p>

<p align="center"><i>v</i><sub>n</sub> = <i>v</i><sub>sat</sub> &nbsp;&nbsp; for <i>E</i> &gt; <i>E</i><sub>c</sub></p>

| Parameter | Value (lecture model) |
|---|---|
| Critical field <i>E</i><sub>c</sub> | 1.5 V/µm |
| Saturation velocity <i>v</i><sub>sat</sub> | 10<sup>5</sup> m/s |

**Critical field.** At <i>E</i> = <i>E</i><sub>c</sub> the two branches meet:

<p align="center"><i>v</i><sub>sat</sub> = μ<sub>n</sub><i>E</i><sub>c</sub> / [1 + (<i>E</i><sub>c</sub>/<i>E</i><sub>c</sub>)] = μ<sub>n</sub><i>E</i><sub>c</sub> / 2</p>

<p align="center"><i>E</i><sub>c</sub> = 2<i>v</i><sub>sat</sub> / μ<sub>n</sub></p>

**Why does current still rise with <i>V</i><sub>GS</sub> after velocity saturation?** Drain current depends on both the mobile charge in the channel and the carrier velocity. Once velocity is capped, a larger <i>V</i><sub>GS</sub> still increases the channel charge, so <i>I</i><sub>D</sub> keeps increasing, but only linearly with <i>V</i><sub>GS</sub>.

---

## 5. Drain Current Derivation with Velocity Saturation

**Inversion charge** at position <i>x</i> along the channel:

<p align="center"><i>Q</i><sub>i</sub>(<i>x</i>) = −<i>C</i><sub>ox</sub> [ <i>V</i><sub>GT</sub> − <i>V</i>(<i>x</i>) ]</p>

**Drift velocity** with the field-dependent model, using <i>E</i> = d<i>V</i>/d<i>x</i>:

<p align="center"><i>v</i><sub>n</sub>(<i>x</i>) = μ<sub>n</sub>(d<i>V</i>/d<i>x</i>) / [ 1 + (1/<i>E</i><sub>c</sub>)(d<i>V</i>/d<i>x</i>) ]</p>

**Drain current** (constant along the channel in steady state):

<p align="center"><i>I</i><sub>D</sub> = −<i>W</i> <i>Q</i><sub>i</sub>(<i>x</i>) <i>v</i><sub>n</sub>(<i>x</i>)</p>

<p align="center"><i>I</i><sub>D</sub> = [ <i>W</i>μ<sub>n</sub><i>C</i><sub>ox</sub>(<i>V</i><sub>GT</sub> − <i>V</i>)(d<i>V</i>/d<i>x</i>) ] / [ 1 + (1/<i>E</i><sub>c</sub>)(d<i>V</i>/d<i>x</i>) ]</p>

Rearranging:

<p align="center"><i>I</i><sub>D</sub> d<i>x</i> + (<i>I</i><sub>D</sub>/<i>E</i><sub>c</sub>) d<i>V</i> = <i>W</i>μ<sub>n</sub><i>C</i><sub>ox</sub>(<i>V</i><sub>GT</sub> − <i>V</i>) d<i>V</i></p>

**Boundary conditions:** <i>V</i>(0) = 0 at the source and <i>V</i>(<i>L</i>) = <i>V</i><sub>DS</sub> at the drain. Integrating:

<p align="center"><i>I</i><sub>D</sub> ∫<sub>0</sub><sup><i>L</i></sup> d<i>x</i> + (<i>I</i><sub>D</sub>/<i>E</i><sub>c</sub>) ∫<sub>0</sub><sup><i>V</i><sub>DS</sub></sup> d<i>V</i> = <i>W</i>μ<sub>n</sub><i>C</i><sub>ox</sub> ∫<sub>0</sub><sup><i>V</i><sub>DS</sub></sup> (<i>V</i><sub>GT</sub> − <i>V</i>) d<i>V</i></p>

<p align="center"><i>I</i><sub>D</sub> [ <i>L</i> + <i>V</i><sub>DS</sub>/<i>E</i><sub>c</sub> ] = <i>W</i>μ<sub>n</sub><i>C</i><sub>ox</sub> [ <i>V</i><sub>GT</sub><i>V</i><sub>DS</sub> − <i>V</i><sub>DS</sub><sup>2</sup>/2 ]</p>

Dividing by <i>L</i>:

<p align="center"><b><i>I</i><sub>D</sub> = [ μ<sub>n</sub><i>C</i><sub>ox</sub>(<i>W</i>/<i>L</i>) / (1 + <i>V</i><sub>DS</sub>/(<i>E</i><sub>c</sub><i>L</i>)) ] × [ <i>V</i><sub>GT</sub><i>V</i><sub>DS</sub> − <i>V</i><sub>DS</sub><sup>2</sup>/2 ]</b></p>

This applies while the first branch of the velocity model holds along the channel.

**Role of the extra denominator** 1 + <i>V</i><sub>DS</sub>/(<i>E</i><sub>c</sub><i>L</i>): at low fields it approaches 1 and the conventional equation is recovered. For a shorter channel at fixed <i>V</i><sub>DS</sub> it grows, reducing the predicted current.

**Strong velocity saturation.** Using the source-end inversion charge:

<p align="center"><i>I</i><sub>D</sub> ≈ <i>W</i> <i>C</i><sub>ox</sub>(<i>V</i><sub>GS</sub> − <i>V</i><sub>T</sub>) <i>v</i><sub>sat</sub></p>

The current becomes approximately linear in gate overdrive.

---

## 6. Unified Drain Current Model

A single expression covers all operating regions by selecting the limiting voltage.

| Long-channel | Short-channel |
|---|---|
| Cutoff | Cutoff |
| Resistive | Resistive |
| — | Velocity saturation |
| Saturation | Saturation |

The ~250 nm boundary discussed in the lecture is an approximate guideline; actual behaviour depends on technology, geometry and bias.

<p align="center"><i>I</i><sub>D</sub> = 0 &nbsp;&nbsp; for <i>V</i><sub>GT</sub> ≤ 0</p>

<p align="center"><i>I</i><sub>D</sub> = <i>K</i><sub>n</sub> [ <i>V</i><sub>GT</sub><i>V</i><sub>min</sub> − <i>V</i><sub>min</sub><sup>2</sup>/2 ] (1 + λ<i>V</i><sub>DS</sub>)</p>

<p align="center"><i>V</i><sub>min</sub> = min(<i>V</i><sub>GT</sub>, <i>V</i><sub>DS</sub>, <i>V</i><sub>DSAT</sub>)</p>

Here <i>V</i><sub>DSAT</sub> is the velocity-saturation limiting voltage in the simplified lecture model.

| Region | Condition | Behaviour |
|---|---|---|
| Cutoff | <i>V</i><sub>GT</sub> ≤ 0 | Transistor off |
| Resistive | <i>V</i><sub>min</sub> = <i>V</i><sub>DS</sub> | Continuous channel |
| Velocity saturation | <i>V</i><sub>min</sub> = <i>V</i><sub>DSAT</sub> | Carrier velocity saturates |
| Saturation | <i>V</i><sub>min</sub> = <i>V</i><sub>GT</sub> | Channel pinch-off |

**Case 1 – Resistive** (<i>V</i><sub>min</sub> = <i>V</i><sub>DS</sub>):

<p align="center"><i>I</i><sub>D</sub> = <i>K</i><sub>n</sub> [ <i>V</i><sub>GT</sub><i>V</i><sub>DS</sub> − <i>V</i><sub>DS</sub><sup>2</sup>/2 ] (1 + λ<i>V</i><sub>DS</sub>)</p>

**Case 2 – Velocity saturation** (<i>V</i><sub>min</sub> = <i>V</i><sub>DSAT</sub>):

<p align="center"><i>I</i><sub>D</sub> = μ<sub>n</sub><i>C</i><sub>ox</sub>(<i>W</i>/<i>L</i>) <i>V</i><sub>DSAT</sub> [ <i>V</i><sub>GS</sub> − <i>V</i><sub>T</sub> − <i>V</i><sub>DSAT</sub>/2 ] (1 + λ<i>V</i><sub>DS</sub>)</p>

For fixed <i>V</i><sub>DSAT</sub> and <i>V</i><sub>DS</sub>, the current varies linearly with <i>V</i><sub>GS</sub>.

**Case 3 – Conventional saturation** (<i>V</i><sub>min</sub> = <i>V</i><sub>GT</sub>):

<p align="center"><i>I</i><sub>D</sub> = (<i>K</i><sub>n</sub>/2)(<i>V</i><sub>GS</sub> − <i>V</i><sub>T</sub>)<sup>2</sup>(1 + λ<i>V</i><sub>DS</sub>)</p>

### Numerical Example (<i>V</i><sub>T</sub> = 0.5 V)

| <i>V</i><sub>GS</sub> | <i>V</i><sub>GT</sub> | <i>V</i><sub>DS</sub> | <i>V</i><sub>DSAT</sub> | Region |
|---|---|---|---|---|
| 0.3 V | −0.2 V | 1 V | 1.5 V | Cutoff |
| 2 V | 1.5 V | 0.5 V | 1 V | Resistive |
| 2 V | 1.5 V | 2 V | 1 V | Velocity saturation |
| 1 V | 0.5 V | 2 V | 1 V | Conventional saturation |

### Effect of Technology Scaling

The conventional model gives <i>I</i><sub>D</sub> ∝ <i>W</i>/<i>L</i>, suggesting that shortening <i>L</i> always increases current. Shorter channels, however, also raise the electric field and bring in high-field effects:

| Effect | Impact |
|---|---|
| Velocity saturation | Limits carrier drift velocity |
| Mobility degradation | Reduces effective mobility |
| Series resistance | Reduces the effective channel voltage |
| Narrow-width effects | Alter the effective conducting width |
| Threshold voltage variation | Changes gate overdrive |

Equal <i>W</i>/<i>L</i> therefore does not guarantee equal drain current across different device dimensions.

---

## 7. SPICE Setup and Technology Files

A **netlist** describes connections, device dimensions, sources and simulation commands. A **technology file** contains the device models and physical parameters.

| Parameter | Description |
|---|---|
| `TOX` | Gate oxide thickness |
| `VTH0` | Zero-bias threshold voltage |
| `U0` | Low-field mobility |
| `VSAT` | Carrier saturation velocity |
| `GAMMA` | Body-effect coefficient (in applicable models) |

### Reference Netlist (lecture, TSMC 0.25 µm)

```spice
* MOSFET Model Description
M1 vdd n1 0 0 nmos W=1.8u L=1.2u
R1 in n1 55
Vdd vdd 0 2.5
Vin in 0 2.5

.LIB "tsmc_025um_model.mod" CMOS_MODELS
.op
.dc Vin 0 2.5 0.1 Vdd 0 2.5 2.5
.end
```

This sweep has 26 gate-voltage values and 2 drain-voltage values: 26 × 2 = 52 DC points.

### Simulation Environment (SKY130 labs)

| Parameter | Specification |
|---|---|
| Simulator | Ngspice 45.2 |
| Technology | SKY130 |
| Device | `sky130_fd_pr__nfet_01v8` |
| Corner | TT |
| Supply | 1.8 V |
| Temperature | 27 °C |
| Series gate resistance | 55 Ω |
| Analysis | DC sweep |

```spice
.lib "sky130_fd_pr/models/sky130.lib.spice" tt
```

The `tt` corner selects typical NMOS and typical PMOS. The library path must match your SKY130 installation.

### Ngspice Commands

| Command | Description |
|---|---|
| `source <file>` | Load a netlist |
| `run` | Execute the simulation |
| `setplot` | List available datasets |
| `setplot dc1` | Select the first DC sweep dataset |
| `display` | List available vectors |
| `plot -vdd#branch` | Plot drain current as a positive quantity |
| `print -vdd#branch` | Print numerical values |
| `quit` | Exit Ngspice |

| Dataset | Description |
|---|---|
| `const` | Built-in constants |
| `op1` | Operating point |
| `dc1`, `dc2` | DC sweeps |

| Vector | Description |
|---|---|
| `in` | Input voltage |
| `n1` | Gate voltage |
| `vdd` | Drain voltage |
| `v-sweep` | Swept voltage |
| `vdd#branch` | Supply (drain) current |
| `vin#branch` | Input source current |

**Why `-vdd#branch`?** Ngspice counts a source current as positive when it flows into the source's positive terminal. The supply delivers current to the transistor, so the reported value is negative. The minus sign displays the drain current as positive.

---

## 8. Lab 1 – Long-Channel NMOS Id–Vds

**Objective:** observe how drain current varies with <i>V</i><sub>DS</sub> for several <i>V</i><sub>GS</sub> values in a long-channel NMOS.

| Parameter | Value |
|---|---|
| Width | 5 µm |
| Length | 2 µm |
| <i>W</i>/<i>L</i> | 2.5 |
| Supply | 1.8 V |
| Gate resistance | 55 Ω |

**Netlist:** [`spice/long_id_vds.spice`](spice/long_id_vds.spice)

```spice
* Long Channel NMOS Characteristics
.temp 27

* Including SKY130 Library
.lib "sky130_fd_pr/models/sky130.lib.spice" tt

* Netlist Description
XM1 vdd n1 0 0 sky130_fd_pr__nfet_01v8 w=5 l=2
R1 n1 in 55
Vdd vdd 0 1.8
Vin in 0 1.8

* Simulation Commands
.op
.dc Vdd 0 1.8 0.1 Vin 0 1.8 0.2

.control
run
setplot dc1
display
plot -vdd#branch
.endc
.end
```

**Run:** `ngspice spice/long_id_vds.spice`

| Terminal | Connection |
|---|---|
| Drain | `vdd` |
| Gate | `n1` |
| Source | Ground |
| Bulk | Ground |

### DC Sweep

`.dc Vdd 0 1.8 0.1 Vin 0 1.8 0.2` sweeps the drain voltage (inner loop) for each gate voltage (outer loop).

| Source | Start | Stop | Step | Points |
|---|---|---|---|---|
| `Vdd` | 0 V | 1.8 V | 0.1 V | 19 |
| `Vin` | 0 V | 1.8 V | 0.2 V | 10 |

Total data points: 19 × 10 = 190.

### Result

<img width="1673" height="981" alt="Screenshot 2026-12-18 231904" src="https://github.com/user-attachments/assets/a06bd1fe-12aa-4c5d-a5bc-71c918a2c9fe" />


*Each red curve corresponds to one gate voltage.*

**Observations**

- <i>I</i><sub>D</sub> ≈ 0 at <i>V</i><sub>DS</sub> = 0 even though a channel exists.
- Current rises rapidly in the resistive region, then flattens toward saturation.
- At the highest <i>V</i><sub>GS</sub>, <i>I</i><sub>D</sub> ≈ 300 µA at <i>V</i><sub>DS</sub> = 0.6 V and ≈ 380 µA at 1.8 V.
- Spacing between the upper curves increases with <i>V</i><sub>GS</sub>.
- A small positive slope remains in saturation.
- Maximum drain current: ≈ 380 µA.

---

## 9. Lab 2 – Short-Channel NMOS Id–Vds

**Objective:** investigate how reducing device dimensions affects drain current.

| Parameter | Long channel | Short channel |
|---|---|---|
| Width | 5 µm | 0.39 µm |
| Length | 2 µm | 0.15 µm |
| <i>W</i>/<i>L</i> | 2.5 | 2.6 |
| Supply | 1.8 V | 1.8 V |
| Gate resistance | 55 Ω | 55 Ω |

Similar aspect ratios are kept so that <i>W</i>/<i>L</i> differences do not dominate the comparison. Supply, corner and sweep conditions are unchanged.

**Netlist:** [`spice/short_id_vds.spice`](spice/short_id_vds.spice)

```spice
* Short Channel NMOS Characteristics
.temp 27

* Including SKY130 Library
.lib "sky130_fd_pr/models/sky130.lib.spice" tt

* Netlist Description
XM1 vdd n1 0 0 sky130_fd_pr__nfet_01v8 w=0.39 l=0.15
R1 n1 in 55
Vdd vdd 0 1.8
Vin in 0 1.8

* Simulation Commands
.op
.dc Vdd 0 1.8 0.1 Vin 0 1.8 0.2

.control
run
setplot dc1
display
plot -vdd#branch
.endc
.end
```

**Run:** `ngspice spice/short_id_vds.spice`

### Result

<img width="1118" height="987" alt="Screenshot 2026-12-20 090351" src="https://github.com/user-attachments/assets/3b6f9eca-a087-4721-8bcf-973c3eb9a00c" />


**Observations**

- At the highest <i>V</i><sub>GS</sub>, <i>I</i><sub>D</sub> ≈ 160 µA at <i>V</i><sub>DS</sub> = 0.5 V and ≈ 198 µA at 1.8 V.
- The upper curves are separated by roughly 40 µA, nearly uniform near the right edge, consistent with velocity saturation.
- The saturation-region slope is more pronounced than in the long-channel device.
- The run produces 190 DC points plus one operating point.
- Only a few curves are visible because the low-<i>V</i><sub>GS</sub> curves sit near cutoff and overlap along the horizontal axis.

### Comparison

| Parameter | Long-channel | Short-channel |
|---|---|---|
| Width | 5 µm | 0.39 µm |
| Length | 2 µm | 0.15 µm |
| <i>W</i>/<i>L</i> | 2.5 | 2.6 |
| Maximum <i>I</i><sub>D</sub> | ≈ 380 µA | ≈ 198 µA |
| Curve spacing | Increasing | Nearly uniform at high <i>V</i><sub>GS</sub> |
| Velocity saturation influence | Lower | Higher |

<p align="center">Reduction = [(380 − 198) / 380] × 100 ≈ 47.89 %</p>

The short-channel device has a slightly higher <i>W</i>/<i>L</i> yet delivers about 47.89 % less current. The gap is driven mainly by velocity saturation, together with mobility degradation and other geometry-dependent effects.

---

## 10. Lab 3 – NMOS Id–Vgs

**Objective:** observe the variation of drain current with gate voltage at a fixed drain voltage.

The drain is held at 1.8 V and only the gate is swept:

```spice
.dc Vin 0 1.8 0.1
```

| Parameter | Id–Vds (output) | Id–Vgs (transfer) |
|---|---|---|
| Swept voltage | Drain | Gate |
| Drain voltage | Variable | Fixed at 1.8 V |
| Gate voltage | Stepped | Swept |
| Curves | Multiple | Single |

| Device parameter | Value |
|---|---|
| Width / Length | 0.39 µm / 0.15 µm |
| <i>W</i>/<i>L</i> | 2.6 |
| <i>V</i><sub>DS</sub> | 1.8 V (fixed) |
| <i>V</i><sub>GS</sub> sweep | 0–1.8 V, 0.1 V step |

**Netlist:** [`spice/short_id_vgs.spice`](spice/short_id_vgs.spice)

```spice
* NMOS Id vs Vgs Characteristics
.temp 27

* Including SKY130 Library
.lib "sky130_fd_pr/models/sky130.lib.spice" tt

* Netlist Description
XM1 vdd n1 0 0 sky130_fd_pr__nfet_01v8 w=0.39 l=0.15
R1 n1 in 55
Vdd vdd 0 1.8
Vin in 0 1.8

* Simulation Commands
.op
.dc Vin 0 1.8 0.1

.control
run
setplot dc1
display
plot -vdd#branch
.endc
.end
```

**Run:** `ngspice spice/short_id_vgs.spice`

Data points: <i>N</i> = 1.8/0.1 + 1 = 19.

### Result

<img width="1760" height="1000" alt="Screenshot 2026-12-20 090805" src="https://github.com/user-attachments/assets/16327822-6421-4ff7-94d7-4ae3734f6a36" />


*X-axis: V<sub>GS</sub> (0–1.8 V). Y-axis: I<sub>D</sub> (0–200 µA).*

- **Low <i>V</i><sub>GS</sub>:** the device is near cutoff and the current is negligible on this scale.
- **Turn-on:** the current begins to rise noticeably around 0.6–0.7 V.
- **High <i>V</i><sub>GS</sub>:** the current grows almost linearly. Going from 1.2 V to 1.4 V and from 1.4 V to 1.6 V each adds about 40 µA, consistent with velocity saturation.

| <i>V</i><sub>GS</sub> | <i>I</i><sub>D</sub> (approx.) |
|---|---|
| 0.6 V | < 1 µA |
| 0.7 V | 3 µA |
| 0.8 V | 10 µA |
| 0.9 V | 24 µA |
| 1.0 V | 40 µA |
| 1.1 V | 59 µA |
| 1.2 V | 78 µA |
| 1.3 V | 98 µA |
| 1.4 V | 118 µA |
| 1.5 V | 138 µA |
| 1.6 V | 158 µA |
| 1.7 V | 178 µA |
| 1.8 V | 198 µA |

*Values are estimated from the waveform.*

**Consistency check:** at <i>V</i><sub>GS</sub> = <i>V</i><sub>DS</sub> = 1.8 V, the output-characteristic run (Lab 2) and the transfer-characteristic run both give <i>I</i><sub>D</sub> ≈ 198 µA.

---

## 11. Threshold Voltage Estimation and Results

### Transconductance

<p align="center"><i>g</i><sub>m</sub> = ∂<i>I</i><sub>D</sub>/∂<i>V</i><sub>GS</sub> (at constant <i>V</i><sub>DS</sub>) ≈ Δ<i>I</i><sub>D</sub>/Δ<i>V</i><sub>GS</sub></p>

<p align="center"><i>g</i><sub>m</sub> ≈ (198 − 78) µA / (1.8 − 1.2) V ≈ 200 µS</p>

### Linear Extrapolation

Using the near-linear portion of the transfer curve:

<p align="center"><i>I</i><sub>D</sub> ≈ <i>g</i><sub>m</sub>(<i>V</i><sub>GS</sub> − <i>V</i><sub>int</sub>)</p>

<p align="center"><i>V</i><sub>int</sub> = <i>V</i><sub>GS</sub> − <i>I</i><sub>D</sub>/<i>g</i><sub>m</sub> = 1.2 − (78/200) ≈ 0.81 V</p>

> **Note:** this is a graphical estimate from a high-bias, velocity-saturated region, so it should not be read as the true threshold voltage. In that regime <i>I</i><sub>D</sub> ∝ (<i>V</i><sub>GS</sub> − <i>V</i><sub>T</sub> − <i>V</i><sub>DSAT</sub>/2), so the extrapolated intercept lies above <i>V</i><sub>T</sub>. Accurate <i>V</i><sub>T</sub> extraction needs a defined method (for example constant-current or maximum-<i>g</i><sub>m</sub>), a low drain bias and a finer sweep.

### Channel-Length Modulation vs Velocity Saturation

| Aspect | Channel-length modulation | Velocity saturation |
|---|---|---|
| Physical cause | Reduction of effective channel length | High lateral electric field |
| Main effect | Saturation current rises with <i>V</i><sub>DS</sub> | Carrier drift velocity limited |
| Visible in | Id–Vds | Id–Vgs |
| Signature | Positive slope in saturation | Near-linear dependence on overdrive |
| Parameter | λ | <i>v</i><sub>sat</sub> |

### Summary of Results

| Quantity | Result |
|---|---|
| Long-channel maximum <i>I</i><sub>D</sub> | ≈ 380 µA |
| Short-channel maximum <i>I</i><sub>D</sub> | ≈ 198 µA |
| Current reduction | ≈ 47.89 % |
| Transfer-characteristic maximum <i>I</i><sub>D</sub> | ≈ 198 µA |
| Estimated <i>g</i><sub>m</sub> | ≈ 200 µS |
| Extrapolated gate-axis intercept | ≈ 0.81 V |
| Output-characteristic data points | 190 |
| Transfer-characteristic data points | 19 |
| Supply / temperature | 1.8 V / 27 °C |

---

## 12. Conclusion

Long-channel and short-channel NMOS transistors were characterised with Ngspice and the SKY130 PDK. The long-channel device showed increasing spacing between drain-current curves, while the short-channel device showed nearly uniform spacing at high gate voltage. Maximum drain currents were about 380 µA and 198 µA respectively. The results demonstrate the effect of velocity saturation on carrier transport and the limits of the square-law model in scaled MOSFETs.

**Key learnings**

- Identified the operating regions of an NMOS transistor.
- Analysed how device dimensions affect drain current.
- Derived the critical field and the field-dependent drain current equation.
- Distinguished velocity saturation from channel-length modulation.
- Ran DC sweep simulations with the SKY130 PDK.
- Compared long-channel and short-channel characteristics.
- Estimated transconductance from the transfer characteristic.

---

## References

1. VSD – CMOS Circuit Design and SPICE Simulations using SKY130
2. SkyWater SKY130 Process Design Kit
3. Ngspice Circuit Simulator
