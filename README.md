# ☀️ Smart Solar Tracking & Auto-Cleaning System

![ESP32](https://img.shields.io/badge/Platform-ESP32-blue?logo=espressif)
![Language](https://img.shields.io/badge/Language-C-lightgrey?logo=c)
![Framework](https://img.shields.io/badge/Framework-ESP--IDF-red)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
![License](https://img.shields.io/badge/License-MIT-yellow)

> An embedded IoT system that automatically tracks sunlight direction and triggers a self-cleaning mechanism — built on the ESP32 microcontroller using the ESP-IDF framework.

---

## 📌 Project Overview

Traditional solar panels are fixed in position, which limits their ability to capture maximum sunlight throughout the day. Environmental factors such as dust and snow further reduce efficiency if left unattended.

This project solves these problems by developing a **fully integrated solar tracking and auto-cleaning system** that:
- Automatically rotates the solar panel toward the brightest light source
- Detects low panel efficiency (below 25%) and triggers a cleaning response
- Provides a real-time web dashboard for live monitoring and manual control

---

## ✨ Features

| Feature | Description |
|---|---|
| 🔄 **Sun Tracking** | LDR sensors detect light intensity difference and rotate the panel via servo motor |
| 🧹 **Auto Cleaning** | Relay-based cleaning activates when panel efficiency drops below 25% |
| 🌐 **Web Interface** | Real-time dashboard hosted on ESP32 via Wi-Fi — no external server needed |
| 🕹️ **Dual Control Modes** | Switch between **AUTO** (sensor-driven) and **MANUAL** (user-controlled) modes |
| 📐 **Panel Angle Display** | Live panel angle and motor direction shown on the web dashboard |
| ⚡ **Low Power Design** | Compact and energy-efficient — suitable for remote or off-grid deployment |

---

## 🛠️ Hardware Components

- **ESP32 Microcontroller** — Core processing unit with built-in Wi-Fi
- **LDR Sensors (x2)** — Light Dependent Resistors for sunlight direction detection
- **MG996R Servo Motor** — High-torque metal gear motor for precise panel rotation
- **Relay Module** — Controls cleaning mechanism (heater + wiper simulation)
- **LEDs** — Visual indicators for relay/cleaning status
- **3D Printed Enclosure** — Custom housing for all components

---

## ⚙️ Software & Tools

- **ESP-IDF** — Espressif IoT Development Framework (C language)
- **FreeRTOS** — Real-time operating system for task management
- **ESP HTTP Server** — Web server hosted directly on ESP32
- **LEDC (PWM)** — Servo motor control via PWM signal
- **ADC** — Analog-to-digital conversion for LDR and solar sensor readings
- **VS Code + ESP-IDF Extension** — Development environment

---
solar-tracking-system/
├── main/
│   ├── solarNikitha.c       # Main application source file
│   └── CMakeLists.txt
├── CMakeLists.txt           # Top-level build configuration
├── sdkconfig                # ESP-IDF project configuration
└── README.md

## 🗂️ Project Structure


---

## 🚀 How It Works

### AUTO Mode
1. Two LDR sensors continuously measure light intensity from both sides
2. If the difference exceeds a threshold, the servo motor rotates the panel toward the brighter side
3. The solar power percentage is computed from an ADC reading
4. If power drops below **25%** (dust/snow detected), relay-controlled cleaning is triggered automatically

### MANUAL Mode
1. User accesses the web interface via Wi-Fi
2. Motor direction (Clockwise / Anti-clockwise / Stop) is controlled via on-screen buttons
3. Heater and wiper relays can be toggled independently

---

## 🌐 Web Interface

The ESP32 hosts a dynamic HTML dashboard accessible over Wi-Fi:

- 📊 **Solar Panel Power %** — Live efficiency reading
- 🧭 **Motor Direction** — Current servo state (CW / CCW / Optimal)
- 🌤️ **Environmental Condition** — Standard Exposure or Snow/Dust
- 📐 **Panel Angle** — Real-time angle in degrees
- 🔘 **Mode Toggle** — Switch between AUTO and MANUAL
- 💡 **Relay Controls** — Manual heater and wiper toggle (MANUAL mode)

> The page auto-refreshes every 1 second for live updates — no page reload required.

---

## 📊 System Performance

- ✅ Sensor accuracy validated across multiple light conditions
- ✅ Motor responsiveness confirmed with fine-tuned PWM values
- ✅ Real-time web interface updates tested and verified
- ✅ Relay activation triggers reliably at the 25% threshold
- ✅ AUTO and MANUAL modes both validated end-to-end

> Research shows that LDR-based solar tracking can improve energy output by **15–30%** compared to fixed panel installations.

---

## 🔌 Pin Configuration

| Component | GPIO Pin |
|---|---|
| LDR Sensor 1 | GPIO36 (ADC1_CH0) |
| LDR Sensor 2 | GPIO39 (ADC1_CH3) |
| Solar Sensor | GPIO34 (ADC1_CH6) |
| Servo Motor (PWM) | GPIO21 |
| Heater LED (Relay 1) | GPIO4 |
| Wiper LED (Relay 2) | GPIO19 |

---

## 📈 Future Improvements

- 🔧 Integrate a physical motorized brush or wiper for actual panel cleaning
- 🔋 Add dedicated voltage regulator for stable power delivery during motor operation
- ☁️ Enable cloud storage / SD card logging for long-term performance analysis
- 📱 Optimize web interface for mobile responsiveness
- 📡 Add fault alert notifications via the web dashboard


**Faculty Advisor:** Xiao Ming Guo  
**Course:** ELNC-6012 — Electronics and Embedded Systems Development  
**Institution:** Fanshawe College, London, Ontario  
**Date:** April 2025


