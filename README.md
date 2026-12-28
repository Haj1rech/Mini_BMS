# Mini BMS — Battery Management System on STM32 + FreeRTOS

A small Battery Management System built on an **STM32 Nucleo-L476RG** with **FreeRTOS (CMSIS-RTOS v2)**.
It measures a cell voltage and a temperature, decides whether the battery is in a **Normal**, **Alert** or **Fault** state,
shows the state on the board LED, and reports the data over **UART** and **CAN** (loopback mode).

A potentiometer simulates the battery voltage, and the STM32's internal sensor provides the temperature.

## Features

- **ADC measurement** of voltage (channel 5, PA0) and internal temperature sensor, with ADC calibration
- **3 FreeRTOS tasks** with different priorities, linked by **2 message queues**
- **State machine** Normal / Alert / Fault, modelled in UML (Modelio) and checked against the code
- **LED feedback**: steady (Normal), slow blink 500 ms (Alert), fast blink 100 ms (Fault)
- **UART output** at 115 200 baud, readable in any serial terminal
- **CAN 2.0A frame** (ID `0x100`, 500 kbit/s) sent and received in loopback mode




https://github.com/user-attachments/assets/9eec1cf9-2c3c-4ecf-9564-c46748925bb5



## Architecture

![FreeRTOS architecture](architecture.png)

| Task | Priority | Role |
|---|---|---|
| MeasureTask | Normal | Reads voltage and temperature every 100 ms, posts them to `MeasureQueue` |
| SafetyTask | AboveNormal | Runs the state machine, drives the LED, forwards data to `CommQueue` |
| CommTask | Low | Sends a text line over UART and a CAN frame (slow, not time-critical) |

SafetyTask has the highest priority so that a slow UART transmission can never delay the safety decision.

## State machine

![State machine](state_machine_diagram.png)

Thresholds are scaled to the 0–3.3 V potentiometer range so every state can be tested by hand.
From any state, only one transition guard can be true at a time.

<img width="519" height="170" alt="state_machine_modelio" src="https://github.com/user-attachments/assets/c011a933-37ad-45bc-884e-d99227e42ef1" />


## Hardware and wiring

| Component | Connection |
|---|---|
| STM32 Nucleo-L476RG | USB to PC (power, programming, virtual COM port) |
| Potentiometer 5 kΩ (linear) | outer pins → 3V3 and GND, wiper → A0 (PA0) |

## Outputs




https://github.com/user-attachments/assets/2658ac90-b5e2-4b36-b870-aa776fde1f66



**UART** (115 200 baud, 8N1), one line every 100 ms:

```
V=2850 mV  T=28 C  NORMAL
V=2210 mV  T=28 C  ALERTE
V=1540 mV  T=28 C  DEFAUT
```

**CAN frame** (standard ID `0x100`, DLC 4, 500 kbit/s):

| Byte | Content |
|---|---|
| 0 | Voltage in mV, high byte (MSB) |
| 1 | Voltage in mV, low byte (LSB) |
| 2 | Temperature in °C |
| 3 | State (0 = Normal, 1 = Alert, 2 = Fault) |

In loopback mode the frame is received back and decoded, which validates the full TX/RX path without a transceiver.

## Build and run

1. Open `Mini BMS.ioc` in STM32CubeMX (or STM32CubeIDE) and click **Generate Code**.
   The `Drivers` and `Middlewares` folders are not stored in this repository; CubeMX regenerates them.
2. Open the project in STM32CubeIDE, build, and flash the Nucleo board.
3. Open a serial terminal on the ST-Link virtual COM port at 115 200 baud.
4. Turn the potentiometer and watch the state change on the LED and in the terminal.

## Project structure

```
Core/Inc/main.h      → shared types: BMS_Data_t, BMS_State_t
Core/Src/main.c      → tasks, ADC reading, state machine, UART and CAN
Mini BMS.ioc         → CubeMX configuration (pins, ADC, UART, CAN, FreeRTOS)
```

## Next steps

- Real CAN bus with an SN65HVD230 transceiver (switch CAN mode from Loopback to Normal)
- Latched fault with manual reset, and hysteresis on thresholds
- Averaging of ADC samples to reduce noise
- Independent watchdog (IWDG) supervision
- Buzzer alarm in Fault state

## Author

Hajar ECHAIBI — Embedded systems engineer
[LinkedIn](https://linkedin.com/in/hajar-echaibi-7b23ba198)
