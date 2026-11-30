# Remote Operated Vehicle (ROV) Control System

## 1. Project Overview

This project focuses on the development of a control system for a small underwater Remotely Operated Vehicle (ROV). The vehicle is controlled remotely from the surface through a wired communication connection.

The system consists of two main units:

- **Remote Controller (Master):** Reads joystick inputs, processes operator commands and displays system information.
- **ROV Unit (Slave):** Receives commands from the remote controller and controls the vehicle's thrusters.

Communication between the two units is established using the RS485 protocol.

## 2. System Configuration

### 2.1. ROV Unit (Slave)

The underwater unit is responsible for receiving commands and controlling the vehicle's movement.

Main components:

- **Microcontroller:** Arduino-based controller.
- **Thruster Control:** Three control channels for left, right and vertical movement.
- **Voltage Sensor:** Measures the battery voltage of the underwater unit.
- **Communication Interface:** RS485 module for receiving commands and transmitting telemetry data.

The slave controller also includes a communication-loss protection function. When the control signal is interrupted beyond the configured timeout, the thruster outputs are returned to their neutral positions.

### 2.2. Remote Controller (Master)

The remote controller allows the operator to control the ROV and monitor its operating condition.

Main components:

- **Display:** SSD1306 OLED for displaying operating mode, speed level and battery information.
- **Input Devices:** Two joysticks for controlling vehicle movement.
- **Control Switches:** Separate switches for ARM/DISARM and High/Low Speed modes.
- **Communication Interface:** RS485 module for transmitting commands and receiving telemetry data.

## 3. Control Functions

### 3.1. Thruster Control

Joystick signals are processed by the master controller and converted into control commands for the thrusters.

The two horizontal thrusters use differential control to change the vehicle's direction, while the vertical thruster controls upward and downward movement.

### 3.2. Speed Modes

The system provides two speed modes:

- **High Speed:** Allows the operator to use the available thruster control range.
- **Low Speed:** Limits the control output to provide smoother maneuvering.

### 3.3. ARM/DISARM Function

The ARM/DISARM switch controls whether the ROV can operate its thrusters.

- **ARM:** The master transmits control commands to the underwater unit.
- **DISARM:** The thrusters are set to their neutral positions, and the system receives battery voltage information from the ROV.

### 3.4. Battery Monitoring

The system monitors the battery voltage of both the remote controller and the underwater unit.

The underwater battery voltage is transmitted to the master controller and displayed on the OLED screen. This information helps the operator monitor the battery condition during operation.

## 4. Communication Protocol

Communication between the master and slave is implemented using RS485 in half-duplex mode.

The communication process includes two directions:

**Master to Slave:**
- Transmits thruster control values.
- Sends ARM/DISARM commands.
- Updates the operating speed mode.

**Slave to Master:**
- Transmits underwater battery voltage information.
- Provides telemetry when the master switches to receiving mode.

A string-based data format is used to encode the thruster control values for the left, right and vertical channels.

Since RS485 operates in half-duplex mode, the master and slave take turns transmitting and receiving data.

## 5. Safety and Protection

The slave controller includes a communication timeout function to prevent uncontrolled thruster operation.

If valid control signals are no longer received, the controller returns the thruster outputs to their neutral positions.

The ARM/DISARM function provides additional control over thruster activation.

Battery voltage monitoring also allows the operator to keep track of the power supply condition during operation.

## 6. Repository Structure

| File | Description |
|---|---|
| `ROV_Slave.ino` | Firmware for the underwater unit, including thruster control, communication and battery monitoring. |
| `ROV_Remote.ino` | Firmware for the surface controller, including joystick processing, OLED display and RS485 communication. |

## 7. Setup and Installation

### Required Libraries

- Servo
- SPI
- Wire
- Adafruit_GFX
- Adafruit_SSD1306

### Hardware Configuration

1. Connect the RS485 modules to the hardware serial TX/RX pins.
2. Connect the master enable control to Pin 3.
3. Connect the slave enable control to Pin 5.
4. Connect the OLED display and joystick inputs according to the firmware configuration.
5. Upload `ROV_Remote.ino` to the master controller.
6. Upload `ROV_Slave.ino` to the underwater controller.

Before operating the ROV, check the communication connection, joystick response, battery voltage readings and thruster operation.
