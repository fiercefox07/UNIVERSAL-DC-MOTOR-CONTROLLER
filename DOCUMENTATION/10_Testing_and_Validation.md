# 10. Testing and Validation

## 1. Introduction

Testing and validation were performed to verify the motor driver's operation and the Ethernet-based control of the motor.

The motor was tested for clockwise and anticlockwise rotation, speed control, and stopping. Ethernet communication was established between a PC and the controller using the Hercules SETUP utility over TCP.

## 2. Testing Setup

The following setup was used for testing:

| Parameter | Description |
|---|---|
| Controller | Motor controller board |
| Communication interface | Ethernet |
| Communication protocol | TCP |
| PC utility | Hercules SETUP |
| IP address | 192.168.1.200 |
| TCP port | 5000 |
| Serial monitor baud rate | 115200 |
| Motor control | Start, stop, speed and direction |

The PC was connected to the controller through Ethernet. Commands were sent using Hercules SETUP, and the corresponding responses were monitored through the serial monitor.

## 3. Motor Driver Testing

The motor driver was tested to verify its ability to control the motor in both directions.

### Testing procedure

1. Connect the motor to the motor driver.
2. Power the motor driver using the specified supply.
3. Apply the required control signals.
4. Verify clockwise motor rotation.
5. Change the direction control signals and verify anticlockwise rotation.
6. Send a stop command and verify that the motor halts.

**Expected result:** The motor should rotate in the commanded direction and stop when the halt command is issued.

## 4. Ethernet Communication and Motor Control Testing

Ethernet communication was tested using the Hercules SETUP utility.

### Testing procedure

1. Connect the controller board to the PC through Ethernet.
2. Configure the TCP connection using IP address `192.168.1.200` and port `5000`.
3. Establish the TCP connection using Hercules SETUP.
4. Send motor control commands from the PC.
5. Observe the responses received from the controller.
6. Monitor the command execution through the serial monitor at 115200 baud.
7. Verify motor speed, direction and stopping behaviour.

### Test Results

| Test | Command / Method | Observed Result | Status |
|---|---|---|---|
| Network reachability | Ping to `192.168.1.200` | Echo reply received | Pass |
| TCP connection | Connect to port `5000` | Client connected successfully | Pass |
| Motor start | `START` | `OK:START`, motor started | Pass |
| Speed control | `SETSPD:70` | `OK:SPEED=70`, speed command acknowledged | Pass |
| Motor halt | `STOP` | `OK:STOP`, motor stopped | Pass |
| Clockwise rotation | Direction command over Ethernet | Motor rotated clockwise | Pass |
| Anticlockwise rotation | Direction command over Ethernet | Motor rotated anticlockwise | Pass |

## 5. Conclusion

The testing successfully demonstrated motor driver operation and Ethernet-based motor control.

The controller received commands from a PC through a TCP connection established using Hercules SETUP. Motor start, speed control, clockwise rotation, anticlockwise rotation and stopping operations were verified.

The corresponding command responses were also monitored through the serial interface.

Other subsystems, including LoRa communication, sensor interfaces, power management and electromagnetic clutch operation, have not yet been validated as part of this testing stage.