# 12-Channel Power Semiconductor Laboratory Controller

A modular, microcontroller-based laboratory device designed for generating, controlling, and synchronizing gate-drive signals for power semiconductor devices.

The system consists of two independent control sections:

- **6-Channel MOSFET/IGBT Controller:** Generates configurable PWM signals with adjustable frequency, duty cycle, phase shift, and dead time, suitable for power electronics converter experiments.
- **6-Channel SCR Controller:** Generates synchronized thyristor firing pulses with adjustable firing angles using Zero-Crossing Detection (ZCD).

## Key Features

- 12 independent control channels
- 6 PWM channels for MOSFET and IGBT applications
- 6 synchronized SCR triggering channels
- Adjustable PWM frequency and duty cycle
- Configurable phase shift and dead time
- SCR firing angle control from 0° to 180°
- Zero-crossing detection (ZCD) for synchronization
- 20×4 character LCD-based user interface with dedicated control buttons
- Preset profile storage and management
- Hardware emergency stop and output protection
- STM32-based embedded control architecture

## Laboratory Circuits and Experimental Applications

The device can be used to generate control signals for designing, implementing, and testing various power electronics circuits, including:

**MOSFET and IGBT-Based Circuits**

- DC-DC Buck Converter
- DC-DC Boost Converter
- DC-DC Buck-Boost Converter
- Interleaved DC-DC Converter
- One-, Two-, and Four-Quadrant Choppers
- Half-Bridge Converter
- Full-Bridge Converter
- Single-Phase SPWM Inverter
- Three-Phase SPWM Inverter
- Synchronous Rectifier
- Multilevel Converter Topologies, subject to channel and switching requirements

**SCR-Based Circuits**

- Single-Phase Half-Wave Controlled Rectifier
- Single-Phase Full-Wave Controlled Rectifier
- Single-Phase Fully Controlled Bridge Rectifier
- Three-Phase Half-Wave Controlled Rectifier
- Three-Phase Fully Controlled Bridge Rectifier
- Single-Phase AC Voltage Controller
- Three-Phase AC Voltage Controller
- Resistive and Inductive Load Power Control Circuits
- Thyristor-Based AC-DC Converters

## Project Objective

The objective of this project is to develop a versatile and reliable laboratory platform for generating and controlling gate-drive signals for power semiconductor devices.

By integrating MOSFET, IGBT, and SCR control capabilities into a single device, the system aims to provide a flexible platform for implementing and experimenting with a wide range of power electronics circuits in educational, research, and prototyping environments.

**Project Status:** Design and Development