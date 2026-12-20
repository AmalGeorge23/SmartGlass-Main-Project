# AI-Powered Smart Glass for the Visually Impaired

![AI-Powered Smart Glass Overview Banner](docs/images/smart-glass-banner.jpg)

An intelligent, 3D-printed wearable assistive platform designed to enhance independence, safety, and well-being for visually impaired individuals. By combining edge-level processing with remote server offloading, the system delivers real-time environmental awareness, reading assistance, health monitoring, and guardian-linked location tracking.

---

## Table of Contents
- [Overview](#overview)
- [Key Features](#key-features)
- [System Architecture](#system-architecture)
- [Hardware Components](#hardware-components)
- [Software & Technology Stack](#software--technology-stack)
- [How It Works](#how-it-works)
- [Setup & Installation](#setup--installation)
- [Guardian Companion Mobile App](#guardian-companion-mobile-app)
- [Future Scope](#future-scope)
- [License](#license)

---

## Overview

Visually impaired individuals frequently face significant challenges navigating unfamiliar environments, recognizing people and objects, and reading printed text. This often leads to reduced personal safety and increased dependence on others.

This project addresses these challenges with a lightweight **Smart Glass** platform powered by a **Raspberry Pi Zero 2 W** and a **Pi Camera Module 3**. To balance on-device wearable constraints with the heavy computational requirements of computer vision and AI, the system uses a hybrid architecture:

* **Local (Edge) Processing:** Immediate obstacle detection, voice command interpretation, sensor polling, and audio output alerts are handled locally on-device to ensure ultra-low latency.
* **Remote AI Server Offloading:** Computationally intensive tasks—face recognition, object identification, and Optical Character Recognition (OCR)—are securely offloaded to a remote processing server via a tunneling service.

---

## Key Features

* 👁️ **Face Recognition:** Identifies known individuals in real time and announces them via audio feedback.
* 📦 **Object Identification:** Detects and classifies surrounding obstacles and everyday items to improve situational awareness.
* ⚠️ **Obstacle Detection & Alerts:** Processes proximity hazards on-device for immediate, low-latency audio warnings.
* 📖 **Reading Assistance (OCR):** Captures printed text and converts it to speech for books, labels, and signs.
* 🗣️ **Voice Command Control:** Hands-free mode selection through intuitive voice prompts.
* 💓 **Health Monitoring:** Continuous heart rate and blood oxygen saturation ($\text{SpO}_2$) tracking using a **MAX30102** sensor.
* 📍 **GPS Tracking & SOS Alerts:** Real-time location tracking via a **GP-02 GNSS kit**, logged to the cloud with automatic SOS emergency alerts sent to guardians in critical health conditions.
* 🕶️ **Ergonomic 3D-Printed Frame:** Custom-designed, balanced, and 3D-printed frame optimized for everyday wearable comfort.

---

## System Architecture

![System Architecture & Data Flow](docs/images/system-architecture.jpg)

The data flow spans three major layers:
1. **Wearable Edge:** Captures visual feed, voice input, health vitals, and GNSS coordinates; processes critical local audio alerts.
2. **Secure Tunneling & Remote Server:** Streams video frames securely to remote GPU-accelerated servers executing deep learning models (Face Recognition, YOLO/Object Detection, Tesseract/OCR).
3. **Cloud & Guardian Ecosystem:** Telemetry is pushed to a cloud database, instantly updating the companion mobile application with live GPS tracking, health metrics, and automated SOS notifications.

---

## Hardware Components

![Hardware Components Stack](docs/images/hardware-stack.jpg)

| Component | Specification | Function / Role |
| :--- | :--- | :--- |
| **Raspberry Pi Zero 2 W** | Quad-core 64-bit ARM Cortex-A53, 512MB RAM, Wi-Fi & BLE | Central on-device edge processing, sensor polling, local hazard logic, and remote streaming. |
| **Pi Camera Module 3** | 12 MP Sony IMX708 sensor, Powered Autofocus | Capture of high-resolution visual input for face, object, and text detection. |
| **MAX30102 Sensor** | Integrated Pulse Oximeter & Heart-Rate Module ($\text{I}^2\text{C}$) | Continuous vital sign monitoring (Heart Rate & $\text{SpO}_2$) positioned near the temple. |
| **GP-02 GNSS Kit** | Multi-constellation GPS/BDS Module (UART) | Accurate real-time geographic tracking for location mapping and emergency alerts. |
| **Audio Output** | Earphone / Bone Conduction speaker | Low-latency auditory guidance, text-to-speech, and obstacle warnings. |
| **Microphone Module** | Compact USB / MEMS Microphone | Audio capture for user voice-command mode selection. |
| **Enclosure** | 3D-Printed PLA / PETG Frame | Lightweight, ergonomic, 3D-printed wearable chassis housing electronics securely. |

---

## Software & Technology Stack

- **On-Device OS:** Raspberry Pi OS (64-bit Lite)
- **Programming Languages:** Python, C/C++
- **Edge Frameworks:** OpenCV, PyTTSx3 / Espeak, gTTS, edge audio feedback
- **Remote Server:** Python, OpenCV, Face Recognition (dlib/InsightFace), YOLO, Tesseract OCR / EasyOCR, PyTorch
- **Tunneling & Communication:** ngrok / SSH Tunneling, WebSocket / gRPC protocol
- **Backend & Mobile:** Cloud database (Firebase / MQTT), mobile companion application (Flutter / React Native)

---

sudo raspi-config
# Enable I2C, Serial Port (UART), and Camera Interface
