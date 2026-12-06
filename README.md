# 12-Channel Laboratory Power Semiconductor Controller

A modular, microcontroller-based laboratory instrument designed for generating, controlling, and synchronizing gate control signals for power semiconductor devices.

The system consists of two independent control sections:

- **6-Channel MOSFET/IGBT Controller:** Generates configurable PWM signals with adjustable frequency, duty cycle, phase shift, and dead-time for power electronic converters and inverter applications.
- **6-Channel SCR Controller:** Generates synchronized thyristor firing pulses with adjustable firing angles using Zero-Crossing Detection (ZCD).

## Key Features

- 12 independent control channels
- 6 PWM channels for MOSFET and IGBT applications
- 6 synchronized firing channels for SCR applications
- Adjustable PWM frequency and duty cycle
- Configurable phase shift and dead-time
- SCR firing angle control (0°–180°)
- Zero-Crossing Detection (ZCD) synchronization
- LCD 20×4 user interface
- Rotary encoder and dedicated control buttons
- Preset profile storage and management
- Hardware-based emergency stop and output protection
- STM32-based embedded control architecture

## Applications

- DC-DC converters (Buck, Boost, Interleaved)
- Single-phase and three-phase inverters
- Half-bridge and full-bridge converters
- Sinusoidal PWM (SPWM) experiments
- Controlled rectifiers
- Thyristor-based power control
- Power electronics education and laboratory testing

## Project Objective

The objective is to develop a versatile and reliable laboratory platform that simplifies gate signal generation and control for power semiconductor experiments.

By integrating MOSFET, IGBT, and SCR control capabilities into a single instrument, the platform aims to provide a flexible tool for electronics laboratories, engineering education, prototyping, and power electronics research.

**Project Status:** Design and development
