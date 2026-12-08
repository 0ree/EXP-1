<img width="1397" height="746" alt="image" src="https://github.com/user-attachments/assets/598f8fb7-30cb-4397-af66-261604cd9af8" />## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** | Preetish R E | **Reg. No.:** | 26016792 |
|---|---|---|---|
| **Date:** | 05/12/26 | **Batch / Section:** | 26ODJ121|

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

<img width="487" height="386" alt="image" src="https://github.com/user-attachments/assets/42f0ca85-1e45-44af-8de2-acfffe1651a4" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="472" height="392" alt="image" src="https://github.com/user-attachments/assets/c2c8fb1b-2a3f-4523-9729-bb140f40d0fa" />


**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="1310" height="772" alt="image" src="https://github.com/user-attachments/assets/d3b71ad0-aa2d-4db9-8d41-4aee10f12e69" />


**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation
<img width="1397" height="746" alt="image" src="https://github.com/user-attachments/assets/d14b5f14-b166-4f4d-8980-babe0d23d823" />


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

<img width="932" height="303" alt="image" src="https://github.com/user-attachments/assets/c007d086-90a3-4792-ac13-81f01c832b50" />


### B. KCL – Current measurements

<img width="690" height="283" alt="image" src="https://github.com/user-attachments/assets/68472922-9f60-49e9-a3a2-a416999a4612" />

## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="566" height="297" alt="image" src="https://github.com/user-attachments/assets/a1aef6f1-38b0-45df-8b2b-2082c3421673" />


**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="550" height="417" alt="image" src="https://github.com/user-attachments/assets/5e992c60-77cb-4ed1-9bd3-e881bee2f608" />

<img width="551" height="130" alt="image" src="https://github.com/user-attachments/assets/be53c64d-83a3-453a-af79-dce3be713261" />

**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
