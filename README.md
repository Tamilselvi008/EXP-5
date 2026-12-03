# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

| **Name:** | TAMILSELVI S| **Reg. No.:** |26016264 |
|---|---|---|---|
| **Date:** |03/12/2026 | **Batch / Section:** |26ODJ166 |

---

## AIM

To study the Zener diode as a voltage regulator and to obtain its line regulation and load regulation characteristics.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Zener diode | 1N4735A | 1 |
| 2 | Resistors | 1 kΩ, 10 kΩ | 1 each |
| 3 | Regulated power supply | (0–30) V DC | 1 |
| 4 | Breadboard | — | 1 |
| 5 | Digital ammeter | (0–200) mA | 1 |
| 6 | Digital voltmeter | (0–20) V DC | 1 |
| 7 | Decade resistance box (load RL) | — | 1 |
| 8 | Connecting wires | — | As required |
| 9 | Simulation software | Proteus Design Suite | 1 |

## THEORY

A Zener diode is a heavily doped p-n junction diode, specially made to operate in the breakdown region. When reverse biased beyond a particular voltage, called the Zener breakdown voltage (Vz), it starts conducting heavily. Once it conducts, it maintains an almost constant voltage across its terminals whatever the current through it, i.e. it has a very low dynamic resistance. A series resistor Rs is connected to limit the current, since a high current can permanently damage the device.

In a Zener voltage regulator, the Zener diode is connected in reverse bias in parallel with the load, and the series resistor Rs is connected between the supply and the load. Any change in input voltage or load current changes the Zener current, while the output voltage across the load stays nearly constant at Vz.

**Line regulation:** the ability of the regulator to keep the output voltage constant when the input voltage varies, with the load kept constant.

**Load regulation:** the ability of the regulator to keep the output voltage constant when the load resistance (load current) varies, with the input voltage kept constant.

## PRECAUTIONS

1. While doing the experiment, do not exceed the ratings of the Zener diode; this may damage the diode.
2. Connect the voltmeter and ammeter in correct polarities as shown in the circuit diagram.
3. Do not switch ON the power supply unless the circuit connections have been checked as per the circuit diagram.

## PROCEDURE

### A. Line regulation

1. Connections are made as per the line regulation circuit diagram, with a fixed load resistance RL.
2. Vary the regulated power supply (input) voltage Vin in steps.
3. For each input voltage, note the output voltage Vo across the load and tabulate the readings.
4. Plot a graph of input voltage Vin (x-axis) versus output voltage Vo (y-axis).

### B. Load regulation

1. Connections are made as per the load regulation circuit diagram.
2. Set the input voltage Vin to a constant value above the Zener voltage.
3. Note the no-load output voltage VNL with the load disconnected.
4. Connect the load and vary the load resistance RL in steps; note the output voltage Vo for each value and tabulate the readings.
5. Plot a graph of load resistance RL (x-axis) versus output voltage Vo (y-axis).

## CIRCUIT DIAGRAM

### A. Line regulation
<img width="1299" height="597" alt="line" src="https://github.com/user-attachments/assets/e67d07e4-7aaf-4df4-964b-007419451aea" />


**Figure 1:** Zener voltage regulator – line regulation

### B. Load regulation

<img width="1600" height="800" alt="load" src="https://github.com/user-attachments/assets/fcc206cf-ded4-41df-8f1f-bed17dc49f1a" />


**Figure 2:** Zener voltage regulator – load regulation

## SIMULATION USING PROTEUS

Build the Zener regulator circuit in Proteus using the 1N4735A, the series resistor and the load. Vary the input voltage (line regulation) and the load resistance (load regulation), and paste screenshots showing the meter readings.

### A. Line regulation – simulation

<img width="1920" height="1002" alt="Screenshot (570)" src="https://github.com/user-attachments/assets/15e33b89-96a3-4f29-a93b-c67a699d94e6" />

**Figure 3:** Proteus simulation – line regulation

### B. Load regulation – simulation
<img width="1920" height="1013" alt="Screenshot (571)" src="https://github.com/user-attachments/assets/fb667679-2e67-4f28-a5a0-b245e95b3320" />

**Figure 4:** Proteus simulation – load regulation

## TABULATION

### A. Line regulation (RL = 100 Ω, constant)

| S. No. | Input voltage Vin (V) | Output voltage Vo (V) |
|:---:|:---:|:---:|
| 1 |10.0|5.00 |
| 2 |12.0 |6.00|
| 3 |14.0|6.24 |
| 4 |15.0 |6.26 |
| 5 |17.0|6.28|
| 6 |18.0 |6.28
| 7 |19 |6.29 |
| 8 |20|6.29 |

### B. Load regulation (Vin =18 V, constant; VNL = V)

| S. No. | Load resistance RL (Ω) | Output voltage Vo (V) |
|:---:|:---:|:---:|
| 1 |100 |5.00|
| 2 |150|6.00|
| 3 |200|6.22 |
| 4 |250|6.24|
| 5 |280|6.25 |
| 6 |300|6.25 |
| 7 |350|6.25 |
| 8 |380|6.25 |

## FORMULAE

- **% Line regulation = (ΔVo / ΔVin) × 100**
- **% Load regulation = (VNL − VFL) / VFL × 100**
- **Series resistance Rs = (Vin − Vz) / (Iz + IL)**

ΔVo – change in output voltage; ΔVin – change in input voltage; VNL – no-load output voltage; VFL – full-load output voltage; Vz – Zener voltage; Iz – Zener current; IL – load current.

## MODEL GRAPH

### A. Line regulation (Vin vs Vo)

<img width="1600" height="982" alt="imag 1" src="https://github.com/user-attachments/assets/989a608b-c03a-477e-ac16-3864b7a7fe92" />


**Figure 5:** Line regulation characteristics

### B. Load regulation (RL vs Vo)

<img width="1631" height="909" alt="d 2" src="https://github.com/user-attachments/assets/be9c92fa-0805-41a3-9696-8c379b549528" />


**Figure 6:** Load regulation characteristics

## RESULT

Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.
