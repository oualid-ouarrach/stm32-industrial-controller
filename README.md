# STM32 Industrial Controller

A personal embedded systems project based on the STM32F103C8T6 microcontroller. The goal is to develop a simple industrial control prototype using Embedded C and STM32 HAL, with sensor acquisition, PWM control and serial monitoring.

## Current features

- Start/stop control with two states: IDLE and RUNNING
- Push button with 40 ms software debounce
- 12-bit ADC acquisition every 100 ms
- LED blinking controlled by the analog input
- 1 kHz PWM output with adjustable duty cycle
- UART telemetry every 200 ms
- MATLAB script for real-time monitoring

## How it works

The system starts in IDLE with the PWM output at 0%. Pressing the button switches it to RUNNING. The analog input then controls the PWM duty cycle and the LED blinking interval. Pressing the button again stops both outputs.

The firmware uses `HAL_GetTick()` for periodic tasks instead of fixed application delays. ADC polling and UART transmission use synchronous HAL functions.

```mermaid
flowchart LR
    A[Analog input] --> B[STM32 ADC]
    C[Start/stop button] --> D[System control]
    B --> D
    D --> E[PWM output]
    D --> F[Status LED]
    D --> G[UART]
    G --> H[MATLAB monitor]
```

## Pin configuration

| Pin | Function |
| --- | --- |
| PA0 | Status LED |
| PA1 | Start/stop button |
| PA2 | ADC1_IN2 |
| PA6 | TIM3_CH1 PWM |
| PA9 | USART1 TX |
| PA10 | USART1 RX |

The system clock is 8 MHz (HSI). TIM3 uses a prescaler of 7 and an auto-reload value of 999 to generate a 1 kHz PWM signal.

## Development tools

STM32CubeIDE, STM32CubeMX, Embedded C, STM32 HAL, Proteus and MATLAB.

## Build and monitoring

Clone the repository:

```bash
git clone https://github.com/oualid-ouarrach/stm32-industrial-controller.git
```

Import the project into STM32CubeIDE and build it. The peripheral configuration is available in [STM32_LED_Test.ioc](STM32_LED_Test.ioc). Check the debug settings before flashing a physical board, as the current configuration disables SWJ.

For UART monitoring, use a compatible 3.3 V serial interface with common ground, or a virtual serial port connection with Proteus.

The UART configuration is 115200 baud, 8N1. The firmware sends data in the following format:

```text
M5,time_ms,adc_raw,adc_mV,pwm_percent,state
```

State 0 means IDLE and state 1 means RUNNING.

To display the ADC voltage, PWM duty cycle and system state, run the following commands in MATLAB from the project folder:

```matlab
addpath('matlab')
stm32_m5_monitor("COM4")
```

Replace COM4 with your serial port.

## Project structure

- [Core/](Core/) — application code and peripheral initialization
- [Drivers/](Drivers/) — STM32 HAL and CMSIS
- [matlab/](matlab/) — serial monitoring script
- `STM32_LED_Test.ioc` — CubeMX configuration

## Project status

The current firmware is at milestone M5. GPIO, ADC, PWM and UART are implemented in the source code, together with the MATLAB monitoring script.

The next steps are documented hardware tests, fault detection and watchdog integration. Physical validation results for this milestone are not yet included in the repository.
