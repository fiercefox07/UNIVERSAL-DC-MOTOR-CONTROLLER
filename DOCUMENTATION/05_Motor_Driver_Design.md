# Motor Driver and Gate Driver Design

## 1. Overview

The motor-driving section controls the electrical power delivered to the motor. It is responsible for switching, current handling, and controlling motor operation.

The design includes a dedicated gate-driver IC, external power MOSFETs, and current-sensing resistors.

The motor is rated at 24V and 500W.

## 2. Gate Driver IC

### DRV8323RHRGZT  https://www.lcsc.com/product-detail/C2150467.html


| Parameter | Details |
|---|---|
| Reference | U5 |
| Part Number | DRV8323RHRGZT |
| Manufacturer | Texas Instruments |
| Function | Three-phase MOSFET gate driver |
| Application | Three-phase motor power stage |

The DRV8323 is a three-phase gate driver designed to control external N-channel MOSFETs.

It provides gate-drive outputs for controlling the high-side and low-side MOSFETs of three half-bridge stages.

### Main Functions

- High-side and low-side gate driving.
- MOSFET switching control.
- Gate-drive configuration.
- Protection and fault reporting features.
- Current-sense amplifier functionality, depending on device configuration.

## 3. Power MOSFETs

### SIR626DP-T1-RE3 https://item.szlcsc.com/datasheet/SIR626DP-T1-RE3/473359.html

| Parameter | Details |
|---|---|
| References | Q4, Q7, Q8, Q9 |
| Part Number | SIR626DP-T1-RE3 |
| Type | N-channel MOSFET |
| Voltage rating | 60V class |
| Function | Power switching |

The external MOSFETs act as switching devices in the motor power stage.

The gate driver controls their switching through the corresponding gate-drive signals.

Important selection parameters include:
- Drain-source voltage rating.
- Continuous and pulsed drain current.
- RDS(on).
- Gate charge.
- Switching characteristics.
- Thermal resistance.

## 4. Current Sensing

### WSL36372L000FEA  https://www.lcsc.com/product-detail/C844493.html

| Parameter | Details |
|---|---|
| References | R1, R2 |
| Part Number | WSL36372L000FEA |
| Resistance | 2mΩ |
| Type | Current-sense shunt resistor |

The two 2mΩ shunt resistors provide low-resistance current-sensing elements.

The voltage across a shunt resistor is:

Vshunt = I × Rshunt

The resulting voltage can be used by the current-sensing circuitry to monitor current flow.

For a 2mΩ shunt:

Vshunt = I × 0.002

The shunt's power dissipation is:

P = I² × R

The actual sensing arrangement depends on the schematic connections and gate-driver configuration.

## 5. Motor Power Requirements

The nominal motor current is estimated using:

I = P / V

I = 500 / 24

I ≈ 20.83A

The MOSFETs, PCB copper, connectors, shunts, and power supply must be evaluated for the expected operating and transient current.

## 6. Gate Driver Design Considerations

The following parameters are important:

- Gate-drive voltage.
- MOSFET gate charge.
- Gate-drive current.
- Switching frequency.
- Gate resistor selection.
- Dead-time configuration.
- Switching losses.
- MOSFET conduction losses.
- Thermal performance.

The gate-driver configuration must follow the DRV8323 datasheet and the actual schematic.

## 7. Power Connector Interface

| Reference | Part Number | Function |
|---|---|---|
| U10, U3 | XT60-F | Power connectors | https://www.lcsc.com/product-detail/C98734.html

The XT60-F connectors are used for power connections in the motor-driving section.

Their current rating, PCB mounting, polarity, and copper connections must be checked against the system's operating conditions.

## 8. Design Verification

The following tests are required:

- Gate-drive signal verification.
- MOSFET switching verification.
- Current-sense signal verification.
- Switching waveform inspection.
- Thermal performance evaluation.
- Motor operation under controlled conditions.
- Overcurrent and fault response testing.

## 9. Component Summary

| Reference | Part Number | Function |
|---|---|---|
| U5 | DRV8323RHRGZT | Three-phase gate driver |
| Q4, Q7, Q8, Q9 | SIR626DP-T1-RE3 | Power MOSFETs |
| R1, R2 | WSL36372L000FEA | 2mΩ current-sense resistors |
| U10, U3 | XT60-F | Power connectors |

## 10. Summary

The motor-driving section uses the DRV8323 gate-driver IC, external SIR626DP power MOSFETs, and low-resistance current-sensing resistors.

The power stage requires careful consideration of gate-drive configuration, current handling, switching losses, PCB layout, and thermal performance.