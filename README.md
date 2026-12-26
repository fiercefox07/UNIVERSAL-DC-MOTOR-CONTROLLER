# Universal DC Motor Controller
### Smart Wireless Sliding Gate Automation System

## Overview
A 24V, 500W embedded motor controller designed for sliding gate automation, integrating wireless communication, Ethernet-based dashboard control, motor control, sensor feedback, and power management.

The system uses an RP2350 microcontroller as its main controller and supports LoRa-based remote operation and Ethernet connectivity through the W5500.

## Key Features
- **Wireless Control:** SX1276-based LoRa remote communication.
- **Dashboard Control:** Ethernet connectivity using the W5500.
- **Motor Control:** PWM-based H-Bridge motor drive.
- **Position Feedback:** Hall sensor integration.
- **Obstacle Detection:** IR sensor-based safety mechanism.
- **Clutch Control:** Electromagnetic clutch interfacing.
- **Power Management:** Buck converters, LDOs, and regulated power rails.
- **Circuit Protection:** TVS diodes and transient protection.
- **Custom Hardware:** Two-layer mixed-signal PCB design.

## Hardware Components
| Component | Function |
|---|---|
| RP2350 | Main microcontroller |
| SX1276 | LoRa communication |
| W5500 | Ethernet controller |
| MOSFET H-Bridge | Motor driving |
| Gate Driver | MOSFET switching |
| Hall Sensors | Position feedback |
| IR Sensors | Obstacle detection |

## Engineering Work
- System architecture and component selection.
- Schematic design and circuit development.
- Power supply and protection circuit design.
- RF circuit and antenna interface design.
- Mixed-signal PCB layout and routing.
- ERC/DRC verification.
- BOM preparation and Gerber generation.

## Development Status
Hardware schematic and PCB design completed. Firmware development, hardware validation, and system integration are ongoing.

## Technologies
RP2350 | SX1276 LoRa | W5500 Ethernet | SPI | PWM | KiCad | Power Electronics | PCB Design

## Project Objective
To develop a reliable, modular embedded motor controller integrating wireless operation, network-based monitoring, motor control, and safety mechanisms.