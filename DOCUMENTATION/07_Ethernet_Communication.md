# Ethernet Communication

## 1. Overview

The Ethernet section provides wired network connectivity to the Universal DC Motor Controller.

It uses the W5500 Ethernet controller to interface the RP2350 with an Ethernet network.

The intended application includes network-based gate operation and status monitoring through a dashboard.

## 2. Ethernet Controller

### W5500 https://www.lcsc.com/product-detail/C32843.html

| Parameter | Details |
|---|---|
| Reference | U6 |
| Part Number | W5500 |
| Manufacturer | WIZnet |
| Interface | SPI |
| Function | Ethernet controller |

The W5500 provides Ethernet connectivity and an integrated hardware TCP/IP stack.

It communicates with the RP2350 through SPI.

### Main Features

- Ethernet connectivity.
- Hardware TCP/IP processing.
- SPI host interface.
- Network data transmission and reception.
- Socket-based communication.

## 3. SPI Interface

The RP2350 communicates with the W5500 through SPI.

| Signal | Function |
|---|---|
| SCK | SPI clock |
| MOSI | Data from RP2350 to W5500 |
| MISO | Data from W5500 to RP2350 |
| CS | Chip select |
| RST | Reset |
| INT | Interrupt output, if used |

The RP2350 configures the W5500 and accesses its network functions through the SPI interface.

## 4. Ethernet Connector

### HR911105A  https://www.lcsc.com/product-detail/C12074.html?s_z=n_HR911105A&spm=wm.ssy.bg.0.stp&lcsc_vid=QlZeBgADT1cLXgdWFVdeVVRfEgBfV1UHTlNXVAUDRgQxVlNRQ1lbUFdRQlNWVTsOAxUeFF5JWBYZEEoKFBINSQcJGk4dAgUUFAk%3D

| Parameter | Details |
|---|---|
| Reference | ETHERNET1 |
| Part Number | HR911105A |
| Function | RJ45 connector with integrated magnetics |

The HR911105A provides the physical Ethernet connection.

Integrated magnetics provide electrical isolation and signal coupling between the Ethernet controller circuitry and the network cable interface.

## 5. Crystal Reference

### X322525MOB4SI https://www.lcsc.com/product-detail/C9006.html

| Parameter | Details |
|---|---|
| Reference | Y2 |
| Part Number | X322525MOB4SI |
| Frequency | 25MHz |
| Function | W5500 clock reference |

The 25MHz crystal provides the clock reference for the Ethernet controller.

Its load capacitors and layout should follow the manufacturer's recommendations.

## 6. Ethernet Dashboard Operation

The intended system operation is:

1. The user opens the Ethernet dashboard.
2. A command is generated through the network interface.
3. The W5500 receives the Ethernet data.
4. The RP2350 accesses the received data through SPI.
5. The controller processes the command.
6. The relevant subsystem performs the requested operation.
7. Status information can be returned through the network connection.

Possible dashboard functions include:
- Gate OPEN command.
- Gate CLOSE command.
- Gate STOP command.
- Gate status monitoring.
- Communication status monitoring.

## 7. Component Summary

| Reference | Part Number | Function |
|---|---|---|
| U6 | W5500 | Ethernet controller |
| ETHERNET1 | HR911105A | RJ45 connector with magnetics |
| Y2 | X322525MOB4SI | 25MHz crystal |

## 8. Design Considerations

- SPI signal integrity.
- Ethernet differential-pair routing.
- Differential-pair impedance.
- RJ45 connector placement.
- Ethernet transformer/magnetics requirements.
- Crystal placement.
- Power supply decoupling.
- Grounding and isolation.

## 9. Summary

The Ethernet section uses the W5500 Ethernet controller, HR911105A RJ45 connector, and 25MHz crystal.

The W5500 interfaces with the RP2350 through SPI and provides the hardware networking functionality required for the intended Ethernet dashboard.