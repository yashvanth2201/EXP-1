## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:YASHVANTH B** |  | **Reg. No.:26012368** |  |
|---|---|---|---|
| **Date:16/09/2026** | | **Batch / Section:26ODJ121** | |

---

## AIM

a. To verify Kirchhoff's Voltage Law (KVL) for the given circuit.

b. To verify Kirchhoff's Current Law (KCL) for the given circuit.

## APPARATUS REQUIRED

| S. No. | Component | Range / Rating | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Resistor | 1 kΩ | 3 |
| 2 | DC Voltmeter | 0–30 V | 3 |
| 3 | DC Ammeter | 0–0.2 A | 3 |
| 4 | Breadboard | — | 1 |
| 5 | Regulated Power Supply (RPS) | 0–30 V | 1 |
| 6 | Connecting wires | As required | As required |
| 7 | Simulation software | Proteus Design Suite | 1 |

## THEORY

**Kirchhoff's Voltage Law (KVL):** The algebraic sum of all voltage rises and voltage drops around any closed loop in an electrical circuit is zero.

**Kirchhoff's Current Law (KCL):** The algebraic sum of currents at any node is zero. In other words, the total current entering a node is equal to the total current leaving the node.

## PROCEDURE

### A. Verification of KVL

1. Connect the circuit as shown in the KVL circuit diagram.
2. Ensure that the RPS output is set to zero volts before switching it on.
3. Check that all meters are correctly connected and set to their zero positions.
4. Switch on the RPS and gradually set the required input voltage within the specified range.
5. Measure and record the voltage across each resistor using the voltmeters.
6. Repeat the measurements for different input-voltage values and tabulate the readings.

### B. Verification of KCL

7. Connect the circuit as shown in the KCL circuit diagram.
8. Ensure that the RPS output is set to zero volts before switching it on.
9. Check that all meters are correctly connected and set to their zero positions.
10. Switch on the RPS and gradually set the required input voltage within the specified range.
11. Measure and record the current in each branch using the ammeters.
12. Repeat the measurements for different input-voltage values and tabulate the readings.

## CIRCUIT DIAGRAMS

### A. KVL circuit diagram

<img width="1600" height="550" alt="kvldiagram" src="https://github.com/user-attachments/assets/98aae304-12bc-4a3b-9a4b-5593c3f9fd87" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="1600" height="650" alt="kcldiagram" src="https://github.com/user-attachments/assets/a961bdea-56f3-4803-a238-5a1522e64d7e" />


**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="1920" height="1080" alt="kvlproteus" src="https://github.com/user-attachments/assets/cc68ef57-82ce-487c-ae5b-9c63f8df5dee" />


**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="1920" height="1080" alt="kclproteus" src="https://github.com/user-attachments/assets/a0b0b12e-475d-4c50-ab03-07a03d19be21" />


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

<img width="1454" height="394" alt="kvltable" src="https://github.com/user-attachments/assets/8642d725-a3c0-4346-bc64-0feef4a675ef" />


### B. KCL – Current measurements

<img width="1600" height="417" alt="kcltable" src="https://github.com/user-attachments/assets/b5e1fabd-e537-4b08-b4f8-776a4f5a070a" />


## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="1600" height="1523" alt="kvlcalculations" src="https://github.com/user-attachments/assets/a24ea52f-a82a-4503-a7d3-d3fd8ee5c763" />


**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="1524" height="1600" alt="kclcalculations" src="https://github.com/user-attachments/assets/914d52cd-1681-41f9-9337-6f8374824e9c" />


**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
