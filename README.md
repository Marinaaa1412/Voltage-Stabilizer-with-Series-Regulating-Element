# Voltage-Stabilizer-with-Series-Regulating-Element

This repository contains the design and technical documentation for a linear voltage stabilizer project developed at the **National University of Science and Technology Politehnica Bucharest**.

---

## 1. Project Specifications
The design is based on the requirements for index **N = 21**.

| Parameter | Required Value | Calculated/Implemented |
| :--- | :--- | :--- |
| **Input Voltage ($V_{in}$)** | $37.8\text{V} - 42\text{V}$ | $42\text{V}$ (Max) |
| **Output Voltage ($V_{out}$)** | $10.5\text{V} - 21\text{V}$ | Adjustable via Potentiometer |
| **Load Resistance ($R_{load}$)** | $1050\,\Omega$ | Implemented via $R_{L1-L7}$ |
| **Current Limit ($I_{max}$)** | $0.4\text{A}$ | $0.387\text{A}$ |
| **Thermal Protection** | $100^\circ\text{C}$ | Implemented via Q8 |
| **Error Amp Gain** | $\ge 200$ | $\approx 1303.2$ |
| **Thermal Drift** | $< 2\text{mV}/^\circ\text{C}$ | $1.5\text{mV}/^\circ\text{C}$ |

---

## 2. Circuit Architecture
The system uses a negative feedback loop to maintain a constant output despite input or load disturbances.

### Functional Blocks:
* **Voltage Reference (REF):** Uses a BZX84-C5V6 Zener diode ($V_Z = 5.6\text{V}$).
* **Polarization Circuit:** Constant current source using PNP transistor Q1 and a 3V LED.
* **Error Amplifier (AE):** Differential pair (Q2, Q3) with a current mirror active load (Q4, Q5).
* **Series Control Element (ERS):** NPN power transistor Q7 (Type: QUD31C).
* **Negative Feedback Network (RRN):** Resistive divider ($R_{23}-R_{27}$ and Potentiometer $R_P$).

---

## 3. Protection Mechanisms
* **Overcurrent (CPSC):** Transistor Q9 monitors the voltage drop across the $0.47\,\Omega$ resistor network ($R_{18}-R_{21}$). If $I > 0.4\text{A}$, it reduces the base drive of Q7.
* **Overtemperature (CPST):** Q8 acts as a thermal sensor. It must be physically mounted near Q7 to ensure optimal thermal transfer. At $100^\circ\text{C}$, Q8 shunts the collector current of the error amplifier to shut down the output.

---

### Efficiency and Dissipation
* **Q7 Dissipation:** Calculated at approximately $1.1\text{W}$ under standard load, but designed to handle up to $15\text{W}$.
* **Visual Signaling:** Includes LED1 for input presence and LED2 for output status.



