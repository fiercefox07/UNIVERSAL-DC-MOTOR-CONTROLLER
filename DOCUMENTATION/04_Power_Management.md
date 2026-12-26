# Power Management and Protection

## 1. Overview

The power management section distributes electrical power to the different subsystems of the Universal DC Motor Controller.

The system uses a nominal 24V DC input supply. This supply supports the motor-driving section and is converted into lower voltage levels for the microcontroller, communication modules, sensors, and other electronic circuits.

The power architecture consists of:
- Input power protection.
- DC-DC buck conversion.
- LDO-based voltage regulation.
- Power distribution.
- Transient and reverse-polarity protection.

## 2. Input Power Requirements

The motor is rated at 24V and 500W.

The nominal motor current is:

I = P / V

I = 500 / 24

I ≈ 20.83A

This is the nominal current at the rated operating point. Starting, acceleration, and stall conditions can result in higher current.

The motor power path and control-electronics power path are treated as separate functional sections.

## 3. Input Protection Circuit

The input protection section contains the following components:

| Reference | Part Number | Function |
|---|---|---|
| Q2 | WSF90P03 | P-channel MOSFET for input protection |
| D2 | SMCJ24A | TVS transient suppression diode |
| D3 | ZMM15 | 15V Zener diode |

### 3.1 Reverse Polarity Protection – Q2 https://item.szlcsc.com/datasheet/WSF90P03/159773.html

The WSF90P03 is a P-channel MOSFET used in the input protection circuit.

A suitable P-channel MOSFET arrangement can prevent reverse-polarity input connections from damaging downstream circuitry.

The actual gate and source connections should be referenced from the schematic.

### 3.2 Transient Protection – D2 https://www.lcsc.com/product-detail/C19077604.html?s_z=n_q_SMCJ24A&spm=wm.fly.bg.1.xh&lcsc_vid=FFEPVwVVElEIAQdXR1VWBVVQFFAMVAAFQ1ddVVReQQQxVlNeRlBbX1NWQ1deXzsOAxUeFF5JWBYZEEoKFBINSQcJGk4eFQsCAgIaSgADAwAHC0slRldZVVVeWQkaCgg%3D

The SMCJ24A is a TVS diode used to suppress short-duration voltage transients on the input supply.

Important selection parameters include:
- Reverse standoff voltage.
- Breakdown voltage.
- Clamping voltage.
- Peak pulse current.
- Pulse power rating.

The maximum clamping voltage must be considered when checking the voltage ratings of downstream components.

### 3.3 Zener Protection – D3  https://www.lcsc.com/product-detail/C2891755.html?s_z=n_q_ZMM15&spm=wm.fly.bg.0.xh&lcsc_vid=FFEPVwVVElEIAQdXR1VWBVVQFFAMVAAFQ1ddVVReQQQxVlNeR1RYUlRQQ1FeUzsOAxUeFF5JWBYZEEoKFBINSQcJGk4%3D

The ZMM15 is a 15V Zener diode included in the input protection circuitry.

Its exact purpose and operating conditions depend on its connection in the schematic.

## 4. Buck Converter – 24V to 5V Supply

### 4.1 Main Switching Regulator  https://item.szlcsc.com/datasheet/TPP362083-T6TR/40220047.html

| Parameter | Details |
|---|---|
| Reference | U11 |
| Part Number | TPP362083-T6TR |
| Function | Buck DC-DC converter |
| Input supply | 24V nominal |
| Intended output | Approximately 5V |
| Feedback reference | 0.6V |
| Inductor reference | L9 |
| Inductor part number | FXL0630-2R2-M |
| Inductance | 2.2µH |

The TPP362083-T6TR is a switching buck regulator used to step down the incoming DC voltage.

### 4.2 Feedback Configuration

The output voltage is determined by the feedback resistor divider.

The ideal feedback relationship is:

Vout = Vref × (1 + Rtop / Rbottom)

Where:
- Vref = 0.6V
- Rtop = 56kΩ
- Rbottom = 7.5kΩ

Therefore:

Vout = 0.6 × (1 + 56/7.5)

Vout ≈ 5.08V

The calculated output is approximately 5.08V, subject to resistor tolerances and regulator characteristics.

### 4.3 Inductor Configuration

The buck converter uses:

