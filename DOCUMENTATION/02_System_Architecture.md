# System Architecture

## 1. Overview

The Universal DC Motor Controller is designed around the RP2350 microcontroller, which acts as the central processing unit of the system. It coordinates wireless communication, Ethernet connectivity, motor operation, sensor feedback, and power management.

The architecture is divided into multiple functional subsystems to provide modularity, reliable operation, and ease of hardware development.

## 2. Overall System Architecture

The major functional blocks are:

1. Main Microcontroller – RP2350
2. LoRa Wireless Communication – SX1276
3. Ethernet Communication – W5500
4. Motor Driver – MOSFET-based H-Bridge
5. Power Management and Protection
6. Sensor Interface – Hall Sensors and IR Sensors
7. Electromagnetic Clutch Control

## 3. Functional Block Description

### 3.1 Main Controller – RP2350

The RP2350 acts as the central controller. It interfaces with the LoRa transceiver and Ethernet controller through SPI communication and manages motor control signals, sensor inputs, and other peripheral operations.

### 3.2 LoRa Wireless Communication

The SX1276 LoRa transceiver provides wireless communication between the handheld remote and the main controller. The remote is intended to send gate operation commands such as OPEN, CLOSE, and STOP.

### 3.3 Ethernet Communication

The W5500 Ethernet controller provides network connectivity through an SPI interface with the RP2350. It is intended to support a web-based dashboard for gate control and status monitoring.

### 3.4 Motor Driver

The motor-driving section uses a MOSFET-based H-Bridge topology to control the direction and speed of the brushed DC motor.

PWM signals from the microcontroller are used for motor speed control, while direction signals determine the motor's rotation.

### 3.5 Sensor Interface

The controller incorporates sensor interfaces for feedback and safety functions.

- Hall Sensors: Provide gate position or movement feedback.
- IR Sensors: Detect obstacles in the gate's operating path.

### 3.6 Power Management

The power management section converts the incoming 24V DC supply into the required regulated voltage rails for the microcontroller, communication modules, and supporting circuits.

Protection circuits are included to improve system reliability against electrical transients and supply-related disturbances.

### 3.7 Electromagnetic Clutch

An electromagnetic clutch interface is included to control the mechanical engagement mechanism as required by the gate system.

## 4. System Operation

The intended system operation is as follows:

1. The user provides a command through the LoRa remote or Ethernet dashboard.
2. The RP2350 receives and processes the command.
3. The controller generates the required motor control signals.
4. The H-Bridge drives the DC motor in the requested direction.
5. Hall sensors provide position or movement feedback.
6. IR sensors provide obstacle detection input.
7. The controller uses the available feedback to manage gate operation and safety responses.

## 5. Hardware Interface Summary

| Subsystem | Interface | Main Controller |
|---|---|---|
| SX1276 LoRa | SPI | RP2350 |
| W5500 Ethernet | SPI | RP2350 |
| Motor Driver | PWM and GPIO | RP2350 |
| Hall Sensors | GPIO / Sensor Input | RP2350 |
| IR Sensors | GPIO / Sensor Input | RP2350 |
| Clutch Control | GPIO / Driver Interface | RP2350 |
| Power Management | Regulated Power Rails | All Subsystems |

## 6. Design Approach

The system follows a modular hardware architecture in which communication, motor driving, sensing, and power management are organized into separate functional sections.

This approach simplifies hardware development, debugging, maintenance, and future expansion.