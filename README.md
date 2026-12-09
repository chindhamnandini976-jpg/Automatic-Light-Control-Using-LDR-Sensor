# Automatic Light Control Using LDR Sensor

## Project Overview
This project demonstrates an automatic light control system using an LDR (Light Dependent Resistor) sensor and an Arduino Uno. The system automatically switches an LED ON in low-light conditions and OFF in bright-light conditions.

## Objective
To design and simulate an automatic lighting system that detects surrounding light intensity using an LDR sensor.

## Components Required
- Arduino Uno
- LDR Sensor
- LED
- 10kΩ Resistor
- 220Ω Resistor
- Breadboard
- Jumper Wires

## Working Principle
The LDR sensor detects the intensity of light and sends an analog value to the Arduino through analog pin A0.

- **Low Light:** The LED automatically turns ON.
- **Bright Light:** The LED automatically turns OFF.

## Circuit Connections

### LDR Connections
- One leg of the LDR is connected to 5V.
- The other leg is connected to Arduino analog pin A0.
- A 10kΩ resistor connects the same A0 point to GND.

### LED Connections
- LED positive leg is connected to digital pin 7.
- LED negative leg is connected to GND through a 220Ω resistor.

## Software Used
- Tinkercad Circuits
- Arduino Code (C/C++)

## Simulation Results
The circuit was simulated using Tinkercad.

- LED ON condition: When the light intensity is low.
- LED OFF condition: When the light intensity is high.

## Applications
- Automatic street lighting
- Smart home lighting systems
- Energy-saving lighting systems
- Automatic garden lights

## Conclusion
The Automatic Light Control Using LDR Sensor project successfully demonstrates how light intensity can be detected and used to control an LED automatically. This system helps reduce unnecessary electricity consumption.

## Project Images
The circuit diagram and simulation screenshots are available in the `Project_Images` folder.

## Author
B.Tech – Electronics and Communication Engineering
