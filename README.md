# STM32 Industrial Controller

An embedded C firmware prototype for the STM32F103C8T6, developed with STM32CubeIDE and STM32 HAL. It combines analog acquisition, start/stop control, PWM output and serial telemetry in a single microcontroller application.

## Current implementation — Milestone 5

| Function | Implementation |
| --- | --- |
| System control | IDLE and RUNNING states, toggled by an active-low push button |
| Digital input | Software debounce of 40 ms |
| Analog acquisition | 12-bit ADC1, sampled every 100 ms |
| Status LED | ADC-dependent toggle interval of 150–1000 ms while running |
| PWM | TIM3 channel 1, 1 kHz, ADC-controlled duty cycle |
| Serial telemetry | USART1, 115200 baud, 8N1, nominally every 200 ms |
| Monitoring | MATLAB serial reader with live ADC, PWM and state plots |

The firmware starts in IDLE with the PWM output at 0%. In RUNNING, the analog input controls both the PWM duty cycle and LED toggle interval. Returning to IDLE switches off the LED and sets the PWM duty cycle to zero.

Periodic operations use `HAL_GetTick()` rather than fixed application delays. ADC polling and UART transmission remain synchronous HAL operations with bounded timeouts.

## Architecture

```mermaid
flowchart LR
    B[Start/stop button] --> S[State control]
    A[Analog input] --> ADC[ADC1]
    ADC --> P[PWM calculation]
    ADC --> L[LED timing]
    S --> P
    S --> L
    P --> T[TIM3 PWM]
    L --> G[GPIO LED]
    ADC --> U[USART1 telemetry]
    S --> U
    P --> U
    U --> M[MATLAB monitor]
```

## Pin assignment

| Pin | Peripheral | Function |
| --- | --- | --- |
| PA0 | GPIO output | Status LED |
| PA1 | GPIO input with pull-up | Active-low start/stop button |
| PA2 | ADC1_IN2 | Analog input |
| PA6 | TIM3_CH1 | PWM output |
| PA9 | USART1_TX | Telemetry output |
| PA10 | USART1_RX | UART receive |

The system clock uses the internal 8 MHz HSI oscillator. TIM3 uses a prescaler of 7 and an auto-reload value of 999, giving a nominal PWM frequency of 8 MHz / (8 × 1000) = 1 kHz.

## Build and monitoring

Clone the project:

```sh
git clone https://github.com/oualid-ouarrach/stm32-industrial-controller.git
cd stm32-industrial-controller
```

Import the existing project into STM32CubeIDE and build it. The CubeMX configuration is stored in [STM32_LED_Test.ioc](STM32_LED_Test.ioc). Review the clock, peripheral settings and debug interface before regenerating code or flashing a physical target; the current MSP configuration disables SWJ.

For serial monitoring, connect the UART to a compatible 3.3 V serial interface, or use a paired virtual serial connection with Proteus. Use a common ground for a physical connection.

The firmware emits CSV-style records:

```text
M5,time_ms,adc_raw,adc_mV,pwm_percent,state
```

Here, the first field is a fixed prefix and the remaining fields are numeric values. State 0 represents IDLE and state 1 represents RUNNING.

From the repository root in MATLAB:

```matlab
addpath('matlab')
stm32_m5_monitor("COM4")
```

Replace COM4 with the actual receiving serial port. The monitor plots the estimated ADC voltage, PWM duty cycle and operating state. Close the figure to end monitoring.

## Repository layout

| Path | Contents |
| --- | --- |
| [Core/](Core/) | Application firmware and peripheral initialization |
| [Drivers/](Drivers/) | STM32 HAL and CMSIS |
| [matlab/](matlab/) | UART telemetry monitor |
| [STM32_LED_Test.ioc](STM32_LED_Test.ioc) | CubeMX configuration |
| STM32F103C8TX_FLASH.ld | Linker script |

## Verification and next steps

The repository contains the M5 firmware and monitoring script. Build, simulation and physical-target test results for this milestone are not documented here.

Recommended verification includes button debounce, ADC endpoint measurements, PWM frequency and duty-cycle checks, start/stop transitions and UART frame reception. Fault handling, watchdog integration and documented hardware validation remain future work. This is a development prototype, not a production industrial controller.
