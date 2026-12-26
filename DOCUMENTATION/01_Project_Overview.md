# Project Overview

## 1. Introduction

The Universal DC Motor Controller is an embedded control system designed for smart sliding gate automation. The system is intended to operate a 24V, 500W DC motor with wireless remote control, Ethernet connectivity, position feedback, and safety mechanisms.

The controller uses an RP2350 microcontroller as its main processing unit, integrating LoRa communication, Ethernet networking, motor-driving circuitry, and sensor interfaces.

## 2. Project Objectives

- Develop a universal DC motor control platform.
- Enable wireless operation through LoRa communication.
- Provide Ethernet connectivity for network-based control and monitoring.
- Implement PWM-based motor speed and direction control.
- Integrate Hall sensors for position feedback.
- Incorporate IR sensors for obstacle detection.
- Design a compact custom PCB integrating the required hardware.

## 3. System Specifications

| Parameter | Specification |
|---|---|
| Application | Sliding gate automation |
| Motor Type | Brushed DC motor |
| Operating Voltage | 24V DC |
| Motor Power | 500W |
| Main Controller | RP2350 |
| Wireless Communication | SX1276 LoRa |
| Ethernet Controller | W5500 |
| Motor Driver | MOSFET-based H-Bridge |
| PCB | Custom 2-layer PCB |

## 4. Major Subsystems

1. Main Microcontroller
2. LoRa Wireless Communication
3. Ethernet Communication
4. Motor Driver
5. Power Management and Protection
6. Sensor Interface
7. Electromagnetic Clutch Control

## 5. Development Status

The system architecture, component selection, schematic design, and PCB layout have been completed. Firmware development, hardware validation, and system integration are subsequent development activities.