# Orbite-NumWorks

Experimental AI-powered scientific assistant for NumWorks N0120 graphing calculators, using an external ESP32-C3 Super Mini and a smartphone.

## Overview

Orbite is an experimental project exploring how AI capabilities can be integrated into NumWorks graphing calculators without running an AI model directly on the device.

The idea is to connect a NumWorks calculator to a smartphone through an ESP32-C3 Super Mini. The smartphone would handle communication with external AI services, while the ESP32-C3 would act as a wireless bridge between the phone and the calculator.

The goal is to make it possible to ask scientific questions, receive AI-generated explanations, and display mathematical or scientific diagrams directly on the calculator.

Users would also be able to submit questions from their smartphone, including photos of exercises, documents, or handwritten notes, and have the resulting answers sent to the NumWorks.

The project is currently focused on developing and testing the software architecture, communication system, streaming interface, and diagram rendering before full integration into the calculator's operating system.

## Architecture

The proposed system consists of three components.

### NumWorks N0120

The calculator serves as the main interface.

Its responsibilities include:

- Providing a lightweight interface for entering questions.
- Supporting mathematical symbols through an on-screen keyboard.
- Receiving and displaying streamed responses.
- Rendering mathematical expressions and scientific diagrams.
- Communicating with the ESP32-C3.
- Operating within the calculator's memory and processing constraints.

The long-term goal is to integrate Orbite directly into the calculator's operating system as a native application.

### ESP32-C3 Super Mini

The ESP32-C3 acts as a communication bridge between the NumWorks and the smartphone.

Its intended responsibilities include:

- Establishing communication with the calculator.
- Providing wireless connectivity to the smartphone.
- Forwarding requests and responses between both devices.
- Handling lightweight communication protocols.
- Minimizing transmission overhead and latency.

The module must be physically connected to the calculator, potentially requiring soldering or other hardware modifications.

The hardware interface and communication protocol are still under development.

### Smartphone

The smartphone handles tasks that would be impractical to perform directly on the calculator.

Planned functionality includes:

- Connecting to external AI services.
- Sending questions entered on the NumWorks.
- Allowing users to enter prompts directly from their phone.
- Capturing photos of worksheets, documents, or handwritten exercises.
- Processing requests through compatible external AI services.
- Forwarding generated responses to the calculator.

This architecture avoids the need to execute a large language model locally on the NumWorks.

An internet connection and access to a compatible AI service would be required for AI-generated responses.

## Development Approach

Orbite is being developed with the limitations of the NumWorks N0120 in mind.

Rather than immediately integrating every component into the calculator's operating system, the project uses a PC-based prototype to experiment with the interface, data transmission, streaming behavior, and rendering system.

The prototype targets the calculator's 320 × 240 display resolution and is designed around its limited hardware resources.

This allows the software architecture to be developed and evaluated before complete integration with the physical calculator.

However, successful operation in the PC environment does not guarantee identical behavior on the actual hardware.

Final performance and compatibility will need to be verified directly on the NumWorks.

## Scientific Diagrams

One of the project's goals is to support mathematical and scientific diagrams without relying on large image transfers.

Instead of sending complete images, Orbite aims to use compact vector-based drawing commands that can be interpreted and rendered directly on the calculator.

Potential applications include:

- Mathematical function graphs.
- Geometric constructions.
- Coordinate systems.
- Scientific illustrations.
- Simple explanatory diagrams.

The objective is to reduce transmission overhead and memory usage while maintaining readable output on the calculator's small display.

The rendering system is still experimental and will require further optimization and hardware testing.

## Streaming Responses

Orbite aims to display responses progressively rather than requiring users to receive an entire answer before it appears.

The communication system is being designed to support:

- Incremental transmission of text.
- Progressive response rendering.
- Lightweight data packets.
- Efficient handling of longer responses.
- Recovery from interrupted communication.
- Responsive interaction despite hardware limitations.

A major development priority is keeping the interface smooth while minimizing memory usage and unnecessary data transfers.

## Project Goals

### Software

- [ ] Develop a lightweight native NumWorks interface.
- [ ] Implement an efficient on-screen keyboard with mathematical symbols.
- [ ] Support progressive text rendering.
- [ ] Implement compact vector-based scientific diagrams.
- [ ] Optimize memory allocation and rendering performance.
- [ ] Integrate Orbite into the calculator's operating system.

### Communication

- [ ] Establish reliable communication between the NumWorks and ESP32-C3.
- [ ] Implement wireless communication between the ESP32-C3 and smartphone.
- [ ] Develop a lightweight communication protocol.
- [ ] Support streaming responses between devices.
- [ ] Handle connection failures and interrupted transmissions.

### AI Integration

- [ ] Connect the smartphone to external AI services.
- [ ] Send questions entered on the calculator.
- [ ] Allow questions to be submitted directly from the smartphone.
- [ ] Support photo-based questions and document input.
- [ ] Forward generated responses to the NumWorks.
- [ ] Support mathematical expressions and structured scientific output.

### Hardware

- [ ] Finalize the ESP32-C3 connection method.
- [ ] Test communication on physical NumWorks N0120 hardware.
- [ ] Evaluate memory usage and performance.
- [ ] Document hardware installation.
- [ ] Validate the complete system on the calculator.

These are project objectives and do not represent a list of completed features.

## Current Status

Orbite is an experimental project in active development.

Development currently focuses on the PC-based prototype, communication architecture, streaming display, and scientific diagram rendering.

The final hardware integration and native NumWorks application are not yet complete.

There is currently no stable release or complete installation procedure.

This repository is intended to document the project and its progress as development continues.

## Hardware Requirements

Planned hardware:

- NumWorks N0120 graphing calculator.
- ESP32-C3 Super Mini.
- Smartphone.
- Physical connection between the ESP32-C3 and calculator.
- Internet access for external AI services.

The exact hardware installation and connection method have not yet been finalized.

## Contributing

Orbite is still in its early stages.

Suggestions, bug reports, technical feedback, and contributions are welcome.

The project is particularly focused on embedded development, efficient communication, scientific rendering, and working within constrained hardware environments.

## Disclaimer

Orbite is an independent experimental project and is not affiliated with or endorsed by NumWorks.

Hardware modifications may damage the calculator or affect its warranty.

The project is under development, and functionality, compatibility, and hardware requirements may change.
