# Orbite-NumWorks
Experimental AI assistant for NumWorks calculators using an external ESP32-C3 Super Mini.

# Orbite

Orbite is an experimental project aiming to bring AI capabilities to NumWorks graphing calculators.

The idea is to use an ESP32-C3 Super Mini connected to the calculator to establish communication between a smartphone and the NumWorks.

The smartphone would handle communication with external AI services, while the ESP32-C3 would act as a bridge between the phone and the calculator.

This approach would allow the calculator to send questions and display AI-generated responses without running an AI model locally.

The project is still in development, and the hardware integration has not been finalized.

## How it works

The system is designed around three components:

- **NumWorks:** Handles the user interface, text input, and response display.
- **ESP32-C3 Super Mini:** Acts as a communication bridge between the calculator and the smartphone.
- **Smartphone:** Handles communication with external AI services and sends responses back to the calculator.

The ESP32-C3 needs to be physically connected to the calculator, which may require soldering.

The communication protocol between the devices is still being developed.

## Goals

- Build a lightweight interface for entering questions.
- Implement an on-screen keyboard with mathematical symbols.
- Establish communication between the NumWorks and ESP32-C3.
- Connect the ESP32-C3 to a smartphone using wireless communication.
- Allow the smartphone to communicate with external AI services.
- Send questions from the calculator to the smartphone.
- Return AI-generated responses to the calculator.
- Keep memory usage and performance suitable for NumWorks hardware.

## Current status

Orbite is currently an experimental project.

The software and hardware components are being developed, and there is no stable release available yet.

This repository will be updated as development progresses.

## Hardware

Planned hardware requirements:

- NumWorks graphing calculator
- ESP32-C3 Super Mini
- Smartphone
- Physical connection between the calculator and ESP32-C3

## Contributing

The project is still in its early stages, but suggestions and contributions are welcome.

## Disclaimer

This is an independent project and is not affiliated with NumWorks. Modifying calculator hardware involves risks and may void the warranty.
