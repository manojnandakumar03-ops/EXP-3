## EXPERIMENT NO. 3 – STAIRCASE WIRING

| **Name:** | Manoj N | **Reg. No.:** | 26000161|
|---|---|---|---|
| **Date:** | 28/11/2026 | **Batch / Section:** | 260DJ153 |

---

## AIM

To control the status of the given lamp by using two-way switches.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range / Type | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Incandescent lamp | 60 W | 1 No. |
| 2 | Lamp holder | Pendant type | 1 No. |
| 3 | SPDT switch | 230 V, 5 A | 2 Nos. |
| 4 | Wires | 1/18" | As required |
| 5 | PVC pipe | 1/4" | As required |
| 6 | Wooden board | — | 1 No. |
| 7 | Round block | — | 1 No. |
| 8 | Simulation software | Proteus Design Suite | 1 |

## THEORY

- A two-way switch is installed near the first step of the stairs. The other two-way switch is installed at the upper part where the stairs end.
- The light point is provided between the first and last stair at an adequate location and height. If the light is switched on by the lower switch, it can be switched off by the switch at the top, or vice versa.
- The circuit can also be used in places like a bedroom, where the person need not walk back to the place from where the light was switched on in order to switch it off.
- Two numbers of two-way switches are used for this purpose. The supply is given to the switch at the short-circuited (common) terminal.
- The connection to the light point is taken from the similar short-circuited (common) terminal of the second switch. The other two independent terminals of each switch are connected through cables.

## PROCEDURE

1. Place the accessories on the wiring board as per the circuit diagram.
2. Place the PVC pipe and insert two wires into the PVC pipe.
3. Take one wire; connect one end to the phase side and the other end to the middle (common) point of SPDT switch 1.
4. The upper point of SPDT switch 1 is connected to the lower point of SPDT switch 2.
5. The lower point of SPDT switch 1 is connected to the upper point of SPDT switch 2.
6. Another wire is taken through the PVC pipe, and the middle (common) point of SPDT switch 2 is connected to one end of the lamp holder.
7. The other end of the lamp holder is connected to the neutral line.
8. Screw the accessories on the board and switch on the supply.
9. Test the circuit for all possible combinations of switch positions.

## A. DIRECT CONNECTION

### Circuit diagram

<img width="660" height="382" alt="image" src="https://github.com/user-attachments/assets/7dcf49ae-bb42-4fe6-8b49-d93aa691c108" />


**Figure 1:** Staircase wiring – direct connection

### Tabulation 1: Truth table – direct connection
<img width="435" height="217" alt="image" src="https://github.com/user-attachments/assets/d8cb7606-31a6-4b7e-8ea8-9523f1b688b1" />
*Enter the switch position as UP / DOWN (or 1 / 0) and the lamp status as ON / OFF for each combination.*


## B. CROSS CONNECTION

### Circuit diagram
<img width="947" height="631" alt="image" src="https://github.com/user-attachments/assets/a68c39b1-485b-4d67-85f7-bd2583e9d887" />
<img width="435" height="217" alt="image" src="https://github.com/user-attachments/assets/d8cb7606-31a6-4b7e-8ea8-9523f1b688b1" />

**Figure 2:** Staircase wiring – cross connection

### Tabulation 2: Truth table – cross connection


<img width="447" height="246" alt="image" src="https://github.com/user-attachments/assets/74725818-d181-4d96-9f68-9c7756f7393f" />


## SIMULATION USING PROTEUS

Build both the direct and cross connection circuits in Proteus using an AC source, two SPDT switches and a lamp. Run the simulation for each switch combination and paste screenshots showing the lamp ON and OFF states.

### A. Direct connection – simulation
<img width="1006" height="391" alt="504651015-412ed66e-aa11-43f7-9b73-d3f792f28d3b" src="https://github.com/user-attachments/assets/d28295df-defb-4a82-b502-accdfc9d6da2" />


**Figure 3:** Proteus simulation – direct connection

### B. Cross connection – simulation

<img width="925" height="344" alt="504651304-0364a4aa-c55c-485d-872e-da49731fe807" src="https://github.com/user-attachments/assets/7442ba03-7183-4011-aca0-b84d414b6b26" />


**Figure 4:** Proteus simulation – cross connection

## RESULT

Thus, the staircase wiring was connected and tested for both direct and cross connections, and the lamp was controlled from two different places using two-way switches.
