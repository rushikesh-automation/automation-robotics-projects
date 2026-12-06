# Single Push Button Toggle Logic (RSLogix Micro)

A simple PLC ladder logic program to turn an output ON and OFF using a single push button, built without using any timers, counters, or one-shot (`ONS`) instructions. 

## Problem Statement
Normally, toggling a single output with one push button requires a counter or rising-edge instruction so the output doesn't flicker during continuous PLC scan cycles. In this project, the same toggle behavior is achieved using only basic `XIC`, `XIO`, `OTE` instructions and internal binary memory bits (`B3`).

## Addressing & Tags

| Address | Symbol | Description |
| :--- | :--- | :--- |
| `I:0/0` | `PUSH_BTN` | Input push button (Input 1) |
| `B3:0/0` | `SET_TRIGGER` | Memory bit to detect first press when output is OFF |
| `B3:0/1` | `RESET_INTERLOCK` | Memory bit to detect second press when output is ON |
| `O:0/0` | `OUTPUT_LOAD` | Output device (Lamp / Motor) |

## Logic Working (`LAD 2`)
1. **First Press (`I:0/0 = 1`):** Since `O:0/0` and `B3:0/1` are initially OFF, Rung 0000 energizes `B3:0/0`. This latches `O:0/0` ON in Rung 0002.
2. **Release (`I:0/0 = 0`):** `B3:0/0` turns OFF, while `O:0/0` stays latched through its parallel holding branch in Rung 0002.
3. **Second Press (`I:0/0 = 1`):** Because `O:0/0` is already ON and `B3:0/0` is OFF, Rung 0001 energizes `B3:0/1`. The normally closed contact of `B3:0/1` in Rung 0002 opens and breaks the latch, turning `O:0/0` OFF.

## Software Used
- **IDE:** RSLogix Micro Starter Lite
- **Simulator:** RSLogix Emulate 500 (`EMU500-1`)
- **Controller:** MicroLogix 1100 Series B (`Bul.1763`)

## Repository Files
- `PLC_SINGLE_BUTTON_TOGGLE.RSS` - RSLogix project file
- `single_button_toggle_ladder.pdf` - Printed PDF of the ladder diagram

---
**Rushikesh Pawar** | B.Tech Automation & Robotics Engineering
