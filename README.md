# STM32 External Interrupt-Based LED Control

A hands-on embedded systems experiment using the **STM32F103C8T6 (ARM Cortex-M3)** to control an external LED through a push-button-triggered interrupt.

### Key Features
- GPIO configuration using registers
- EXTI0 falling-edge detection
- NVIC interrupt configuration
- LED toggling using an ISR
- Implemented without HAL libraries

### Hardware
STM32 Blue Pill, push button, LED, 220 Ω resistor and ST-LINK V2.

### Technologies
Embedded C | STM32CubeIDE | Register-Level Programming

### Result
Successfully controlled an external LED using a hardware interrupt.

### Experiment Documentation
See [`Documentation/Experiment_01.md`](Documentation/Experiment_01.md) for detailed explanations, hardware connections, register configurations and source code.
## Hardware Setup

![STM32 Blue Pill Hardware Setup](Hardware/IMG_20261226_205441.jpg)

## Working Demonstration

[Watch the STM32 External Interrupt-Based LED Control Demo](Hardware/video_20261227_171719_edit.mp4)

