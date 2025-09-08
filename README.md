# 嬰幼園安全感測整合AI即時偵測系統
# Babyguard: Integrated Sensor & Real-Time Detection System

## Overview

Existing surveillance systems often rely on a single object detection model (e.g., YOLO) to identify violations. However, these camera-based solutions lack real-time situational awareness.
For example, when incidents such as child abuse or falls occur, traditional systems cannot deliver instant responses.

### This project proposes a multi-modal safety monitoring system that integrates:

- Sensors

- Multi-modal analysis models

- Real-time Bluetooth notifications

- Designed for kindergarten environments, the system ensures faster detection, real-time alerts, and enhanced safety management.

### Key Features

- Multi-modal incident detection

- Fall detection

- Abnormal behavior recognition

- Child abuse monitoring

- Sensor integration via STM32/ESP32 boards

- Infrared sensors for unauthorized access

- Environmental monitoring (temperature, motion, etc.)

- Real-time alerts via Bluetooth (HC-05)

- Camera monitoring (ESP32-Cam / WebCam)

- Continuous video capture

- Analysis with multi-modal detection models

- Real-time notifications

- Web dashboard for principals/staff

- Mobile app push alerts for teachers

- Local network communication via Bluetooth/Wi-Fi

### System Architecture

- Hardware Layer

- STM32 or ESP32 boards

- Infrared sensors, motion sensors, environmental modules

- ESP32-Cam / WebCam for real-time video capture

- Processing Layer

- Multi-modal AI model running on NPU/GPU-equipped devices

- Detection of falls, abuse, abnormal behaviors

- Communication Layer

- Data transmission via Bluetooth (HC-05) & Wi-Fi

- Web application backend for monitoring & storage

- Application Layer

- Web dashboard (real-time overview for administrators)

- Mobile app (instant notifications for teachers/staff)

### Hardware & Software Requirements

- Hardware

- STM32 / ESP32 boards

- ESP32-Cam or WebCam

- Infrared sensors, environmental sensors

- Bluetooth HC-05 module

- NPU/GPU-supported processing device

- Software

- Multi-modal AI detection model

- Web Application (Dashboard + API)

- Mobile Application (Android/iOS)

### Advantages

- Real-time monitoring & alerts: Immediate notifications prevent delayed responses.

- Long-term safety tracking: Continuous monitoring for early intervention.

- Scalable deployment: Can be adapted for different kindergarten layouts.

- Reduced safety risks: Early detection of abuse, accidents, or unauthorized access.

### Future Work

- Expansion of detection categories (e.g., fire, hazardous materials).

- Cloud integration for cross-campus monitoring.

- AI model optimization for lightweight edge devices.

- Deployment in broader workplace safety and elderly care scenarios.

