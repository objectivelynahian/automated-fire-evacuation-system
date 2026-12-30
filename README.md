# Automated Fire Evacuation System with Motorized Emergency Exit

A microcontroller-based fire detection and evacuation prototype developed as part of **EECE-164 – Electrical Circuit Analysis Sessional** at the Military Institute of Science and Technology (MIST).

The system monitors environmental conditions using smoke and temperature sensors. When either reading exceeds its configured threshold, it activates visual and audible alarms and opens a motorized emergency exit.

## Features

- **Smoke detection:** MQ-2 sensor monitors smoke levels.
- **Temperature monitoring:** DHT22 measures ambient temperature and humidity.
- **Automated response:** Activates alarms and opens the model emergency exit when a fire condition is detected.
- **OLED interface:** Displays sensor readings and system status.
- **Visual and audible alerts:** Uses LEDs and an active buzzer to indicate system state.
- **Motorized exit:** A servo motor operates the model emergency-exit door.

## Hardware Components

| Component | Purpose |
|---|---|
| Arduino Uno R3 | Main microcontroller |
| MQ-2 Smoke Sensor | Smoke detection |
| DHT22 Sensor | Temperature and humidity measurement |
| 0.96-inch I2C OLED (128×64) | Status and sensor readings |
| Servo Motor | Automated emergency-exit mechanism |
| Red LED | Fire alarm indicator |
| Blue LED | Normal operation indicator |
| Active Buzzer | Audible alarm |

## Pin Configuration

| Component | Arduino Pin |
|---|---|
| MQ-2 Analog Output | A0 |
| DHT22 Data | D2 |
| Blue LED | D3 |
| Red LED | D5 |
| Active Buzzer | D8 |
| Servo Signal | D9 |
| OLED SDA | A4 |
| OLED SCL | A5 |

The OLED uses the I2C address `0x3C`.

## System Operation

The system operates in two primary states:

### 1. Normal State

- Continuously reads smoke and temperature measurements.
- Displays sensor readings and system status on the OLED.
- Keeps the blue LED illuminated.
- Keeps the red LED and buzzer inactive.
- Keeps the servo-operated exit closed.

### 2. Fire Detection State

The system enters the alarm state when **either** the smoke reading or temperature reading exceeds its configured threshold.

- The blue LED turns off and the red LED turns on.
- The active buzzer is activated.
- The servo motor opens the model emergency exit.
- The OLED updates to display the alarm status.

The temperature detection threshold is configured at **40°C**. The smoke detection threshold is defined separately in the firmware.

## Getting Started

### Requirements

- Arduino IDE
- Arduino Uno R3
- The hardware components listed above
- Required Arduino libraries referenced by the sketch, including the DHT sensor, OLED display, and servo libraries.

### Setup

1. Clone or download this repository.
2. Open the `.ino` sketch in Arduino IDE.
3. Install any required libraries if they are not already available.
4. Assemble the circuit according to the pin configuration above.
5. Connect the Arduino Uno to your computer.
6. Select **Arduino Uno** as the board and choose the appropriate serial port.
7. Upload the sketch.

Once powered, the system begins monitoring sensor readings and responding to detected conditions.

## Project Context

This project was developed by as an academic embedded-systems project.
The prototype demonstrates basic sensor integration, threshold-based decision-making, microcontroller programming, and coordinated hardware responses.

**Disclaimer:** This is an educational, model-scale prototype intended for demonstration purposes. It is not a certified fire detection or building evacuation system and should not be used as a substitute for commercial fire-safety equipment.

---

**Platform:** Arduino Uno R3  
**Course:** EECE-164 – Electrical Circuit Analysis Sessional  
**Institution:** Military Institute of Science and Technology (MIST)