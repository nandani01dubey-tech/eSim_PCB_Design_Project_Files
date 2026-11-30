# DRIVECORE: Four-Motor Driver Board with Encoder Feedback

**Author:** Nandani Dubey
**Programme:** FOSSEE eSim Semester Long Internship, Autumn 2026 (Task 7)
**Tool:** eSim 2.6

## Overview
A four-layer PCB that lets one Arduino Nano control four brushed DC motors
and read four quadrature encoders.

## Features
- 2x L293D H-bridge drivers (4 motor channels, PWM speed and direction control)
- 74HC595 shift register for the eight direction signals
- 12 V input with fuse, reverse-polarity diode and TVS clamp
- Switching 5 V supply with USB back-feed diode
- Encoder inputs for all four motors
- J6 expansion header

## PCB
- 4 layers: F.Cu (power), In1.Cu and In2.Cu (signals), B.Cu (GND)
- ERC 0, DRC 0, unconnected 0, schematic parity 0

## Folder structure
- `DRIVECORE_Project/`: eSim project files (schematic, PCB)
- `Report/`: detailed design report (PDF)
- `Proposal/`: project proposal (PDF)
- `Images/`: schematic, PCB, ERC, DRC and 3D screenshots

## How to open
Open `DRIVECORE_Project/DRIVECORE.kicad_pro` in eSim.
