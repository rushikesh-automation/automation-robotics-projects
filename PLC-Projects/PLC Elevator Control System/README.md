# 3-Floor Elevator Control System (PLC Ladder Logic)

A PLC ladder logic program written in **RSLogix Micro Starter Lite** to automate a 3-floor elevator (Ground, First, and Second Floor). The logic handles floor call latching, up/down hoist motor direction control with limit switch feedback, safety interlocking, and timed automatic door open/close cycles.

## Problem Statement
An elevator control system needs to remember floor call requests, move the cabin safely between floors without running the Up and Down contactors at the same time, stop accurately at the target floor limit switch, and keep the door open for a fixed time before closing.

## Hardware & Software Setup
- **Programming Software:** RSLogix Micro Starter Lite
- **Simulator:** RSLogix Emulate 500
- **PLC Controller:** Allen-Bradley MicroLogix 1100 Series B (`Bul.1763`)

## I/O & Memory Addressing

### Inputs
| Address | Symbol | Description |
| :--- | :--- | :--- |
| `I:0/0` | `START` | Main system start push button |
| `I:0/1` | `STOP` | Main system stop push button (NC) |
| `I:0/2` | `GF` | Ground Floor call push button |
| `I:0/3` | `GFL` | Ground Floor limit switch |
| `I:0/4` | `FF` | First Floor call push button |
| `I:0/5` | `FFL` | First Floor limit switch |
| `I:0/6` | `SF` | Second Floor call push button |
| `I:0/7` | `SFL` | Second Floor limit switch |

### Outputs & Timer
| Address | Symbol | Description |
| :--- | :--- | :--- |
| `O:0/0` | `DOWN_MOTOR` | Main hoist motor down/reverse contactor |
| `O:0/1` | `UP_MOTOR` | Main hoist motor up/forward contactor |
| `O:0/2` | `OPEN_DOOR_MOTOR` | Elevator door open motor output |
| `O:0/3` | `CLOSE_DOOR_MOTOR` | Elevator door close motor output |
| `T4:0` | `DOOR_TIMER` | On-delay timer (`20 s` preset, `1.0 s` time base) for door open hold time |

### Internal Binary Bits (`B3:0`)
| Address | Symbol | Description |
| :--- | :--- | :--- |
| `B3:0/0` | `MAIN_L` | Master system run latch |
| `B3:0/1` – `B3:0/3` | `GF_LATCH`, `FF_LATCH`, `SF_LATCH` | Floor call request latches (Ground, First, Second) |
| `B3:0/4` – `B3:0/5` | `DM_LOGIC_1`, `DM_LOGIC_2` | Downward travel condition flags |
| `B3:0/6` – `B3:0/7` | `UM_LOGIC_1`, `UM_LOGIC_2` | Upward travel condition flags |
| `B3:0/8` – `B3:0/10` | `GF_OD_LOGIC`, `FF_OD_LOGIC`, `SF_OD_LATCH` | Floor arrival open-door trigger bits |
| `B3:0/12` – `B3:0/14` | `GF_LATCH1`, `FF_LATCH1`, `SF_LATCH1` | Carry-forward memory bits used to confirm floor arrival |

## Ladder Logic Working (`LAD 2` – 20 Rungs)

1. **Master Start/Stop Latch (`Rung 0000`):**
   Pressing `START` (`I:0/0`) energizes and latches `MAIN_L` (`B3:0/0`). Pressing `STOP` (`I:0/1`) unlatches `MAIN_L` and disables the entire elevator sequence.

2. **Floor Call Latching & Timer Reset (`Rungs 0001 – 0003`):**
   - Pressing `GF` (`I:0/2`), `FF` (`I:0/4`), or `SF` (`I:0/6`) latches the respective floor call bit (`GF_LATCH`, `FF_LATCH`, or `SF_LATCH`).
   - Each call latch stays held until the cabin reaches that floor's limit switch (`GFL`, `FFL`, or `SFL`), which breaks the latch.
   - A new floor call also triggers a `RES` instruction on `DOOR_TIMER` (`T4:0`) so the door timer resets cleanly for the next cycle.

3. **Downward Hoist Motor Control (`Rungs 0004 – 0006`):**
   - `DM_LOGIC_1` (`B3:0/4`) sets when Ground Floor (`GF_LATCH`) is called while the cabin is at the Second Floor (`SFL`) or First Floor (`FFL`).
   - `DM_LOGIC_2` (`B3:0/5`) sets when First Floor (`FF_LATCH`) is called while the cabin is above it at the Second Floor (`SFL`).
   - Either condition energizes `DOWN_MOTOR` (`O:0/0`) until the destination limit switch (`GFL` or `FFL`) opens the rung.

4. **Upward Hoist Motor Control (`Rungs 0007 – 0009`):**
   - `UM_LOGIC_1` (`B3:0/6`) sets when Second Floor (`SF_LATCH`) is called while the cabin is at the Ground Floor (`GFL`) or First Floor (`FFL`).
   - `UM_LOGIC_2` (`B3:0/7`) sets when First Floor (`FF_LATCH`) is called while the cabin is below it at the Ground Floor (`GFL`).
   - Either condition energizes `UP_MOTOR` (`O:0/1`) until the target floor limit switch (`SFL` or `FFL`) is reached.

5. **Floor Arrival Detection & Carry-Forward Latches (`Rungs 0010 – 0015`):**
   - `GF_LATCH1`, `FF_LATCH1`, and `SF_LATCH1` retain the active call state across the scan cycle as the cabin reaches the floor limit switch (`GFL`, `FFL`, `SFL`).
   - Once the cabin stops at the requested floor (and `CLOSE_DOOR_MOTOR` is off), the corresponding open-door logic bit (`GF_OD_LOGIC`, `FF_OD_LOGIC`, or `SF_OD_LATCH`) turns ON.

6. **Automatic Door Open/Close & 20-Second Timer (`Rungs 0016 – 0018`):**
   - **Door Open (`Rung 0016`):** Any floor open-door bit energizes and latches `OPEN_DOOR_MOTOR` (`O:0/2`), interlocked with `XIO UP_MOTOR` (`O:0/1`) and `XIO DOWN_MOTOR` (`O:0/0`) so the door cannot open while the cabin is moving.
   - **20-Second Hold Timer (`Rung 0017`):** When `OPEN_DOOR_MOTOR` turns ON, `DOOR_TIMER` (`T4:0`) counts up to `20 seconds`. Once `T4:0/DN` goes high, it unlatches `OPEN_DOOR_MOTOR`.
   - **Door Close (`Rung 0018`):** Whenever `MAIN_L` is active and `OPEN_DOOR_MOTOR` is OFF, `CLOSE_DOOR_MOTOR` (`O:0/3`) keeps the door closed.

7. **End of Scan (`Rung 0019`):**
   Marks the end of the `LAD 2` program scan.

## Repository Files
- `elevator.RSS` - RSLogix Micro ladder logic project file
- `elevator.pdf` - Exported ladder diagram and project report

---
**Rushikesh Pawar** | B.Tech Automation & Robotics Engineering
