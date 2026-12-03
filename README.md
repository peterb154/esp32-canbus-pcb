# F-16 ESP32 Panel v3

An ESP32-based interface panel PCB designed for F-16 flight simulator control systems. This board provides power regulation, CAN bus communication, and standardized connectors for integrating ESP32 modules into avionics control panels.

## Features

- **Power Regulation**: 12V to 5V buck converter (TPS62902RPJR) for the ESP32, backlighting and panel
- **CAN Bus Interface**: Integrated SN65HVD230DR CAN transceiver with optional 120Ω termination
- **ESP32 Breakout**: Dual 22-pin headers for direct ESP32 DevKit mounting
- **Switching Control**: N-channel MOSFET for driving external loads
- **Test Points**: Multiple test points for power rails and critical signals
- **Compact Design**: Optimized for panel-mount applications with M2.5 mounting holes

## Hardware Specifications

### Power Supply
- **Input Voltage**: +12V (aircraft power)
- **Output Voltage**: +5V (the CAN transceiver's +3.3V comes from the ESP32 module)
- **Buck Converter**: TPS62902RPJR (up to 2A output)
- **Inductor**: 1µH power inductor

### CAN Bus
- **Transceiver**: SN65HVD230DR (3.3V)
- **Termination**: Switchable 120Ω via jumper J5
- **Differential Pairs**: CAN_H and CAN_L with controlled impedance routing

### Connectors
- **J11, J12**: 2× 22-pin headers (ESP32 module interface)
- **J10**: 4-pin auxiliary connector
- **J5**: 2-pin CAN termination jumper
- **J1-J4**: Power test points (3.0mm)
- **J6-J9**: Signal test points (2.0mm)

### Physical
- **Mounting**: 4× M2.5 holes
- **PCB**: 2-layer design
- **Min Track Width**: 0.2mm (0.4mm for CAN, 1.0mm for power)

## Getting Started

### Prerequisites
- KiCad 8.0 or later
- (Optional) Fabrication Toolkit plugin for generating production files

### Opening the Project
1. Clone or download this repository
2. Open KiCad
3. Open the project file: `F16-ESP32-panel-v3.kicad_pro`
4. Open the schematic: `F16-ESP32-panel-v3.kicad_sch`
5. Open the PCB layout: `F16-ESP32-panel-v3.kicad_pcb`

## Manufacturing

This board is designed for fabrication with JLCPCB or similar PCB assembly services.

### Production Files
Pre-generated manufacturing files are available in the `production/` directory:
- **Gerbers**: `F16-ESP32-panel-v3.zip`
- **Bill of Materials**: `bom.csv` (with LCSC part numbers)
- **Pick-and-place**: `positions.csv`
- **Component designators**: `designators.csv`

### PCB Specifications
- **Layers**: 2 (Top + Bottom)
- **Board Thickness**: Standard (1.6mm)
- **Copper Weight**: 1oz
- **Surface Finish**: HASL or ENIG recommended
- **Solder Mask**: Any color
- **Silkscreen**: White recommended for readability

### Assembly Notes
- SMD components are 0402 and 0805 packages (hand-solderable with care)
- Through-hole headers for ESP32 mounting
- All components have LCSC part numbers for easy ordering
- Test points aid in quality control and debugging

## Bill of Materials

| Qty | Reference | Value | Package | LCSC Part # | Description |
|-----|-----------|-------|---------|-------------|-------------|
| 1 | U1 | SN65HVD230DR | SOIC-8 | C12084 | CAN Transceiver |
| 1 | U2 | TPS62902RPJR | VQFN-9 | C2870154 | Buck Converter |
| 1 | U3 | 1µH | SMD Inductor | C315718 | Power Inductor |
| 1 | U4 | AO3400A | SOT-23 | C347475 | N-channel MOSFET |
| 1 | C1 | 10µF | 0805 | C15850 | Ceramic Capacitor |
| 1 | C2 | 100nF | 0805 | C49678 | Ceramic Capacitor |
| 1 | C3 | 22µF | 0805 | C45783 | Ceramic Capacitor |
| 2 | R1, R2 | 76.8kΩ | 0402 | C26987 | Resistor |
| 1 | R3 | 120Ω | 0805 | C17437 | CAN Termination |
| 1 | R4 | 10kΩ | 0402 | C25744 | Resistor |
| 1 | R5 | 47Ω | 0603 | C23182 | Resistor |
| 1 | R6 | 100kΩ | 0402 | C25741 | Resistor |
| 2 | J11, J12 | 22-pin Header | 2.54mm | - | ESP32 Socket |
| 1 | J10 | 4-pin Header | 2.54mm | - | Auxiliary Connector |
| 1 | J5 | 2-pin Header | 2.54mm | - | CAN Term Jumper |

Complete BOM with datasheets available in `F16-ESP32-panel-v3.csv`.

## Usage

### Power Connection
1. Connect +12V input to designated power pins
2. Ensure proper ground connection
3. Board will regulate to +5V for the ESP32

### ESP32 Installation
1. Insert ESP32 DevKit module into J11 and J12 headers
2. Ensure correct orientation (refer to silkscreen markings)
3. Power up and verify voltage rails using test points

### CAN Bus Setup
1. Connect CAN_H and CAN_L to your CAN network
2. Install jumper on J5 if this is an end node (enables 120Ω termination)
3. Remove jumper for mid-network nodes

### Switching Output
The MOSFET (U4) can drive external loads. Check schematic for connection details and current limits.

## Project Structure

```
F16-ESP32-panel-v3/
├── F16-ESP32-panel-v3.kicad_pro    # Project settings
├── F16-ESP32-panel-v3.kicad_sch    # Schematic
├── F16-ESP32-panel-v3.kicad_pcb    # PCB layout
├── F16-ESP32-panel-v3.csv          # BOM export
├── F16-ESP32-panel-v3.step         # 3D model
├── production/                      # Manufacturing files
│   ├── F16-ESP32-panel-v3.zip      # Gerbers
│   ├── bom.csv                     # Assembly BOM
│   ├── positions.csv               # Pick-and-place
│   └── designators.csv             # Reference designators
├── fabrication-toolkit-options.json # Fab plugin settings
├── CLAUDE.md                        # AI development guide
└── README.md                        # This file
```

## Version History

- **v3**: Current version
  - Improved power regulation with TPS62902RPJR
  - Enhanced CAN bus routing
  - Optimized for JLCPCB assembly

## License

© 2025 Brian Peterson. Licensed under the CERN Open Hardware Licence Version 2 - Permissive ([CERN-OHL-P-2.0](LICENSE)).

Component footprints and symbols from the KiCad and JLCPCB/LCSC libraries keep their own terms.

## Safety Notice

⚠️ This board is designed for flight simulator and hobbyist applications. It is NOT certified for use in actual aircraft. Always follow proper electrical safety practices when working with 12V systems.

## Contributing

This is a personal project. Feel free to fork and adapt for your own use.
