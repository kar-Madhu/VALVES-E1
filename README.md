# VALVES-E1

### Visual Analyser for Logic Voltages & Embedded Systems - ESP32 Version 1

*A portable, standalone, multifunctional instrument for embedded electronics testing, debugging and signal analysis.*

![Platform](https://img.shields.io/badge/Platform-ESP32-blue)
![Language](https://img.shields.io/badge/Language-C%2B%2B-orange)
![Status](https://img.shields.io/badge/Status-Functional_Prototype-green)
![Version](https://img.shields.io/badge/Version-E1-blue)
![Cost](https://img.shields.io/badge/Prototype_Cost-Under_INR_1000-green)

## Overview

VALVES-E1 is a handheld embedded electronics diagnostic instrument designed to consolidate multiple testing, communication and signal generation utilities into a single, low-cost device.

Built around the ESP32 microcontroller, the instrument provides an integrated graphical interface, physical navigation controls and battery-powered operation, eliminating the need for a dedicated computer during routine embedded system debugging.

## Motivation

Embedded system development frequently requires multiple instruments and software utilities for signal acquisition, communication protocol debugging and actuator testing.

VALVES-E1 explores the feasibility of integrating these capabilities into a compact, affordable and standalone platform, making routine electronic diagnostics more accessible to students, researchers and embedded systems developers.

## Instrument Suite

### 1. Logic Analyser

- Six-channel simultaneous digital signal acquisition
- Multi-channel and individual-channel waveform visualisation
- Adjustable timebase
- Frequency and duty-cycle analysis
- High-speed acquisition benchmark of approximately 13.3 MSa/s

### 2. UART Terminal

- Serial data transmission and reception
- Selectable baud rates
- Automatic baud-rate detection
- On-device virtual keyboard
- Passive serial monitoring
- Real-time serial plotting
- AT command support through the virtual keyboard

### 3. I²C Analyser

- I²C device address scanning
- Register-level read and write operations
- Bus waveform visualisation
- Passive communication monitoring
- Bus diagnostics

### 4. Analog Oscilloscope

- Single and dual-channel analog signal acquisition
- Time-domain waveform visualisation
- Fast Fourier Transform (FFT)
- RMS measurement
- Digital signal filtering:
  - Low-pass filter
  - High-pass filter
  - Band-pass filter
  - Notch filter

### 5. PWM and Actuator Controller

- Adjustable PWM frequency and duty cycle
- Positional and continuous-rotation servo control
- Unidirectional ESC control
- Bidirectional ESC control

## Technical Specifications

| Parameter | Specification |
|---|---|
| Processing platform | ESP32 |
| Processor architecture | Dual-core Xtensa LX6 |
| Maximum CPU frequency | 240 MHz |
| Display | 0.96-inch monochrome OLED |
| User interface | Six-button navigation |
| Digital acquisition channels | 6 |
| Analog acquisition channels | Up to 2 |
| Peak benchmarked digital sampling rate | ~13.3 MSa/s |
| Communication protocols | UART, I²C |
| Signal generation | PWM |
| Nominal logic voltage | 3.3 V |
| Power source | Rechargeable 500 mAh Li-ion battery |
| Operating mode | Standalone |
| Prototype development cost | Under ₹1,000 |

## Performance Evaluation

Preliminary digital acquisition benchmarks were conducted using externally generated PWM signals.

| Input frequency | Observed frequency | Nominal duty cycle |
|---|---|---|
| 100 kHz | ~99.99 kHz | 50% |
| 2 MHz | ~2.00 MHz | 50% |
| 4 MHz | ~4.00 MHz | 50% |
| 5 MHz | ~5.00 MHz | 50% |

The acquisition subsystem demonstrated a peak sampling rate of approximately 13.3 MSa/s during dedicated benchmarking.

These results represent preliminary prototype measurements. The maximum acquisition sampling rate should not be interpreted as the usable signal bandwidth or guaranteed frequency measurement accuracy.

## Design Philosophy

- **Portability:** Handheld and battery-powered operation.
- **Independence:** No external computer required for routine operation.
- **Affordability:** Developed using readily available electronic components.
- **Versatility:** Multiple diagnostic and signal generation utilities within a unified interface.
- **Interactivity:** Support for both passive signal observation and active communication with embedded devices.

## Current Limitations

VALVES-E1 is a functional experimental prototype rather than a calibrated commercial measurement instrument.

- Inputs are restricted to compatible low-voltage signals.
- Analog acquisition is constrained by the native ADC characteristics of the ESP32.
- Negative voltage measurement is not currently supported.
- High-frequency waveform fidelity is limited by the acquisition sampling rate.
- Input protection and measurement accuracy require further development.
- The instrument is not designed for mains voltage measurements.

## Future Development

- Dedicated analog signal conditioning circuitry
- Bipolar analog voltage acquisition
- Improved input protection
- Extended communication protocol support
- Improved acquisition speed and timing accuracy
- Custom printed circuit board
- Improved power efficiency
- Compact protective enclosure
- Measurement calibration and characterisation

## Repository Scope

This repository serves as the public documentation and development showcase for VALVES-E1.

The firmware source code and detailed hardware implementation are currently maintained separately and are not publicly distributed.

## Developer

**Parth Kadam**

B.Tech. Electronics and Telecommunication Engineering

Sardar Patel Institute of Technology, Mumbai, India

## Copyright

Copyright © 2026 Parth Kadam. All rights reserved.
