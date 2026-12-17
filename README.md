# ESP32-Motion-Activated-Light
Created a motion-activated night light  using an ESP32 microcontroller and PIR motion sensor.

## Project Overview
A motion-activated night light built using an ESP32 microcontroller and an HC-SR501 PIR motion sensor. The system detects movement and automatically turns on an LED for a set duration before shutting it off.

## Components Used
- ESP32 DEVKIT V1
- HC-SR501 PIR Motion Sensor
- LED
- 330Ω Resistor
- Breadboard
- Jumper Wires


## How It Works
1. The PIR motion sensor detects movement within its sensing range.
2. The sensor sends a HIGH signal to GPIO 27.
3. The ESP32 detects the signal and activates the LED connected to GPIO 26.
4. The LED remains on for a programmed duration before automatically turning off.

## Software & Technologies
- C++
- Arduino IDE
- ESP32 GPIO
- Interrupt-Based Motion Detection

## What I Learned
- Programming ESP32 microcontrollers using C++.
- Configuring GPIO pins for sensor input and LED output.
- Working with PIR motion sensors and electronic components.
- Troubleshooting hardware connections and testing circuit behavior.
