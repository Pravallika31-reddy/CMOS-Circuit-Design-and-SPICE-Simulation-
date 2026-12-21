# Day 05 – CMOS Inverter Robustness: Power Supply Scaling and Device Variation

**Course:** VSD – CMOS Circuit Design and SPICE Simulations using SKY130
**Technology:** SKY130 PDK ·
**Simulator:** Ngspice 45.2 ·
**Analysis:** DC sweep · 
**Corner:** TT ·
**Temperature:** 27 °C

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Power Supply Scaling](#2-power-supply-scaling)
3. [Lab 1 – Supply Scaling Simulation](#3-lab-1--supply-scaling-simulation)
4. [Device Variation](#4-device-variation)
5. [Lab 2 – Device Variation Simulation](#5-lab-2--device-variation-simulation)
6. [Key Learnings and Conclusion](#6-key-learnings-and-conclusion)
7. [References](#references)

---

## 1. Introduction

**Robustness** is the ability of an inverter to keep working correctly when conditions change. Days 3 and 4 covered the switching threshold and noise margin. Day 5 checks how they hold up under two kinds of change:

| Change | Question it answers |
|---|---|
| Power supply scaling | What happens when the supply voltage is lowered? |
| Device variation | What happens when the fabricated transistors differ from the design? |

---

## 2. Power Supply Scaling

Power supply scaling means lowering <i>V</i><sub>DD</sub> to save power. Most of a CMOS circuit's power goes into charging and discharging the load capacitance:

<p align="center"><i>P</i><sub>dynamic</sub> = α · <i>C</i><sub>L</sub> · <i>V</i><sub>DD</sub><sup>2</sup> · <i>f</i> &nbsp;&nbsp;⇒&nbsp;&nbsp; <i>P</i><sub>dynamic</sub> ∝ <i>V</i><sub>DD</sub><sup>2</sup></p>

where α is the switching activity, <i>C</i><sub>L</sub> the load capacitance and <i>f</i> the frequency.

> **In simple words:** power depends on the *square* of the supply voltage, so a small voltage cut saves a lot of power. Lowering the supply from 1.8 V to 0.9 V (half) cuts dynamic power to a quarter.

**The trade-off:** a lower supply gives the transistors less gate drive, so they supply less current. The delay estimate shows the cost:

<p align="center"><i>t</i><sub>p</sub> ≈ <i>C</i><sub>L</sub> · <i>V</i><sub>DD</sub> / <i>I</i><sub>avg</sub></p>

| Lower <i>V</i><sub>DD</sub> gives | But also |
|---|---|
| Lower dynamic power and switching energy | Less drive current and a longer delay |
| Less heat | Smaller output voltage swing |
| Better energy efficiency | Possibly smaller noise margins |

**Lecture setup:** the supply was lowered from 2.5 V to 0.5 V in 0.5 V steps (PMOS 0.9375 µm, NMOS 0.375 µm, both lengths 0.25 µm) with the sizes held constant. This isolates the effect of the supply. The output HIGH level follows <i>V</i><sub>DD</sub>, and the VTC moves toward lower input voltages.

---

## 3. Lab 1 – Supply Scaling Simulation

**Objective:** observe how the VTC changes as <i>V</i><sub>DD</sub> is reduced from 1.8 V to 0.8 V.

| Parameter | Value |
|---|---|
| PMOS / NMOS width | 1 µm / 0.36 µm |
| Channel length | 0.15 µm |
| Load capacitance | 50 fF |
| Supply values | 1.8, 1.6, 1.4, 1.2, 1.0, 0.8 V (6 runs, 0.2 V step) |
| Input sweep | 0 V to 1.8 V, 0.01 V step |

### SPICE Netlist

```spice
* CMOS Inverter Supply Scaling
.temp 27

* Including SKY130 library files
.lib "sky130_fd_pr/models/sky130.lib.spice" tt

* Netlist Description
XM1 out in vdd vdd sky130_fd_pr__pfet_01v8 w=1 l=0.15
XM2 out in 0 0 sky130_fd_pr__nfet_01v8 w=0.36 l=0.15

Cload out 0 50fF

Vdd vdd 0 1.8V
Vin in 0 1.8V

* Simulation Commands
.control

let powersupply = 1.8
alter Vdd = powersupply
let voltagesupplyvariation = 0

dowhile voltagesupplyvariation < 6

    dc Vin 0 1.8 0.01

    let powersupply = powersupply - 0.2
    alter Vdd = powersupply

    let voltagesupplyvariation = voltagesupplyvariation + 1

end

plot dc1.out vs in dc2.out vs in dc3.out vs in dc4.out vs in dc5.out vs in dc6.out vs in xlabel "Input Voltage(V)" ylabel "Output Voltage(V)" title "Inverter DC Characteristics as a Function of Supply Voltage"

.endc

.end
```

**Run:** `ngspice spice/day5_supply_scaling.spice`

### How the Loop Works

The `.control` block repeats the DC sweep six times. After each run it lowers `Vdd` by 0.2 V and counts the loop, so you do not have to edit the netlist six times. Each run is stored in its own dataset (`dc1` … `dc6`), and the final `plot` overlays all six curves.

<p align="center">Points per run = (1.8 − 0)/0.01 + 1 = 181 &nbsp;&nbsp;&nbsp; Total points = 181 × 6 = 1086</p>

### Results

<img width="1798" height="1001" alt="Screenshot 2026-12-20 213148" src="https://github.com/user-attachments/assets/f05ac0ae-1d24-4f87-9b84-580796795815" />

*X-axis: input voltage. Y-axis: output voltage. Each curve is one supply voltage.*

| Dataset | Curve | <i>V</i><sub>DD</sub> | <i>V</i><sub>M</sub> (approx.) | <i>V</i><sub>M</sub>/<i>V</i><sub>DD</sub> | Relative dynamic power | Reduction |
|---|---|---:|---:|---:|---:|---:|
| dc1 | Red | 1.8 V | 0.88 V | 0.49 | 100 % | 0 % |
| dc2 | Blue | 1.6 V | 0.79 V | 0.49 | 79.0 % | 21.0 % |
| dc3 | Orange | 1.4 V | 0.70 V | 0.50 | 60.5 % | 39.5 % |
| dc4 | Green | 1.2 V | 0.61 V | 0.51 | 44.4 % | 55.6 % |
| dc5 | Pink | 1.0 V | 0.53 V | 0.53 | 30.9 % | 69.1 % |
| dc6 | Dark red | 0.8 V | 0.46 V | 0.58 | 19.8 % | 80.3 % |

*<i>V</i><sub>M</sub> values are graphical estimates. Power figures are theoretical, from <i>P</i><sub>2</sub>/<i>P</i><sub>1</sub> = (<i>V</i><sub>DD2</sub>/<i>V</i><sub>DD1</sub>)<sup>2</sup>. For example, at 0.8 V: (0.8/1.8)<sup>2</sup> ≈ 0.1975, a reduction of about 80.25 %.*

**Observations**

- The output HIGH level follows the supply, so the output swing shrinks from 1.8 V to 0.8 V.
- The switching threshold stays close to half the supply at every step (ratio 0.49–0.58) and falls from 0.88 V to 0.46 V. The whole VTC moves left and shrinks.
- The inverter still switches correctly even at 0.8 V.
### Advantages of Power Supply Scaling

#### 1. Significant Reduction in Energy Consumption

The energy consumed during a complete switching cycle is given by:

<p align="center"><i>E</i> = <i>C</i><sub>L</sub> · <i>V</i><sub>DD</sub><sup>2</sup></p>

Since energy is directly proportional to the square of the supply voltage, reducing the supply voltage significantly reduces energy consumption.

From the above waveform, the supply voltage is reduced from 1.8 V to 0.8 V.

<p align="center"><i>E</i><sub>2</sub> / <i>E</i><sub>1</sub> = (0.8 / 1.8)<sup>2</sup> ≈ 0.1975</p>

<p align="center">Energy Saving = (1 − 0.1975) × 100 ≈ <b>80.25%</b></p>

Hence, reducing the supply voltage from 1.8 V to 0.8 V results in approximately 80.25% theoretical switching energy savings.

#### 2. Gain

The voltage gain of a CMOS inverter is determined by the slope of its Voltage Transfer Characteristic (VTC).

<p align="center"><i>A</i><sub>v</sub> = d<i>V</i><sub>out</sub> / d<i>V</i><sub>in</sub></p>

From the above waveform, the inverter exhibits a sharp transition from HIGH to LOW even at reduced supply voltages.

A steep transition indicates a high magnitude of voltage gain, where a small change in input voltage produces a large change in output voltage.

This helps the inverter maintain its switching capability even at lower supply voltages.

### Disadvantage of Power Supply Scaling

#### 1. Performance Impact

Reducing the supply voltage decreases the driving capability of the transistors.

<p align="center"><i>V</i><sub>OV</sub> = <i>V</i><sub>GS</sub> − <i>V</i><sub>T</sub></p>

As the supply voltage decreases, the gate overdrive voltage decreases, resulting in lower drain current.

<p align="center"><i>t</i><sub>p</sub> ≈ <i>C</i><sub>L</sub> · <i>V</i><sub>DD</sub> / <i>I</i><sub>avg</sub></p>

Due to the reduction in drive current, the load capacitor takes more time to charge and discharge, resulting in increased propagation delay and reduced operating speed.

From the above waveform, the output voltage swing decreases from 1.8 V to 0.8 V. Although the inverter retains its switching behaviour, its operating speed generally decreases at lower supply voltages.

> Propagation delay cannot be measured directly from the DC waveform and requires transient analysis.

> **Why does the VTC move left?** The PMOS gate drive is <i>V</i><sub>SG</sub> = <i>V</i><sub>DD</sub> − <i>V</i><sub>in</sub>. With a lower <i>V</i><sub>DD</sub>, the PMOS gets less drive at the same input voltage, so the NMOS wins sooner and the switching point drops.

A DC sweep shows voltage behaviour only. Delay and switching power need a transient simulation.

---

## 4. Device Variation

**Device variation** means that fabricated transistors are never exactly the same as the design. Two transistors drawn identically can end up with different currents, which shifts the switching threshold, delay, noise margins and power.

### 4.1 Where Variation Comes From

A CMOS inverter is built from a PMOS and an NMOS whose gates are joined (the input) and whose drains are joined (the output). A transistor forms wherever the **polysilicon gate** crosses the **active (diffusion) region**, so the drawn gate width and length set the transistor's <i>W</i> and <i>L</i>.

| Layer | Function |
|---|---|
| N-well | Body region for the PMOS |
| P-substrate | Body region for the NMOS (bulk process) |
| P+ / N+ diffusion | PMOS / NMOS source and drain |
| Polysilicon | Transistor gate |
| Metal and contacts | Electrical connections |

The layout is drawn with straight, uniform shapes, but manufacturing is not perfect. The real chip has slightly different edges and thicknesses.

| Ideal layout | Actual fabricated layout |
|---|---|
| Uniform gate dimensions | Small dimensional variations |
| Straight, rectangular edges | Possibly rough edges |
| Designed channel length | Effective length can differ |
| Expected drive strength | Drive strength can differ |

### 4.2 Etching Variation (Changes <i>W</i> and <i>L</i>)

**Etching** removes unwanted material to leave only the required pattern, such as the polysilicon gate.


- **Over-etching:** too much material removed, so the gate is smaller than drawn.
- **Under-etching:** too little removed, so the gate is larger than drawn.
- **Non-uniform etching:** different parts of the gate end up with different sizes.

The linear-region drain current is

<p align="center"><i>I</i><sub>D</sub> = μ<sub>n</sub><i>C</i><sub>ox</sub>(<i>W</i>/<i>L</i>) [ (<i>V</i><sub>GS</sub> − <i>V</i><sub>T</sub>)<i>V</i><sub>DS</sub> − <i>V</i><sub>DS</sub><sup>2</sup>/2 ] &nbsp;&nbsp;⇒&nbsp;&nbsp; <i>I</i><sub>D</sub> ∝ <i>W</i>/<i>L</i></p>

| Variation | Drain current | Delay (fixed load) |
|---|---|---|
| Width increases | Increases | Generally decreases |
| Width decreases | Decreases | Generally increases |
| Length increases | Generally decreases | Generally increases |
| Length decreases | Generally increases | Generally decreases |

> **Note:** the strong dependence on <i>L</i> is the long-channel model. In short-channel devices velocity saturation (Day 2) makes the current less sensitive to <i>L</i>.

### 4.3 Effect on a Chain of Inverters

Consider identical inverters connected in a chain between two flip-flops.

On paper every inverter has the same delay. After fabrication, some are slightly stronger and some slightly weaker, so each delay changes and so does the total:

<p align="center"><i>t</i><sub>p</sub> ≈ <i>C</i><sub>L</sub>·<i>V</i><sub>DD</sub>/<i>I</i><sub>avg</sub> &nbsp;&nbsp;&nbsp;&nbsp; <i>T</i><sub>total</sub> = <i>t</i><sub>p1</sub> + <i>t</i><sub>p2</sub> + … + <i>t</i><sub>pn</sub></p>

> **In simple words (why timing cares):** a flip-flop needs its data to arrive *before* the next clock edge (**setup**) and not change *too soon after* the edge (**hold**).
> - A path that becomes **slower** may miss the clock edge, which is a **setup violation**.
> - A path that becomes **faster** may change the data too soon, which is a **hold violation**.
>
> Static Timing Analysis (STA) checks these for every path, and it has to allow for process variation.

### 4.4 Oxide Thickness Variation (Changes <i>C</i><sub>ox</sub>)

The **gate oxide** is the thin insulating layer between the gate and the channel. Its thickness can vary across the chip.


<p align="center"><i>C</i><sub>ox</sub> = ε<sub>ox</sub> / <i>t</i><sub>ox</sub> &nbsp;&nbsp;⇒&nbsp;&nbsp; <i>I</i><sub>D</sub> = μ<sub>n</sub>(ε<sub>ox</sub>/<i>t</i><sub>ox</sub>)(<i>W</i>/<i>L</i>)[ … ] &nbsp;&nbsp;⇒&nbsp;&nbsp; <i>I</i><sub>D</sub> ∝ 1/<i>t</i><sub>ox</sub></p>

| | Thinner oxide | Thicker oxide |
|---|---|---|
| Oxide capacitance | Higher | Lower |
| Gate control of the channel | Stronger | Weaker |
| Drive current | Generally higher | Generally lower |
| Switching speed | Can increase | Can decrease |
| Gate tunnelling leakage | Can increase | Can decrease |

### 4.5 Threshold Voltage Variation

The gate overdrive is <i>V</i><sub>OV</sub> = <i>V</i><sub>GS</sub> − <i>V</i><sub>T</sub>. A higher <i>V</i><sub>T</sub> lowers the drive current, and a lower <i>V</i><sub>T</sub> raises the drive current but also the leakage.

### 4.6 Strong and Weak Transistors

A **strong** transistor can supply more current than a **weak** one. Strength depends on mobility, oxide capacitance, threshold voltage and size:

<p align="center"><i>K</i><sub>n</sub> = μ<sub>n</sub><i>C</i><sub>ox</sub>(<i>W</i><sub>n</sub>/<i>L</i><sub>n</sub>) &nbsp;&nbsp;&nbsp;&nbsp; <i>K</i><sub>p</sub> = μ<sub>p</sub><i>C</i><sub>ox</sub>(<i>W</i><sub>p</sub>/<i>L</i><sub>p</sub>)</p>

Every variation above (etching, oxide, threshold) works the same way: it makes the PMOS or NMOS stronger or weaker. What matters is the *relative* strength:

| Condition | VTC shift | <i>V</i><sub>M</sub> | <i>NM</i><sub>L</sub> | <i>NM</i><sub>H</sub> |
|---|---|---|---|---|
| Strong PMOS, weak NMOS | Right | Increases | Increases | Decreases |
| Balanced | Centred | Near <i>V</i><sub>DD</sub>/2 | Balanced | Balanced |
| Weak PMOS, strong NMOS | Left | Decreases | Decreases | Increases |

A large mismatch costs noise immunity on one of the two logic levels, and it also makes rise and fall delays unequal.

!<img width="1920" height="1080" alt="Screenshot 2026-12-20 215548" src="https://github.com/user-attachments/assets/49d8c2a5-b034-41ae-9aa4-7c5314d8834b" />

*Five VTCs from the lecture, from strongest pull-up (green, rightmost) to strongest pull-down (purple, leftmost). Each curve's crossing with the <i>V</i><sub>in</sub> = <i>V</i><sub>out</sub> diagonal is its switching threshold.*

### 4.7 Process Corners and PVT (How Designers Handle Variation)

Designers cannot know exactly how each chip will turn out, so they simulate the **extremes**.

**Process corners** describe how fast the NMOS and PMOS come out. By the usual convention the first letter is the NMOS and the second the PMOS:

| Corner | NMOS | PMOS | Expected effect on the inverter |
|---|---|---|---|
| TT | Typical | Typical | Reference (used in all labs so far) |
| SS | Slow | Slow | Weaker drive, slower circuit |
| FF | Fast | Fast | Stronger drive, faster circuit (more leakage) |
| FS | Fast | Slow | Strong NMOS, weak PMOS, so <i>V</i><sub>M</sub> moves left |
| SF | Slow | Fast | Weak NMOS, strong PMOS, so <i>V</i><sub>M</sub> moves right |

**PVT** means checking the design across **P**rocess corners, **V**oltage (supply variations, as in Lab 1) and **T**emperature. A design is trusted only if it works at all of them.

---

## 5. Lab 2 – Device Variation Simulation

**Objective:** see how a much stronger PMOS shifts the VTC, the switching threshold and the noise margins.

| Parameter | Original | Modified |
|---|---:|---:|
| PMOS width | 1 µm | 7 µm |
| NMOS width | 0.36 µm | 0.42 µm |
| Channel length (both) | 0.15 µm | 0.15 µm |
| PMOS <i>W</i>/<i>L</i> | 6.67 | 46.67 |
| NMOS <i>W</i>/<i>L</i> | 2.4 | 2.8 |
| <i>W</i><sub>p</sub>/<i>W</i><sub>n</sub> | 2.78 | 16.67 |

The PMOS width is 7× larger and the NMOS only 1.17× larger, so the width ratio rises about 6×. This gives a strong-PMOS, weak-NMOS case. The supply (1.8 V), load (50 fF), temperature and corner are unchanged.

### SPICE Netlist

```spice
* CMOS Inverter Device Variation
.temp 27

* Including SKY130 library files
.lib "sky130_fd_pr/models/sky130.lib.spice" tt

* Netlist Description
XM1 out in vdd vdd sky130_fd_pr__pfet_01v8 w=7 l=0.15
XM2 out in 0 0 sky130_fd_pr__nfet_01v8 w=0.42 l=0.15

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

**Run:** `ngspice spice/day5_device_variation.spice`, then type `plot out vs in`. The sweep has 181 points.

### Results

<img width="1806" height="952" alt="Screenshot 2026-12-20 215913" src="https://github.com/user-attachments/assets/dd5d0c02-4470-4908-9a9e-af3f544fdadc" />

*X-axis: input voltage. Y-axis: output voltage.*

| <i>V</i><sub>in</sub> | 0 V | 0.8 V | 0.9 V | 1.0 V | 1.1 V | 1.8 V |
|---|---:|---:|---:|---:|---:|---:|
| <i>V</i><sub>out</sub> (modified) | 1.80 V | 1.79 V | 1.71 V | 0.88 V | 0.15 V | ≈ 0 V |

**Switching threshold:** the modified inverter has <i>V</i><sub>M</sub> ≈ 0.99 V against ≈ 0.88 V for the original, a shift of

<p align="center">Δ<i>V</i><sub>M</sub> = 0.99 − 0.88 ≈ 0.11 V = 110 mV</p>

> **Why?** The much stronger PMOS holds the output HIGH for longer, so the NMOS needs a higher input voltage to overcome it. This moves the VTC right.

### Comparison

| Parameter | Original | Modified |
|---|---:|---:|
| Switching threshold <i>V</i><sub>M</sub> | ≈ 0.88 V | ≈ 0.99 V |
| <i>V</i><sub>out</sub> at <i>V</i><sub>in</sub> = 0.9 V | ≈ 0.69 V | ≈ 1.71 V |
| <i>V</i><sub>out</sub> at <i>V</i><sub>in</sub> = 1.0 V | ≈ 0.08 V | ≈ 0.88 V |
| <i>V</i><sub>IL</sub> | 0.74 V | 0.87 V |
| <i>V</i><sub>IH</sub> | 1.01 V | 1.15 V |
| <i>V</i><sub>OH</sub> | 1.75 V | 1.75 V |
| <i>V</i><sub>OL</sub> | 0.07 V | 0.06 V |
| <i>NM</i><sub>H</sub> = <i>V</i><sub>OH</sub> − <i>V</i><sub>IH</sub> | 0.74 V | 0.60 V |
| <i>NM</i><sub>L</sub> = <i>V</i><sub>IL</sub> − <i>V</i><sub>OL</sub> | 0.67 V | 0.81 V |
| Overall <i>NM</i> = min(<i>NM</i><sub>H</sub>, <i>NM</i><sub>L</sub>) | 0.67 V | 0.60 V |

*Voltage levels are graphical estimates from the two slope = −1 points of each VTC.*

Worked example for the modified design:

<p align="center"><i>NM</i><sub>H</sub> = 1.75 − 1.15 = 0.60 V &nbsp;&nbsp;&nbsp; <i>NM</i><sub>L</sub> = 0.87 − 0.06 = 0.81 V</p>

**Observations**

- The right shift raised <i>V</i><sub>IL</sub> and <i>V</i><sub>IH</sub>, so <i>NM</i><sub>L</sub> increased and <i>NM</i><sub>H</sub> decreased, matching the trend in Section 4.6.
- The modified inverter tolerates noise on a LOW signal better but is more sensitive to voltage drops on a HIGH signal.
- The original design is better balanced (0.74 V vs 0.67 V), and the modified design is lopsided (0.60 V vs 0.81 V), so its overall margin is lower.

---

## 6. Key Learnings and Conclusion

### Summary of Results

| Experiment | Result |
|---|---|
| Supply scaling | <i>V</i><sub>DD</sub> reduced from 1.8 V to 0.8 V |
| Switching threshold | Fell from ≈ 0.88 V to ≈ 0.46 V, staying near <i>V</i><sub>DD</sub>/2 |
| Theoretical dynamic power saving | ≈ 80 % at 0.8 V |
| Width ratio <i>W</i><sub>p</sub>/<i>W</i><sub>n</sub> | Increased from 2.78 to 16.67 |
| Switching threshold after resizing | Rose from ≈ 0.88 V to ≈ 0.99 V (+110 mV) |
| Overall noise margin | Fell from ≈ 0.67 V to ≈ 0.60 V |

### Key Learnings

- Dynamic power scales with <i>V</i><sub>DD</sub><sup>2</sup>, but lowering the supply slows the circuit and shrinks the swing.
- An Ngspice `.control` loop can run several DC sweeps in one go.
- Etching, oxide thickness and threshold variations all change transistor strength.
- Variation changes path delay, which can cause setup or hold violations, so timing is checked across process corners and PVT.
- The relative PMOS/NMOS strength moves the VTC and trades <i>NM</i><sub>H</sub> against <i>NM</i><sub>L</sub>.

### Conclusion

Lowering the supply voltage cuts dynamic power sharply but reduces the voltage swing and, in general, speed and noise tolerance. Device variation changes the balance between PMOS and NMOS: a much stronger PMOS shifted the switching threshold from about 0.88 V to 0.99 V and made the noise margins unequal. Because real chips vary, designs are verified across process corners, voltages and temperatures. A good design picks the supply and transistor sizes to balance power, speed and reliability.

---

## References

1. VSD – CMOS Circuit Design and SPICE Simulations using SKY130
2. SkyWater SKY130 Process Design Kit
3. Ngspice Circuit Simulator
