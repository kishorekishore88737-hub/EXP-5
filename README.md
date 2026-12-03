# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

| **Name:** |kishore M | **Reg. No.:** |26018369 |
|---|---|---|---|
| **Date:** |3/12/2026 | **Batch / Section:** |19EE305-260DJ121 |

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
![photo_2025-12-25_22-12-02](https://github.com/user-attachments/assets/c4af881c-0f8f-4073-81cb-887b12230d30)



### B. Load regulation

![photo_2025-12-25_22-12-10](https://github.com/user-attachments/assets/d1053a58-201c-4575-b7b0-97365c1552fc)
## SIMULATION USING PROTEUS

Build the Zener regulator circuit in Proteus using the 1N4735A, the series resistor and the load. Vary the input voltage (line regulation) and the load resistance (load regulation), and paste screenshots showing the meter readings.

### A. Line regulation – simulation

<img width="616" height="315" alt="Screenshot 2025-12-19 113310" src="https://github.com/user-attachments/assets/9f64cd5a-5c6d-459c-b46e-878d14b1aa4b" />


### B. Load regulation – simulation

<img width="602" height="322" alt="Screenshot 2025-12-19 113633" src="https://github.com/user-attachments/assets/b3d6f2cf-915c-4750-80f2-7cca86e74957" />

## TABULATION

### A. Line regulation (RL = ________ Ω, constant)

| S. No. | Input voltage Vin (V) | Output voltage Vo (V) |
|:---:|:---:|:---:|
| 1 |2 |1.33 |
| 2 |4 |2.67 |
| 3 |6 |4.00 |
| 4 |8 |5.33 |
| 5 |10 |5.60 |
| 6 |12 |5.60 |
| 7 |14 |5.60 |
| 8 |16 |5.60 |

### B. Load regulation (Vin = 17V, constant; VNL = 5.6 V)

| S. No. | Load resistance RL (Ω) | Output voltage Vo (V) |
|:---:|:---:|:---:|
| 1 |10 |1.55 |
| 2 |25 |3.40 |
| 3 |50 |5.60 |
| 4 |100 |5.60 |
| 5 |150 |5.60 |
| 6 |200 |5.60 |
| 7 |250 |5.60 |
| 8 |300 |5.60 |

## FORMULAE

- **% Line regulation = (ΔVo / ΔVin) × 100**
- **% Load regulation = (VNL − VFL) / VFL × 100**
- **Series resistance Rs = (Vin − Vz) / (Iz + IL)**

ΔVo – change in output voltage; ΔVin – change in input voltage; VNL – no-load output voltage; VFL – full-load output voltage; Vz – Zener voltage; Iz – Zener current; IL – load current.

## MODEL GRAPH

### A. Line regulation (Vin vs Vo)


<img width="1258" height="653" alt="image" src="https://github.com/user-attachments/assets/1e82adab-dade-429d-8d4f-db4ac1bea3c2" />

### B. Load regulation (RL vs Vo)
<img width="1173" height="653" alt="image" src="https://github.com/user-attachments/assets/6f4f650c-6ad8-4045-a9ac-e1be4ca51213" />


## RESULT

Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.
