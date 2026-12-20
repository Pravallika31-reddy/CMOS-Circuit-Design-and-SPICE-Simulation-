# Day 04 – CMOS Inverter Robustness: Noise Margin

**Course:** VSD – CMOS Circuit Design and SPICE Simulations using SKY130
**Technology:** SKY130 PDK ·
**Simulator:** Ngspice 45.2 · 
**Analysis:** DC sweep · 
**Corner:** TT · 
**Temperature:** 27 °C

---

## Table of Contents

1. [Introduction to Noise Margin](#1-introduction-to-noise-margin)
2. [Basic Terms You Need](#2-basic-terms-you-need)
3. [Ideal vs Practical Inverter](#3-ideal-vs-practical-inverter)
4. [Understanding Voltage Levels](#4-understanding-voltage-levels)
5. [Types of Noise Margin](#5-types-of-noise-margin)
6. [Effect of Noise on Digital Signals](#6-effect-of-noise-on-digital-signals)
7. [Effect of Transistor Sizing on Noise Margin](#7-effect-of-transistor-sizing-on-noise-margin)
8. [Noise Margin Simulation Using SKY130](#8-noise-margin-simulation-using-sky130)
9. [Simulation Results and Observations](#9-simulation-results-and-observations)
10. [Key Learnings and Conclusion](#10-key-learnings-and-conclusion)
11. [References](#references)

---

## 1. Introduction to Noise Margin

**Noise** is any unwanted disturbance that changes the voltage of a signal. In a chip it can come from nearby wires, the power supply or other circuits switching.

**Noise margin** is the largest amount of noise a circuit can tolerate without reading the wrong logic value.

> In a digital circuit, a `0` that gets too much noise can be mistaken for a `1`, and the other way round.

### Why Noise Margin Matters

- Prevents wrong logic values from being detected.
- Prevents unwanted switching.
- Makes signal transfer between logic gates reliable.
- Improves the overall reliability of the circuit.

---
### CMOS Inverter Truth Table

| Input | Output |
|---|---|
| Logic 0 | Logic 1 |
| Logic 1 | Logic 0 |

## 2. Basic Terms You Need

| Term | Simple meaning |
|---|---|
| Logic 0 / Logic 1 | A LOW voltage (close to 0 V) and a HIGH voltage (close to <i>V</i><sub>DD</sub>) |
| <i>V</i><sub>DD</sub> | The supply voltage (1.8 V in the SKY130 labs, 2.5 V in the lecture example) |
| Inverter | A gate that flips its input: input 0 gives output 1, and input 1 gives output 0 |
| NMOS | A switch that turns ON when its input is HIGH and pulls the output **down** to ground |
| PMOS | A switch that turns ON when its input is LOW and pulls the output **up** to <i>V</i><sub>DD</sub> |
| VTC (Voltage Transfer Characteristic) | A graph of output voltage (<i>V</i><sub>out</sub>) against input voltage (<i>V</i><sub>in</sub>) |
| Switching threshold <i>V</i><sub>M</sub> | The input voltage at which the output equals the input |
| Noise bump | A small unwanted voltage rise or dip added to a signal |

| Input | Output |
|---|---|
| Logic 0 | Logic 1 |
| Logic 1 | Logic 0 |

---

## 3. Ideal vs Practical Inverter

An **ideal** inverter flips its output instantly when the input reaches half of the supply:

<p align="center"><i>V</i><sub>M</sub> = <i>V</i><sub>DD</sub> / 2</p>

A **practical** inverter needs a small range of input voltage to complete the flip, so its VTC is a smooth curve and not a sharp step.

| Parameter | Ideal inverter | Practical inverter |
|---|---|---|
| Output transition | Instantaneous | Gradual |
| Slope of the VTC | Infinite | Finite |
| Undefined region | Absent | Present |
| Switching threshold | <i>V</i><sub>DD</sub>/2 for a symmetric design | Depends on transistor sizing |

### Voltage Gain

The slope of the VTC is the **voltage gain**:

<p align="center"><i>A</i><sub>v</sub> = d<i>V</i><sub>out</sub> / d<i>V</i><sub>in</sub></p>

> **In simple words:** the gain says how much the output moves when the input moves by 1 V.
> A gain of −10 means a 0.1 V rise at the input drops the output by about 1 V.
> The slope is negative because the output goes down when the input goes up, which is what an inverter does.

---

## 4. Understanding Voltage Levels

Four voltages describe what the inverter accepts and produces:

| Symbol | Name | Meaning |
|---|---|---|
| <i>V</i><sub>IL</sub> | Input LOW voltage | The **highest** input still accepted as logic 0 |
| <i>V</i><sub>IH</sub> | Input HIGH voltage | The **lowest** input still accepted as logic 1 |
| <i>V</i><sub>OL</sub> | Output LOW voltage | The **highest** output the gate produces for logic 0 |
| <i>V</i><sub>OH</sub> | Output HIGH voltage | The **lowest** output the gate produces for logic 1 |

### How These Levels Are Found

Find the two points on the VTC where the slope equals −1:

<p align="center">d<i>V</i><sub>out</sub> / d<i>V</i><sub>in</sub> = −1</p>

**First point (upper part of the curve, lower input voltage)**

- Its input voltage is <i>V</i><sub>IL</sub>.
- Its output voltage is <i>V</i><sub>OH</sub>.

**Second point (lower part of the curve, higher input voltage)**

- Its input voltage is <i>V</i><sub>IH</sub>.
- Its output voltage is <i>V</i><sub>OL</sub>.

The input range between <i>V</i><sub>IL</sub> and <i>V</i><sub>IH</sub> is the **undefined region**. A signal there is neither a clear 0 nor a clear 1.

### Why Slope −1?

- **Gain magnitude below 1:** the output changes less than the input, so noise is **shrunk**.
- **Gain magnitude above 1:** the output changes more than the input, so noise is **amplified**.
- **Slope −1** is the dividing line between the two. Outside the two points the inverter cleans up noise; between them it exaggerates it.

---

## 5. Types of Noise Margin

There are two noise margins, one for each logic level.

### Noise Margin High (<i>NM</i><sub>H</sub>)

How much a HIGH signal can **drop** and still be read as logic 1. The gate sending the signal guarantees at least <i>V</i><sub>OH</sub>, and the gate receiving it needs at least <i>V</i><sub>IH</sub>:

<p align="center"><i>NM</i><sub>H</sub> = <i>V</i><sub>OH</sub> − <i>V</i><sub>IH</sub></p>

### Noise Margin Low (<i>NM</i><sub>L</sub>)

How much a LOW signal can **rise** and still be read as logic 0. The sender guarantees at most <i>V</i><sub>OL</sub>, and the receiver accepts up to <i>V</i><sub>IL</sub>:

<p align="center"><i>NM</i><sub>L</sub> = <i>V</i><sub>IL</sub> − <i>V</i><sub>OL</sub></p>

| Parameter | Noise margin high | Noise margin low |
|---|---|---|
| Protects | Logic 1 | Logic 0 |
| Formula | <i>V</i><sub>OH</sub> − <i>V</i><sub>IH</sub> | <i>V</i><sub>IL</sub> − <i>V</i><sub>OL</sub> |
| Noise it tolerates | Voltage **decrease** | Voltage **increase** |
| Unit | Volts | Volts |

A higher value on either side means better protection for that logic level.

### Worked Example

If <i>V</i><sub>OL</sub> = 0.1 V and <i>V</i><sub>IL</sub> = 0.4 V:

<p align="center"><i>NM</i><sub>L</sub> = 0.4 − 0.1 = 0.3 V</p>

The LOW signal can pick up an extra 0.3 V of noise before the next gate stops reading it as logic 0.

*(Illustrative numbers, not simulated.)*

### Overall Noise Tolerance

The weaker side limits the circuit, so the worst-case noise tolerance is:

<p align="center"><i>NM</i> = min(<i>NM</i><sub>H</sub>, <i>NM</i><sub>L</sub>)</p>

---

## 6. Effect of Noise on Digital Signals

<img width="1222" height="655" alt="Screenshot 2026-12-20 183632" src="https://github.com/user-attachments/assets/a3e6c54c-50bd-4ec8-85a2-fe8c2b6e8eb6" />


A noise bump is added to a signal. What the receiving gate sees depends on how big the bump is.

### Case 1 – Bump Stays in the LOW Region

- A LOW signal rises slightly but stays below <i>V</i><sub>IL</sub>.
- The receiver still reads logic 0.
- No error occurs.

### Case 2 – Bump Enters the Undefined Region

- The voltage lands between <i>V</i><sub>IL</sub> and <i>V</i><sub>IH</sub>.
- The receiver cannot be sure whether it is a 0 or a 1.
- Unwanted or unpredictable switching may occur.

### Case 3 – Bump Crosses into the Opposite Region

- A LOW signal gets a bump large enough to rise above <i>V</i><sub>IH</sub>, or a HIGH signal drops below <i>V</i><sub>IL</sub>.
- The receiver reads the **wrong** logic value.
- This is a real logic error.

| Input voltage range | Logic state | Behaviour |
|---|---|---|
| 0 ≤ <i>V</i><sub>in</sub> ≤ <i>V</i><sub>IL</sub> | Logic 0 | Valid LOW |
| <i>V</i><sub>IL</sub> &lt; <i>V</i><sub>in</sub> &lt; <i>V</i><sub>IH</sub> | Undefined | Uncertain logic state |
| <i>V</i><sub>IH</sub> ≤ <i>V</i><sub>in</sub> ≤ <i>V</i><sub>DD</sub> | Logic 1 | Valid HIGH |

Sufficient noise margins keep signals inside their valid ranges, even with noise.

---

## 7. Effect of Transistor Sizing on Noise Margin

### 7.1 The Idea in Simple Words

Inside an inverter, the PMOS tries to pull the output **up** and the NMOS tries to pull it **down**. The switching threshold <i>V</i><sub>M</sub> is the input voltage at which the two are equally strong.

- **Strong NMOS:** it wins early, so the output falls at a **lower** input voltage. The VTC shifts **left**.
- **Strong PMOS:** the NMOS needs a **higher** input voltage to win. The VTC shifts **right**.

We control strength by changing transistor **width**. A wider transistor carries more current.

### 7.2 Why Make the PMOS Wider?

Electrons (NMOS carriers) move more easily than holes (PMOS carriers). For equal sizes, the NMOS is therefore stronger:

<p align="center"><i>K</i><sub>n</sub> = μ<sub>n</sub><i>C</i><sub>ox</sub>(<i>W</i><sub>n</sub>/<i>L</i><sub>n</sub>) &nbsp;&nbsp;&nbsp;&nbsp; <i>K</i><sub>p</sub> = μ<sub>p</sub><i>C</i><sub>ox</sub>(<i>W</i><sub>p</sub>/<i>L</i><sub>p</sub>) &nbsp;&nbsp;&nbsp;&nbsp; μ<sub>n</sub> &gt; μ<sub>p</sub></p>

With equal sizes this gives a strong pull-down, a weak pull-up, a switching threshold below <i>V</i><sub>DD</sub>/2 and unequal charging and discharging. Widening the PMOS (NMOS width and both lengths unchanged) restores the balance.

The sizing ratio is:

<p align="center">Size ratio <i>x</i> = (<i>W</i><sub>p</sub>/<i>L</i><sub>p</sub>) / (<i>W</i><sub>n</sub>/<i>L</i><sub>n</sub>) &nbsp;&nbsp;⇒&nbsp;&nbsp; <i>W</i><sub>p</sub> = <i>x</i> × <i>W</i><sub>n</sub> &nbsp;&nbsp;(equal lengths)</p>

### 7.3 Lecture Setup

| Parameter | Value |
|---|---|
| Supply voltage | 2.5 V |
| NMOS width / length | 0.375 µm / 0.25 µm |
| PMOS length | 0.25 µm |
| NMOS <i>W</i>/<i>L</i> | 1.5 |

| Size ratio | NMOS width | PMOS width | NMOS <i>W</i>/<i>L</i> | PMOS <i>W</i>/<i>L</i> |
|---|---:|---:|---:|---:|
| 1× | 0.375 µm | 0.375 µm | 1.5 | 1.5 |
| 2× | 0.375 µm | 0.750 µm | 1.5 | 3.0 |
| 3× | 0.375 µm | 1.125 µm | 1.5 | 4.5 |
| 4× | 0.375 µm | 1.500 µm | 1.5 | 6.0 |
| 5× | 0.375 µm | 1.875 µm | 1.5 | 7.5 |

### 7.4 Results for Different Sizing Ratios

The PMOS is made 1× to 5× wider than the NMOS (<i>W</i><sub>p</sub>/<i>L</i><sub>p</sub> = <i>x</i> × <i>W</i><sub>n</sub>/<i>L</i><sub>n</sub>), with the NMOS and both lengths unchanged.

| Size ratio | PMOS width | PMOS <i>W</i>/<i>L</i> | <i>V</i><sub>M</sub> (V) | <i>NM</i><sub>H</sub> (V) | <i>NM</i><sub>L</sub> (V) | VTC position |
|---|---:|---:|---:|---:|---:|---|
| 1× | 0.375 µm | 1.5 | 0.99 | 0.30 | 0.30 | Left |
| 2× | 0.750 µm | 3.0 | 1.20 | 0.35 | 0.30 | Near centre |
| 3× | 1.125 µm | 4.5 | 1.25 | 0.40 | 0.30 | Centre |
| 4× | 1.500 µm | 6.0 | 1.35 | 0.42 | 0.27 | Right |
| 5× | 1.875 µm | 7.5 | 1.40 | 0.42 | 0.27 | Further right |

*Supply = 2.5 V, NMOS <i>W</i>/<i>L</i> = 1.5. Values are as reported in the lecture.*

### 7.5 Observations

- **1×:** the NMOS is stronger, so the output falls at a low input voltage and <i>V</i><sub>M</sub> (0.99 V) is below <i>V</i><sub>DD</sub>/2.
- **2×:** a stronger PMOS needs a higher input voltage before the NMOS wins, so the VTC shifts right and <i>V</i><sub>M</sub> rises to 1.20 V.
- **3×:** pull-up and pull-down are balanced and the threshold is centred:

<p align="center"><i>V</i><sub>M</sub> = <i>V</i><sub>DD</sub>/2 = 2.5/2 = 1.25 V</p>

- **4× and 5×:** the PMOS dominates, the VTC keeps shifting right and <i>V</i><sub>M</sub> goes beyond <i>V</i><sub>DD</sub>/2.
- **4× vs 5×:** the reported noise margins do not change, so the extra width gives no further gain but costs more area and capacitance.

> **In simple words:** a wider PMOS moves the switching point to the right. About 3× gives the best balance in this example.

### Analysis of Transistor Sizing

From the lecture simulation results,

- Increasing PMOS width improves the pull-up driving capability.
- The switching threshold increases from 0.99 V to 1.40 V.
- The VTC gradually shifts towards the right.
- At a sizing ratio of 3×, the switching threshold reaches VDD/2.
- Increasing the sizing ratio from 4× to 5× produces no change in the lecture-reported noise margin values.

The lecture graphs indicate voltage differences from the supply rails. Standard noise margins also depend on the input voltage limits VIL and VIH.

### Effect on Circuit Performance

| Condition | Effect |
|---|---|
| Strong NMOS | Lower switching threshold |
| Strong PMOS | Higher switching threshold |
| Low NMH | Higher sensitivity to voltage drops |
| Low NML | Higher sensitivity to voltage rises |
| Sufficient noise margins | Reliable logic operation |

### Improving Noise Immunity

- Select an appropriate PMOS-to-NMOS sizing ratio.
- Balance the pull-up and pull-down driving strengths.
- Maintain sufficient HIGH and LOW noise margins.
- Avoid excessive transistor sizing to reduce area and capacitance.
- Verify circuit performance under different operating conditions.

The overall noise immunity is determined by the smaller noise margin.

<p align="center"><b>NM = min(NM<sub>H</sub>, NM<sub>L</sub>)</b></p>

### 7.6 Why Does the Waveform Change?

| Transistor condition | VTC movement | Switching threshold |
|---|---|---|
| Strong NMOS | Left | Decreases |
| Balanced strengths | Near the centre | Near <i>V</i><sub>DD</sub>/2 |
| Strong PMOS | Right | Increases |

Increasing the PMOS width means:

- The PMOS supplies more current to the output node.
- The output stays HIGH over a wider input range.
- The NMOS needs a higher input voltage to pull the output LOW.
- The slope −1 points move, and so do the noise margins.

### 7.7 What Happens with Too Little Noise Margin?

| Condition | Effect |
|---|---|
| High <i>NM</i><sub>H</sub> | Better tolerance to noise on logic 1 |
| High <i>NM</i><sub>L</sub> | Better tolerance to noise on logic 0 |
| Low <i>NM</i><sub>H</sub> | HIGH signals are sensitive to voltage drops |
| Low <i>NM</i><sub>L</sub> | LOW signals are sensitive to voltage rises |
| Adequate margins on both sides | Reliable digital operation |

Small margins can cause incorrect logic detection, unwanted switching, extra power consumption, incorrect data passing between gates and reduced reliability.

### 7.8 Improving Noise Immunity

- Choose a suitable PMOS-to-NMOS width ratio.
- Balance the pull-up and pull-down strengths.
- Keep <i>V</i><sub>M</sub> near <i>V</i><sub>DD</sub>/2 for a symmetric inverter.
- Keep sufficient HIGH and LOW noise margins.
- Avoid oversizing, because extra width adds area and capacitance.
- Verify the design with SPICE simulations.

### 7.9 Final Observation

In the lecture example the 3× ratio gives <i>V</i><sub>M</sub> = 1.25 V, exactly half of the 2.5 V supply. The best sizing in a real design also depends on the technology, delay, power and area.

---

## 8. Noise Margin Simulation Using SKY130

### 8.1 Objective

Generate the VTC of a CMOS inverter with a DC sweep and show how the noise margins can be extracted from it.

### 8.2 Simulation Parameters

| Parameter | Value |
|---|---|
| Technology | SKY130 PDK |
| Simulator | Ngspice 45.2 |
| Process corner | TT |
| Supply voltage | 1.8 V |
| PMOS width / length | 1 µm / 0.15 µm |
| NMOS width / length | 0.36 µm / 0.15 µm |
| Load capacitance | 50 fF |
| Temperature | 27 °C |
| Input sweep | 0 V to 1.8 V, 0.01 V step |

<p align="center"><i>W</i><sub>p</sub>/<i>L</i><sub>p</sub> = 1/0.15 ≈ 6.67 &nbsp;&nbsp;&nbsp; <i>W</i><sub>n</sub>/<i>L</i><sub>n</sub> = 0.36/0.15 = 2.4 &nbsp;&nbsp;&nbsp; Size ratio = 6.67/2.4 ≈ 2.78</p>

### 8.3 SPICE Netlist

**Netlist:** [`spice/day4_noise_margin.spice`](spice/day4_noise_margin.spice)

```spice
* CMOS Inverter Noise Margin

.The simulation is performed at 27°C using the Typical-Typical (TT) process corner of the SKY130 PDK.

* Including SKY130 library
.lib "sky130_fd_pr/models/sky130.lib.spice" tt

* Netlist Description
XM1 out in vdd vdd sky130_fd_pr__pfet_01v8 w=1 l=0.15
XM2 out in 0 0 sky130_fd_pr__nfet_01v8 w=0.36 l=0.15

Cload out 0 50fF

Vdd vdd 0 1.8V
Vin in 0 1.8V

* Simulation Commands
.op
.dc Vin 0 1.8 0.01

.control
run
setplot dc1
display
.endc

.end
```

> **Change from the earlier draft:** `.param temp=27` only defines a parameter and does not set the simulator temperature. `.temp 27` (used on Days 2 and 3) does.

### 8.4 Netlist Explanation

| Item | Meaning |
|---|---|
| `.lib ... tt` | Loads the SKY130 models at the typical-typical corner |
| `XM1` | PMOS, the pull-up transistor |
| `XM2` | NMOS, the pull-down transistor |
| `Cload` | Output load capacitance |
| `Vdd` | 1.8 V supply |
| `Vin` | Input voltage source, swept by `.dc` |

### 8.5 DC Sweep

```spice
.dc Vin 0 1.8 0.01
```

The input rises from 0 V to 1.8 V while the supply stays fixed. The small step gives more points in the steep switching region:

<p align="center">Number of points = (1.8 − 0)/0.01 + 1 = 181</p>

### 8.6 Running the Simulation

```bash
ngspice spice/day4_noise_margin.spice
```

The control block runs `run`, `setplot dc1` and `display` automatically. Then type:

```spice
plot out vs in
```

| Command | Purpose |
|---|---|
| `.op` | Calculates the DC operating point |
| `.dc` | Performs the DC sweep |
| `run` | Executes the simulation |
| `setplot dc1` | Selects the DC results |
| `display` | Lists the available vectors |
| `plot out vs in` | Plots the VTC |

---

## 9. Simulation Results and Observations

<img width="1852" height="966" alt="Screenshot 2026-12-20 184523" src="https://github.com/user-attachments/assets/df987a70-1c69-4099-8377-dacd7ecfc380" />

*X-axis: input voltage. Y-axis: output voltage. The red curve is the VTC.*

### 9.1 What Happens at Each Input Level

| Input condition | NMOS | PMOS | Output |
|---|---|---|---|
| <i>V</i><sub>in</sub> = 0 V | OFF | ON | 1.8 V |
| Switching region | Conducting | Conducting | Falling rapidly |
| <i>V</i><sub>in</sub> = 1.8 V | ON | OFF | ≈ 0 V |

- **Low input:** the PMOS connects the output to <i>V</i><sub>DD</sub>, so the output stays near 1.8 V.
- **Transition:** both transistors conduct. A small change at the input causes a large change at the output.
- **High input:** the NMOS connects the output to ground, so the output goes to about 0 V.

### 9.2 Approximate Readings

| Input voltage | Output voltage |
|---|---|
| 0 V | 1.8 V |
| 0.8 V | 1.65 V |
| 0.9 V | 0.69 V |
| 1.0 V | 0.08 V |
| 1.8 V | 0 V |

*Values are estimated from the waveform.*

**Gain in the steep region.** Between 0.8 V and 0.9 V the output falls by about 0.96 V for a 0.1 V input rise:

<p align="center"><i>A</i><sub>v</sub> ≈ (0.69 − 1.65)/(0.9 − 0.8) ≈ −9.6</p>

The gain magnitude is far above 1, so this is the amplifying region between <i>V</i><sub>IL</sub> and <i>V</i><sub>IH</sub>. The flat regions near the supply and ground have very low gain, which is why small disturbances there barely change the output.

### 9.3 Switching Threshold

<p align="center"><i>V</i><sub>in</sub> = <i>V</i><sub>out</sub> = <i>V</i><sub>M</sub> &nbsp;&nbsp;⇒&nbsp;&nbsp; <i>V</i><sub>M</sub> ≈ 0.88 V &nbsp;&nbsp;&nbsp; <i>V</i><sub>DD</sub>/2 = 1.8/2 = 0.9 V</p>

The measured threshold (a graphical estimate) is very close to half of the supply.

### 9.4 Extracting the Noise Margins in Ngspice

```spice
let gain = deriv(v(out))
plot gain vs in

meas dc vil find v(in) when gain=-1 fall=1
meas dc vih find v(in) when gain=-1 rise=1

meas dc voh find v(out) when gain=-1 fall=1
meas dc vol find v(out) when gain=-1 rise=1

let nmh = voh - vih
let nml = vil - vol

print nmh nml
```

| Command | What it does |
|---|---|
| `deriv(v(out))` | Computes the slope of the VTC at every point |
| `gain=-1 fall=1` | First time the gain falls to −1, which gives <i>V</i><sub>IL</sub> and <i>V</i><sub>OH</sub> |
| `gain=-1 rise=1` | Next time the gain rises back to −1, which gives <i>V</i><sub>IH</sub> and <i>V</i><sub>OL</sub> |
| `nmh`, `nml` | Apply the formulas from Section 5 |

### Results Table

| Quantity | Approximate Value |
|---|---:|
| V<sub>IL</sub> | 0.75 V |
| V<sub>IH</sub> | 1.01 V |
| V<sub>OH</sub> | 1.74 V |
| V<sub>OL</sub> | 0.07 V |
| NM<sub>H</sub> = V<sub>OH</sub> − V<sub>IH</sub> | 0.73 V |
| NM<sub>L</sub> = V<sub>IL</sub> − V<sub>OL</sub> | 0.68 V |

*Values are approximately estimated from the simulated Voltage Transfer Characteristic (VTC).*

## 10. Key Learnings and Conclusion

### Key Learnings

- Difference between an ideal and a practical inverter.
- Why noise margins matter in digital circuits.
- Valid HIGH, LOW and undefined voltage regions.
- Why the slope −1 points define <i>V</i><sub>IL</sub> and <i>V</i><sub>IH</sub>.
- How to calculate <i>NM</i><sub>H</sub> and <i>NM</i><sub>L</sub>.
- How PMOS/NMOS sizing moves the VTC and the switching threshold.
- How to run a DC sweep with Ngspice and the SKY130 PDK and extract noise margins.

### Conclusion

Noise margin shows how much unwanted voltage disturbance a CMOS inverter can tolerate before a logic value is misread. The SKY130 simulation showed the output falling from HIGH to LOW as the input rose, with the switching threshold near half of the supply. Choosing a suitable PMOS-to-NMOS ratio keeps the switching threshold centred and the noise margins adequate, which makes digital circuits more reliable.

---

## References

1. VSD – CMOS Circuit Design and SPICE Simulations using SKY130
2. SkyWater SKY130 Process Design Kit
3. Ngspice Circuit Simulator
