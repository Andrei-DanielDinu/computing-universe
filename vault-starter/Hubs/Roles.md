# Roles hub

> One note like this per role. A role note lists typical responsibilities, a resume keyword list,
> and every application kind that leads to it. The Dataview query below auto-lists application-kind
> notes whose `roles` frontmatter contains this role.

Example role — **Embedded Firmware Engineer**

## Typical responsibilities
- Write and debug C/C++ on microcontrollers and RTOS (FreeRTOS/Zephyr)
- Read datasheets, bring up boards, and write device drivers (GPIO, UART, SPI, I2C, CAN, BLE)
- Do low-level debugging with logic analyzers, JTAG/SWD, and oscilloscopes
- Own firmware update, power management, and memory budgets

## Resume keywords
C, C++, RTOS, FreeRTOS, Zephyr, ARM Cortex-M, STM32, ESP32, nRF52, UART, SPI, I2C, CAN, BLE,
device drivers, bootloader, JTAG, SWD, low-power, unit testing, MISRA

## Application kinds that lead to this role
- [[Domains/09-Robotics-IoT-Embedded/flight-controller-firmware|Flight controller firmware]]
- (…) — the full vault lists every kind that references this role

## Auto-list (Dataview)
```dataview
TABLE difficulty, domain, stack FROM "Domains"
WHERE contains(roles, "Embedded Firmware Engineer")
SORT domain ASC
```
