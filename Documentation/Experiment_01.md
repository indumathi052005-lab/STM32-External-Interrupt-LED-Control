## STM32 External Interrupt-Based LED Control

## Project Overview

This experiment demonstrates external interrupt handling using the STM32F103C8T6 microcontroller based on the ARM Cortex-M3 processor.

A push button connected to PA0 generates an external interrupt through EXTI0. The interrupt service routine toggles an external LED connected to PA3.

## Hardware Used

- STM32F103C8T6 Blue Pill
- ST-LINK V2
- Push Button
- Red LED
- 220 Ω Resistor
- Breadboard
- Jumper Wires

## Hardware Connections

| STM32 Pin | Function |
|---|---|
| PA0 | Push Button Input |
| PA3 | External LED Output |
| GND | Common Ground |

### LED Connection
PA3 → 220 Ω resistor → LED anode → LED cathode → GND.

### Push Button Connection
PA0 → Push Button → GND.

The internal pull-up resistor is enabled for PA0.

## Peripheral Configuration

- RCC – Peripheral clock enable
- GPIO – Input/output configuration
- AFIO – EXTI source selection
- EXTI0 – Falling-edge interrupt detection
- NVIC – Interrupt management

## Working Principle

1. PA0 is configured as an input with an internal pull-up.
2. When the button is pressed, PA0 changes from HIGH to LOW.
3. EXTI0 detects the falling edge.
4. NVIC manages the interrupt request.
5. The Cortex-M3 executes `EXTI0_IRQHandler()`.
6. The ISR toggles the LED connected to PA3.

## Software and Tools

- Programming Language: Embedded C
- Microcontroller: STM32F103C8T6
- Processor Architecture: ARM Cortex-M3
- IDE: STM32CubeIDE
- Programming Method: Register-Level Programming
- HAL Libraries: Not used

## Result

Successfully implemented an external interrupt-based LED control system using STM32F103C8T6.

## Key Learning Outcomes

- GPIO configuration
- RCC peripheral clock enable
- AFIO configuration
- EXTI interrupt handling
- NVIC interrupt management
- Interrupt Service Routine implementation

## Future Improvements

- Software button debouncing
- Interrupt event flags
- Interrupt priority configuration
- Low-power interrupt-based applications

## Author

P. Indumathi

**Domain:** Embedded Systems | Embedded C | STM32 | ARM Cortex-M3
