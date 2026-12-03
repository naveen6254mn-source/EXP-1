## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:NAVEEN M** |  | **Reg. No.:212225230197** |  |
|---|---|---|---|
| **Date:27/10/2026** | | **Batch / Section:** | |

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

<img width="1600" height="1204" alt="image" src="https://github.com/user-attachments/assets/a2fc8d5c-e4be-4da4-895d-f7be1eff9191" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="1600" height="1204" alt="image" src="https://github.com/user-attachments/assets/a2aacff6-a2df-4a7a-9984-2a6e34084925" />


**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="1265" height="726" alt="Screenshot 2026-10-27 155600" src="https://github.com/user-attachments/assets/bf32701a-1d34-4b64-8c08-71a2a73a7c1f" />



### B. KCL simulation

![Uploading Screenshot 2026-10-27 161224.png…]()



## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

<img width="1600" height="785" alt="image" src="https://github.com/user-attachments/assets/7703be6d-5411-47d9-b847-34fde16ff64d" />


### B. KCL – Current measurements

<img width="1600" height="687" alt="image" src="https://github.com/user-attachments/assets/6a1bac44-7add-488f-a160-347a8cb0a052" />


## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="1536" height="1501" alt="image" src="https://github.com/user-attachments/assets/98bc9850-e10e-4f90-b3d3-4df36e7a86bd" />


**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.



**Figure 6:** KCL calculation


<img width="1526" height="1055" alt="image" src="https://github.com/user-attachments/assets/a6b970ca-fefe-4cb4-8251-3178c383e2b5" />


<img width="1314" height="1600" alt="image" src="https://github.com/user-attachments/assets/c65a9944-a2e7-4333-950b-b72339afc384" />


## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
