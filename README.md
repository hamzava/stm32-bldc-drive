# ⚡ Sensorless 3-Phase BLDC Motor Driver  
### Using STM32F411RE + IR2110 Gate Drivers + IRF3205

> 📌 **Recommended Reading:**  
> Please refer to `/Docs/BLDC Project Report.pdf` first for a detailed explanation of the architecture, technical challenges encountered, and lessons learned during development.  
> This repository documents a prototype exploration and does not represent a finalized, fully validated motor drive system.

◆ This project represents an exploration into low-level complementary PWM control, high-side bootstrap driving, and discrete 3-phase inverter design using STM32 advanced timers.

---

## ◆ Project Overview

🟥 This project is a  3-phase BLDC motor driver prototype built using:

 - **STM32F411RE** (Advanced Timer – Complementary PWM)
 - **IR2110 High/Low Side Gate Drivers**
 - IRF3205 N-Channel MOSFET Half-Bridges
 - Bootstrap High-Side Supply Topology

🟥 The objective was to implement manual commutation for a sensorless BLDC motor using complementary PWM outputs from the MCU’s advanced timer (TIM1), with register-level control. Sensorless control from the motor's BEMF was the end goal and is not finished.

This prototype focused on:

✔ BLDC Motor Control Algorithm
✔ Complementary PWM generation  
✔ Gate driver bootstrap behavior  
✔ Register-level commutation control  
✔ Hardware–firmware synchronization  

---
## ◆ Repository Structure
/Hardware
- ├── KiCad_Project
- ├── Gerbers
- ├── Schematics_PDF
- ├── PCB_Images

/Firmware

/Videos

/Docs
- ├── Datasheets
- ├── Resources_Used > ***All the files used to learn about technologies involved in this project***
- ├── BLDC Project Report.pdf

---

## ◆ Status

✅ Six-step commutation table driving TIM1 complementary PWM at 20 kHz with 2 µs dead time  
✅ All outputs change step together, using preload registers and the COM event  
🟡 BEMF zero-crossing detection was prototyped but is disabled in the current code  

`main.c` is a bench-test build: it holds each step for a long time so pin voltages can be measured. Work stopped when a TIM1 output pin on the development board was damaged. The project report covers this and the lessons learned.

The design continues in [foc-actuator-driver](https://github.com/hamzava/foc-actuator-driver), which uses an integrated gate driver.


