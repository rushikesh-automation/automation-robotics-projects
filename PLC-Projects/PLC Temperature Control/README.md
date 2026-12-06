# PLC Temperature Control (Cooler & Heater Automation)

A PLC ladder logic program built in **RSLogix Micro Starter Lite** to monitor process temperature through an analog input module and automatically control a cooler and heater relay based on predefined temperature setpoints.

## Problem Statement
In industrial heating and cooling systems, process temperature must stay within a safe operating band without manual switching. This program reads a raw analog signal from a temperature sensor, scales it into `0–100°C`, and switches a **Cooler Relay** ON above `80°C` or a **Heater Relay** ON below `40°C`, while preventing both outputs from turning ON at the same time.

## Hardware & Software Setup
- **Programming Software:** RSLogix Micro Starter Lite
- **Simulator:** RSLogix Emulate 500
- **PLC Controller:** Allen-Bradley MicroLogix 1100 Series B (`Bul.1763`)
- **Analog Expansion Module:** `1762-IF2OF2` (2-Channel Analog Input / 2-Channel Analog Output)

## Addressing & Tags

| Address | Symbol | Data Type | Description |
| :--- | :--- | :--- | :--- |
| `I:1.0` | `RAW_TEMP_IN` | Analog Input | Raw analog temperature input from Slot 1 (`0` to `32696`) |
| `N7:0` | `SCALED_TEMP` | Integer | Scaled temperature value (`0` to `100` °C) |
| `B3:0/0` | `LOW_TEMP_FLAG` | Binary | Internal flag energized when temperature drops below `40°C` |
| `B3:0/1` | `HIGH_TEMP_FLAG` | Binary | Internal flag energized when temperature rises above `80°C` |
| `O:0/0` | `COOLER_OUT` | Digital Output | Cooler relay output (turns ON when temperature > `80°C`) |
| `O:0/1` | `HEATER_OUT` | Digital Output | Heater relay output (turns ON when temperature < `40°C`) |

## Logic Working (`LAD 2` - 6 Rungs)
1. **Rung 0000 (Analog Scaling):** Uses the `SCP` (Scale with Parameters) instruction to convert the raw analog input `I:1.0` (`0–32696`) into a readable temperature scale `0–100°C` stored in integer register `N7:0`.
2. **Rung 0001 (Low Temperature Detection):** Compares `N7:0` against `40` using a `LES` (Less Than) block. If `N7:0 < 40`, internal bit `B3:0/0` (`LOW_TEMP_FLAG`) turns ON.
3. **Rung 0002 (High Temperature Detection):** Compares `N7:0` against `80` using a `GRT` (Greater Than) block. If `N7:0 > 80`, internal bit `B3:0/1` (`HIGH_TEMP_FLAG`) turns ON.
4. **Rung 0003 (Cooler Output Control):** Energizes `O:0/0` (`COOLER_OUT`) when `B3:0/1` (`HIGH_TEMP_FLAG`) is ON, interlocked with `XIO B3:0/0` so the cooler stays OFF during low-temperature conditions.
5. **Rung 0004 (Heater Output Control):** Energizes `O:0/1` (`HEATER_OUT`) when `B3:0/0` (`LOW_TEMP_FLAG`) is ON, interlocked with `XIO B3:0/1` so the heater stays OFF during high-temperature conditions.
6. **Rung 0005 (End):** Marks the end of the `LAD 2` main program scan.

## Operating Summary

| Temperature Range (`N7:0`) | `LOW_TEMP_FLAG` (`B3:0/0`) | `HIGH_TEMP_FLAG` (`B3:0/1`) | `COOLER_OUT` (`O:0/0`) | `HEATER_OUT` (`O:0/1`) | System State |
| :--- | :---: | :---: | :---: | :---: | :--- |
| `< 40°C` | `1` | `0` | **OFF** | **ON** | Heating active |
| `40°C – 80°C` | `0` | `0` | **OFF** | **OFF** | Normal operating band (Idle) |
| `> 80°C` | `0` | `1` | **ON** | **OFF** | Cooling active |

## Repository Files
- `plc_temperature_control.RSS` - RSLogix Micro ladder logic project file
- `plc_temperature_control.pdf` - Exported RSLogix project report and ladder diagram

---
**Rushikesh Pawar** | B.Tech Automation & Robotics Engineering
