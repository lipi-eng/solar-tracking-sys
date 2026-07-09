# solar-tracking-system
# Solar Tracking System using Arduino and LDRs

## Overview

This project implements a **dual-axis solar tracking system** using an Arduino, four Light Dependent Resistors (LDRs), and two servo motors. The system continuously detects the direction of maximum sunlight and adjusts the solar panel's orientation to maximize solar energy capture.

## Features

* Dual-axis solar tracking (Horizontal and Vertical)
* Real-time light intensity detection using four LDRs
* Automatic servo adjustment based on light intensity differences
* Threshold-based movement to minimize unnecessary servo motion
* Serial Monitor support for real-time sensor value debugging

## Hardware Components

* Arduino Uno
* 4 × LDRs (Light Dependent Resistors)
* 4 × 10 kΩ Resistors
* 2 × Servo Motors (MG996R/SG90 or equivalent)
* Breadboard
* Jumper Wires
* External 5V Power Supply (recommended for servos)

## Circuit Connections

### Servo Motors

| Component        | Arduino Pin |
| ---------------- | ----------- |
| Horizontal Servo | D10         |
| Vertical Servo   | D9          |

### LDR Connections

| LDR          | Arduino Analog Pin |
| ------------ | ------------------ |
| Top Right    | A1                 |
| Top Left     | A2                 |
| Bottom Right | A0                 |
| Bottom Left  | A3                 |

## Software

* Arduino IDE
* Arduino Servo Library

## Working Principle

1. The four LDRs measure the intensity of sunlight from different directions.
2. Average light values are calculated for the top, bottom, left, and right sides.
3. If the difference exceeds the predefined threshold:

   * The **vertical servo** adjusts the panel up or down.
   * The **horizontal servo** rotates the panel left or right.
4. Servo movement is constrained within safe angular limits to prevent over-rotation.
5. Sensor readings are displayed on the Serial Monitor for debugging.

## Project Structure

```
Solar-Tracking-System/
│── Solar_Tracker.ino
│── README.md
```

## Future Improvements

* Implement PID control for smoother tracking.
* Add MPPT (Maximum Power Point Tracking).
* Integrate IoT-based monitoring for remote performance analysis.
* Store solar tracking data on an SD card or cloud platform.

## Applications

* Solar photovoltaic systems
* Solar water heaters
* Solar-powered street lighting
* Renewable energy research
* Educational and academic projects

## Author

**LIPI MISHRA**

Mechanical Engineering | Arduino | Embedded Systems | Renewable Energy | 