**L9 – FXL0630-2R2-M**  https://www.lcsc.com/product-detail/C167218.html?s_z=n_q_FXL0630-2R2-M&spm=wm.fly.bg.0.xh&lcsc_vid=FFEPVwVVElEIAQdXR1VWBVVQFFAMVAAFQ1ddVVReQQQxVlNeRlBbX1ReQ1ZbUjsOAxUeFF5JWBYZEEoKFBINSQcJGk4eFQsCAgIaSgADAwAHC0slRVFZU1ZTR08GEwkK

- Inductance: 2.2µH.
- Function: Stores and transfers energy during switching.
- Selection considerations: Saturation current, RMS current, DCR, and thermal performance.

### 4.4 Buck Converter Operation

1. The switching regulator periodically switches its internal power stage.
2. The inductor stores energy during the switching cycle.
3. During the OFF interval, the inductor continues supplying energy to the output.
4. The output capacitor smooths the voltage.
5. The feedback divider allows the regulator to maintain the required output voltage.

The exact diode, capacitor, and compensation configuration should be documented from the schematic.

## 5. LDO Regulators – 3.3V Supply

The design includes two XC6206 LDO regulator ICs.

| Reference | Part Number | Output |
|---|---|---|
| U7 | XC6206P332MR-G | 3.3V | 
| U8 | XC6206P332MR-G | 3.3V |

### 5.1 XC6206P332MR-G https://www.lcsc.com/product-detail/C5446.html?s_z=n_q_XC6206P332MR&spm=wm.fly.bg.0.xh&lcsc_vid=TgcKAwJWFlNfAVQCEgMNUF1XEVAKVAdSE1ZXXgcARVYxVlNeR1VWVFNeQVVZUzsOAxUeFF5JWBYZEEoKFBINSQcJGk4eFQsCAgIaSgADAwAHC0slRFFZU1dSWQkaCgg%3D

The XC6206P332MR-G is a fixed-output 3.3V low-dropout regulator.

Its purpose is to provide a regulated 3.3V supply to the associated electronic circuits.

### 5.2 LDO Working Principle

An LDO uses an internal pass element and feedback control to maintain a stable output voltage.

Unlike a buck converter, an LDO dissipates the voltage difference between its input and output as heat.

Power dissipation:

P_loss = (Vin - Vout) × Iout

### 5.3 Selection Considerations

- Input voltage compatibility.
- 3.3V output requirement.
- Maximum output current.
- Dropout voltage.
- Quiescent current.
- Output capacitor requirements.
- Thermal performance.

### 5.4 Current Capability Consideration

The XC6206 family is a low-current regulator. The load current of each rail must be calculated before confirming its suitability.

The W5500 and RP2350 supply requirements must be considered along with other connected loads.

In particular, U8 requires a current-budget review. If its connected load exceeds the regulator's available output current, a higher-current regulator must be considered.

## 6. Power Distribution

The power architecture contains two major paths:

### Motor Power Path
- 24V input.
- Input protection.
- Motor power stage.
- DC motor.

### Control Electronics Power Path
- 24V input.
- TPP362083 buck converter.
- Approximately 5V regulated rail.
- XC6206 3.3V LDO regulators.
- RP2350, communication circuits, and associated electronics.

The exact rail-to-load connections must be verified against the schematic.

## 7. Component Summary

| Reference | Component | Part Number | Function |
|---|---|---|---|
| Q2 | P-MOSFET | WSF90P03 | Input protection |
| D2 | TVS | SMCJ24A | Transient suppression |
| D3 | Zener diode | ZMM15 | Zener protection |
| U11 | Buck regulator | TPP362083-T6TR | 24V to approximately 5V |
| L9 | Inductor | FXL0630-2R2-M | 2.2µH buck inductor |
| U7 | LDO | XC6206P332MR-G | 3.3V regulation |
| U8 | LDO | XC6206P332MR-G | 3.3V regulation |

## 8. Design Verification

The following parameters should be verified:

- Buck converter output voltage.
- LDO input and output voltage.
- Maximum current on each regulated rail.
- Regulator temperature under load.
- TVS clamping voltage compatibility.
- Input MOSFET voltage and current ratings.
- PCB copper current capacity.
- Transient response and supply stability.

## 9. Summary

The power management architecture combines a TPP362083 switching buck regulator, two XC6206 3.3V LDO regulators, and input protection components.

The design provides separate power paths for the motor and control electronics while considering voltage regulation, efficiency, current capability, and transient protection.