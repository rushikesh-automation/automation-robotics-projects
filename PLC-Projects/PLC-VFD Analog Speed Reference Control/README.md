# PLC-Controlled VFD Speed & Direction Control

This project interfaces an **Allen-Bradley MicroLogix 1100 PLC** with a **Danfoss VLT Micro Drive FC 51** to control a 3-phase induction motor's start/stop, forward/reverse direction, and speed reference.

## Objective
To automate motor start/stop, direction reversal with interlocking, and remote speed control through PLC outputs instead of operating the VFD manually from its local keypad.

## Hardware & Software Used
- **PLC:** Allen-Bradley MicroLogix 1100 Series B (`Bul.1763`)
- **Programming Software:** RSLogix Micro Starter Lite
- **VFD:** Danfoss VLT Micro Drive FC 51 (with LCP 12 keypad)
- **Drive Mode:** `Auto On` (External terminal control)

## Danfoss FC 51 VFD Parameters
The drive was configured in **Setup 1** with **Auto On** enabled so it takes run/stop and speed reference commands from the control terminals:

| Parameter | Description | Value Set | Purpose |
| :--- | :--- | :--- | :--- |
| `3-15` | Reference Resource 1 | `[1]` (Analog Input 53) | Sets Terminal 53 (`0–10 V`) as the speed reference source |
| `3-02` | Minimum Reference | `0.00 Hz` | Minimum frequency reference |
| `3-03` | Maximum Reference | `50.00 Hz` | Maximum frequency reference (rated motor frequency) |
| `3-41` | Ramp 1 Ramp-up Time | `3.00 s` | Acceleration time from `0` to `50 Hz` |
| `3-42` | Ramp 1 Ramp-down Time | `3.00 s` | Deceleration time from `50` to `0 Hz` |
| `5-10` | Terminal 18 Digital Input | `[8]` Start | Starts motor when `24 V DC` is applied |
| `5-11` | Terminal 19 Digital Input | `[10]` Reversing | Reverses motor rotation direction |
| `5-12` | Terminal 27 Digital Input | `[1]` Reset | Fault reset input |
| `5-15` | Terminal 33 Digital Input | `[16]` Preset Ref Bit 0 | Preset speed selection bit |
| `6-19` | Terminal 53 Mode | `[0]` Voltage Mode | Configures Terminal 53 for `0–10 V` input |

## VFD Control Terminal Wiring
- **Terminal `12` (`+24 V OUT`):** Common `24 V DC` supply wired to the PLC relay output common
- **Terminal `18` (`D IN`):** Start / Forward command from PLC output
- **Terminal `19` (`D IN`):** Reverse direction command from PLC output
- **Terminal `27` & `33` (`D IN`):** Reset and preset speed digital inputs
- **Terminal `53` (`A IN`) & `55` (`GND`):** `0–10 V` analog speed reference and ground

## Ladder Logic Working (`LAD 2`)
1. **Start / Stop Control:** Pressing Start latches the main run coil; pressing Stop breaks the latch and stops the motor.
2. **Forward / Reverse Interlock:** Normally closed (`XIO`) interlock contacts are used in both direction rungs so Forward (`Terminal 18`) and Reverse (`Terminal 19`) cannot turn ON together.
3. **Speed Control:** PLC outputs switch the VFD reference/preset terminals to vary motor speed during operation.

## Hardware Setup
![Danfoss FC 51 VFD Setup](vfd_fc51_setup.jpg)

## Files Included
- `plc_vfd_speed_control.RSS` - RSLogix Micro ladder logic program
- `plc_vfd_speed_control.pdf` - Exported ladder diagram PDF
- `vfd_fc51_setup.jpg` - Photo of the Danfoss FC 51 VFD showing parameter `3-15` (`[1]`) and control wiring

---
**Rushikesh Pawar** | B.Tech Automation & Robotics Engineering
