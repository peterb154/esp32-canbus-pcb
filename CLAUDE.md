# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a KiCad PCB design project for an F-16 ESP32 interface panel (v3). The board provides power regulation, CAN bus interface, and breakout connectors for an ESP32-based avionics control panel.

## Key Components

- **U1 (SN65HVD230DR)**: CAN transceiver for CAN bus communication
- **U2 (TPS62902RPJR)**: Buck converter for voltage regulation (12V to 5V)
- **U3 (1µH inductor)**: Power supply filtering
- **U4 (AO3400A)**: N-channel MOSFET for switching applications
- **J11, J12**: Main 22-pin headers for ESP32 module connection
- **J5**: CAN termination jumper
- **J10**: 4-pin auxiliary connector

## Power Architecture

The board handles three voltage domains:
- **+12V**: Input power from aircraft systems
- **+5V**: Regulated output from buck converter
- **+3.3V**: From the ESP32 module, for the CAN transceiver
- **GND**: Common ground

Power nets use the `PWR_MED` netclass with 1.0mm track width for adequate current handling. The switching node (`SW_OUT`) uses the `SWITCHING` netclass.

## CAN Bus Configuration

CAN bus signals (`CAN_H`, `CAN_L`) use the `CAN` netclass with:
- 0.4mm track width
- 0.25mm clearance
- 120Ω termination resistor (R3)
- Optional termination via jumper J5

## KiCad Workflow Commands

### Design Rule Check (DRC)
Run DRC from KiCad PCB Editor: Tools → Design Rules Checker

### Generate Production Files
The project uses the Fabrication Toolkit plugin. Files are generated to `production/`:
```bash
# Production files are in: production/
# - F16-ESP32-panel-v3.zip (Gerbers for manufacturing)
# - bom.csv (Bill of Materials)
# - positions.csv (Component placement for assembly)
# - designators.csv (Reference designators)
```

To regenerate production files, use the Fabrication Toolkit plugin in KiCad PCB Editor (see `fabrication-toolkit-options.json` for settings).

### Export 3D Model
File → Export → STEP (outputs to `F16-ESP32-panel-v3.step`)

### Generate BOM
The BOM is configured to export as CSV with LCSC part numbers for PCB assembly services. From KiCad Schematic Editor: Tools → Generate BOM

## File Structure

- `F16-ESP32-panel-v3.kicad_pro`: Project settings including netclasses, design rules, and ERC/DRC configuration
- `F16-ESP32-panel-v3.kicad_sch`: Schematic design
- `F16-ESP32-panel-v3.kicad_pcb`: PCB layout
- `F16-ESP32-panel-v3.csv`: Current BOM export
- `production/`: Manufacturing output files (Gerbers, BOM, pick-and-place)
- `F16-ESP32-panel-v3-backups/`: Automatic KiCad backup files

## Design Constraints

- Minimum track width: 0.2mm (Default netclass)
- Minimum clearance: 0.2mm
- Via diameter: 0.6mm with 0.3mm drill
- Copper edge clearance: 0.5mm
- Board outline line width: 0.05mm
- Mounting holes: 4× M2.5 (2.7mm diameter)

## Netclass Assignments

- `Default`: Standard signals (0.2mm tracks)
- `PWR_MED`: Power rails +12V, +5V, GND (1.0mm tracks)
- `SWITCHING`: SW_OUT node (1.0mm tracks)
- `CAN`: CAN_H, CAN_L differential pair (0.4mm tracks)

## Manufacturing Notes

The design uses LCSC part numbers and is optimized for JLCPCB assembly:
- Most components are 0402 and 0805 SMD resistors and capacitors
- Through-hole headers for easy ESP32 module attachment
- Test points (J1-J4, J6-J9) for debugging power rails and signals
