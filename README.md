# EdgeSense

<div align="center">

<img src="images/Board.png" alt="EdgeSense PCB" width="700"/>

### nRF52840-Based Wireless Sensor Node & Data Logger

A compact embedded hardware platform designed for environmental monitoring, sensor data acquisition, and edge data logging using Bluetooth Low Energy connectivity.

</div>

---

# Overview

EdgeSense is a custom-designed embedded sensor platform built around the Nordic nRF52840 SoC.

The board combines wireless communication, environmental sensing, local data storage, real-time clock functionality, and peripheral expansion into a single compact PCB. It is designed for applications requiring sensor monitoring, BLE connectivity, and autonomous data logging.

The project demonstrates embedded hardware architecture design, power management, sensor integration, PCB layout, and manufacturing-ready design practices.

---

# Features

- Nordic nRF52840 BLE SoC
- Bluetooth Low Energy Connectivity
- SHT30 Temperature & Humidity Sensor
- MicroSD Card Storage
- RTC (Real-Time Clock)
- External EEPROM
- Microphone Interface
- User LEDs
- User Buttons
- Battery Powered Operation
- Peripheral Power Control
- Manufacturing Ready PCB Design

---

# PCB Preview

## Board Layout

<img src="images/Board.png" alt="EdgeSense PCB Layout" width="700"/>

## Circuit Schematic

<img src="images/Schematic.png" alt="EdgeSense Schematic" width="900"/>

---

# System Architecture

### Processing Unit

- Nordic nRF52840
- BLE 5.x Connectivity
- Low Power Operation
- Sensor Data Processing

### Environmental Monitoring

- SHT30 Temperature Sensor
- SHT30 Humidity Sensor

### Data Logging

- MicroSD Card Interface
- Real-Time Timestamping
- External EEPROM Storage

### Audio Monitoring

- Microphone Interface
- Acoustic Data Collection Support

### User Interface

- Status LEDs
- User Buttons

### Power System

- Battery Input
- Peripheral Power Switching
- Low-Power Architecture

---

# Hardware Specifications

| Parameter | Value |
|------------|---------|
| MCU | Nordic nRF52840 |
| Wireless | Bluetooth Low Energy |
| Environmental Sensor | SHT30 |
| Storage | MicroSD |
| RTC | Onboard |
| EEPROM | Onboard |
| Audio Input | Microphone Interface |
| PCB Layers | 2 |
| Design Tool | KiCad |
| Status | Designed & Manufacturing Ready |

---

# Applications

- Environmental Monitoring
- Smart Agriculture
- Sensor Data Logging
- BLE Sensor Networks
- Wildlife Monitoring
- Remote Telemetry
- Industrial Monitoring
- Research Projects
- IoT Devices

---

# Design Goals

The project was developed to:

- Create a reusable wireless sensor node
- Enable local sensor data logging
- Support BLE communication
- Integrate multiple sensing interfaces
- Develop a low-power embedded platform
- Practice advanced PCB design workflows

---

# Skills Demonstrated

- PCB Design
- Embedded Hardware Design
- nRF52840 Integration
- BLE Hardware Architecture
- Sensor Interface Design
- Data Logging System Design
- Power Management Design
- Schematic Capture
- PCB Routing
- Design for Manufacturing (DFM)

---

# Manufacturing Files

This repository contains:

- Gerber Files
- Drill Files
- PCB Images
- Schematic Documentation

The fabrication files can be directly uploaded to:

- JLCPCB
- PCBWay
- NextPCB
- OSH Park

---

# Repository Structure

```text
EdgeSense/
├── README.md
├── images/
│   ├── Board.png
│   └── Schematic.png
├── docs/
│   └── Schematic.pdf
└── fabrication/
    ├── Gerber Files
    ├── Drill Files
    └── Job File
```

---

# Tools Used

- KiCad
- Nordic nRF52840
- SHT30
- Git
- GitHub

---

# Project Status

✔ Schematic Designed

✔ PCB Layout Completed

✔ Gerber Files Generated

✔ Manufacturing Ready

⬜ Fabricated

⬜ Assembled

⬜ Hardware Tested

---

# Future Improvements

- Firmware Development
- BLE Mobile Application
- Cloud Connectivity
- Sensor Expansion
- Battery Monitoring
- Power Optimization

---

# License

Shared for educational and hardware development purposes.

---

<div align="center">

Designed using KiCad

Wireless Monitoring • Edge Computing • Embedded Systems

</div>
