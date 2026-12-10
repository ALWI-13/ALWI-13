<div align="center">

# Alwin T R

**Embedded Systems & Robotics Engineer**

Kochi, Kerala, India · [Portfolio](https://alwintr.github.io) · [LinkedIn](https://www.linkedin.com/in/alwin-t-r-) · [GitHub](https://github.com/ALWINTR) · [Email](mailto:alwintr2003@gmail.com)

</div>

---

### Profile Overview

Embedded Systems and Robotics Engineer specializing in deterministic real-time firmware architecture (`FreeRTOS` / Bare-Metal C & Modern C++), ROS 2 autonomous navigation, multi-axis closed-form inverse kinematics, edge reinforcement learning, and industrial sensor fusion across **ESP32 / ESP32-S3 / C3**, **STM32 (ARM Cortex-M)**, **PIC16F877A**, and **ATmega328P** targets.

---

### Core Technical Matrix

| Domain | Technologies & Architecture |
| :--- | :--- |
| **Microcontrollers & Compute** | ESP32 (Xtensa LX6 / ESP32-S3 / C3), STM32 (ARM Cortex-M), Microchip PIC16F877A, ATmega328P, Raspberry Pi 4 |
| **Firmware & Real-Time OS** | FreeRTOS (Dual-Core Pinning, Mutexes, ISRs, Queues), Bare-Metal C, C++17, PIC XC8 / Assembly, Python 3 |
| **Robotics & Edge AI** | ROS 2 (Humble), Nav2, 2D SLAM, On-Device Q-Learning, YOLOv8 / OpenCV, Closed-Form Kinematics, Quintic Trajectories |
| **Buses, Radar & Actuation** | CAN Bus, High-Speed SPI, I2C (400 kHz), UART Frame Parsers, I2S Audio DAC, 24 GHz FMCW mmWave Radar, PCA9685 PWM |
| **Toolchains & Verification** | ESP-IDF, PlatformIO, STM32CubeIDE, MPLAB X, Proteus VSM, Git & GitHub CLI, Ubuntu Linux |

---

### Featured Flagship Repositories

| Project | Stack | Engineering Highlights |
| :--- | :--- | :--- |
| **[ESP32-6DOF-Bipedal-Robot](https://github.com/ALWINTR/ESP32-6DOF-Bipedal-Robot)** | `ESP32` `FreeRTOS` `PCA9685` `C++17` | Dual-core FreeRTOS locomotion engine running a deterministic 50 Hz Core 1 kinematics loop with quintic swing trajectories and an async telemetry studio on Core 0. |
| **[ESP32-QLearning-2WD-Robot](https://github.com/ALWINTR/ESP32-QLearning-2WD-Robot)** | `ESP32` `Q-Learning` `NVS Flash` `LEDC` | On-device Bellman Q-Learning reinforcement learning rover persisting trained Q-tables in NVS flash with live Wi-Fi telemetry and serial CLI diagnostics. |
| **[ESP32-mmWave-Presence-Radar](https://github.com/ALWINTR/ESP32-mmWave-Presence-Radar)** | `ESP32` `HLK-LD2410C` `24GHz FMCW` `UART` | Sub-millimeter human presence and respiration monitor parsing 115200-baud UART radar frames across 8 discrete spatial range gates up to 6 meters. |
| **[AI-Camera-People-Counter](https://github.com/ALWINTR/AI-Camera-People-Counter)** | `Python` `YOLOv8` `OpenCV` `Flask` | Bidirectional computer-vision occupancy tracker with ByteTrack / centroid ID tracking, tripwire logic, REST API, and CSV analytics export. |
| **[Autonomous-Reconnaissance-Rover](https://github.com/ALWINTR/Autonomous-Reconnaissance-Rover)** | `ESP32-CAM` `Arduino` `MQ-2` `Inductive` | Tele-operated 4WD surveillance rover with low-latency Wi-Fi UDP video streaming, gas leak sensing, inductive metal detection, and signal-drop braking. |
| **[PIC16F877A-RFID-Access-Control](https://github.com/ALWINTR/PIC16F877A-RFID-Access-Control)** | `PIC16F877A` `MFRC522` `SPI` `XC8` | Bare-metal 8-bit PIC firmware driving a 13.56 MHz RFID reader over hardware MSSP SPI with internal EEPROM whitelist authentication and 16x2 LCD UI. |
| **[ESP32-PCA9685-Servo-Kinematics](https://github.com/ALWINTR/ESP32-PCA9685-Servo-Kinematics)** | `ESP32` `PCA9685` `C++` `Preferences` | Multi-servo kinematic actuation controller featuring quintic zero-jerk trajectories, NVS angular calibration, and a Wi-Fi motion server. |
| **[Multi-Material-Waste-Sorter](https://github.com/ALWINTR/Multi-Material-Waste-Sorter)** | `NEMA 17` `A4988` `Inductive` `Servo` | Closed-loop automated classification carousel integrating 1/16 microstepped indexing, optical drop detection, inductive sensing, and servo chute routing. |

---

### Additional Open-Source Systems

#### Robotics, Actuation & Control
* **[Autonomous-Fire-Extinguisher-Robot](https://github.com/ALWINTR/Autonomous-Fire-Extinguisher-Robot)** — Flame-tracking rover with pump relay actuation and sweeping servo nozzle
* **[Arduino-Human-Following-Robot](https://github.com/ALWINTR/Arduino-Human-Following-Robot)** — Ultrasonic target-tracking rover with SSD1306 I2C OLED status HUD
* **[Arduino-Edge-Avoidance-Robot](https://github.com/ALWINTR/Arduino-Edge-Avoidance-Robot)** — Dual downward-facing ultrasonic cliff and tabletop edge-avoidance rover
* **[Arduino-Obstacle-Avoidance-Rover](https://github.com/ALWINTR/Arduino-Obstacle-Avoidance-Rover)** — Servo-scanning sonar rover supporting L293D shield and L298N drivers
* **[ESP32-Limit-Switch-Motor-Control](https://github.com/ALWINTR/ESP32-Limit-Switch-Motor-Control)** — Reciprocating linear actuator with hardware endstops and H-bridge deadtime protection
* **[Smooth-Easing-Servo-Controller](https://github.com/ALWINTR/Smooth-Easing-Servo-Controller)** — Non-blocking cubic easing servo velocity modulation

#### Embedded IoT, Displays & Edge Vision
* **[ESP32-S3-Touch-Web-Relay-Panel](https://github.com/ALWINTR/ESP32-S3-Touch-Web-Relay-Panel)** — 2.8" SPI TFT touch smart-home relay panel with synced web server
* **[ESP32-S3-TFT-Handheld-Gamepad](https://github.com/ALWINTR/ESP32-S3-TFT-Handheld-Gamepad)** — ESP32-S3 2.8" ILI9341 TFT console with SD slot and 12 tactile buttons
* **[ESP32-MAX30102-Pulse-Oximeter](https://github.com/ALWINTR/ESP32-MAX30102-Pulse-Oximeter)** — Optical PPG heart rate (BPM) and SpO2 telemetry monitor
* **[Seismic-Early-Warning-System](https://github.com/ALWINTR/Seismic-Early-Warning-System)** — 100 Hz 3-axis accelerometer RMS seismic detector and OLED waveform monitor
* **[ESP32-C3-Landslide-LCD-Monitor](https://github.com/ALWINTR/ESP32-C3-Landslide-LCD-Monitor)** — Soil-saturation landslide alert monitor with I2C LCD auto-scanner
* **[Webcam-ePTZ-Auto-Framing](https://github.com/ALWINTR/Webcam-ePTZ-Auto-Framing)** — Python YOLOv8 + OpenCV virtual Pan-Tilt-Zoom (ePTZ) subject auto-framing tracker

---

<div align="center">

[Portfolio](https://alwintr.github.io) · [LinkedIn](https://www.linkedin.com/in/alwin-t-r-) · [alwintr2003@gmail.com](mailto:alwintr2003@gmail.com)

</div>
