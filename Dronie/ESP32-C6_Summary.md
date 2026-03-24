# ESP32-C6-MINI-1 / MINI-1U Datasheet Summary

This document provides a summary of the pinout, strapping pins, and important electrical characteristics for the ESP32-C6-MINI-1 and ESP32-C6-MINI-1U modules.

## 1. Pin Definitions and Functions

The module features 53 pins, including power, ground, and multi-functional GPIOs.

| Pin Name | Pin No. | Type | Function / Peripheral Mapping |
| :--- | :--- | :--- | :--- |
| **GND** | 1, 2, 11, 14, 36-53 | P | Ground |
| **3V3** | 3 | P | Power supply (3.0 V ~ 3.6 V) |
| **NC** | 4, 7, 21, 32-35 | — | No connection |
| **IO2** | 5 | I/O/T | GPIO2, LP_GPIO2, LP_UART_RTSN, ADC1_CH2, FSPIQ |
| **IO3** | 6 | I/O/T | GPIO3, LP_GPIO3, LP_UART_CTSN, ADC1_CH3 |
| **EN** | 8 | I | **Chip Enable**: High: enables chip; Low: powers off. **Do not leave floating.** |
| **IO4** | 9 | I/O/T | MTMS, GPIO4, LP_GPIO4, LP_UART_RXD, ADC1_CH4, FSPIHD |
| **IO5** | 10 | I/O/T | MTDI, GPIO5, LP_GPIO5, LP_UART_TXD, ADC1_CH5, FSPIWP |
| **IO0** | 12 | I/O/T | GPIO0, XTAL_32K_P, LP_GPIO0, LP_UART_DTRN, ADC1_CH0 |
| **IO1** | 13 | I/O/T | GPIO1, XTAL_32K_N, LP_GPIO1, LP_UART_DSRN, ADC1_CH1 |
| **IO6** | 15 | I/O/T | MTCK, GPIO6, LP_GPIO6, LP_I2C_SDA, ADC1_CH6, FSPICLK |
| **IO7** | 16 | I/O/T | MTDO, GPIO7, LP_GPIO7, LP_I2C_SCL, FSPID |
| **IO12** | 17 | I/O/T | GPIO12, USB_D- |
| **IO13** | 18 | I/O/T | GPIO13, USB_D+ |
| **IO14** | 19 | I/O/T | GPIO14 |
| **IO15** | 20 | I/O/T | GPIO15 (JTAG Signal Source Control) |
| **IO8** | 22 | I/O/T | GPIO8 (**Strapping Pin**: Multiple functions) |
| **IO9** | 23 | I/O/T | GPIO9 (**Strapping Pin**: Boot Mode) |
| **IO18** | 24 | I/O/T | GPIO18, SDIO_CMD, FSPICS2 |
| **IO19** | 25 | I/O/T | GPIO19, SDIO_CLK, FSPICS3 |
| **IO20** | 26 | I/O/T | GPIO20, SDIO_DATA0, FSPICS4 |
| **IO21** | 27 | I/O/T | GPIO21, SDIO_DATA1, FSPICS5 |
| **IO22** | 28 | I/O/T | GPIO22, SDIO_DATA2 |
| **IO23** | 29 | I/O/T | GPIO23, SDIO_DATA3 |
| **RXD0** | 30 | I/O/T | U0RXD, GPIO17, FSPICS1 |
| **TXD0** | 31 | I/O/T | U0TXD, GPIO16, FSPICS0 |

*Type: P = Power; I = Input; O = Output; T = High Impedance.*

---

## 2. Important Information

### Strapping Pins (Bootstrap Pins)
The logic levels on these pins during the release of reset (power-on reset, RTC watchdog reset, etc.) determine the chip's boot mode.

| Boot Mode | GPIO8 | GPIO9 |
| :--- | :--- | :--- |
| **SPI Boot (Normal)** | Any value | 1 (Default: Internal Pull-Up) |
| **Download Boot** | 1 | 0 |

*   **Note:** Download Boot allows flashing via USB-Serial-JTAG, UART, and SDIO.

### Critical Pin Connections
*   **EN (Chip Enable):** Must be pulled high to 3.3V for the module to run. It's recommended to use an RC circuit (e.g., 10kΩ resistor and 0.1μF - 1μF capacitor) to reset the chip properly during power-up.
*   **GPIO15 (JTAG Source):** Controls the JTAG signal source. Since it has no internal pull-ups, its state should be defined externally if JTAG is being used.
*   **UART0 (TXD0/RXD0):** These are the default pins for serial communication, firmware flashing, and debugging output.
*   **USB Pins (IO12/IO13):** Used for the internal USB-Serial-JTAG controller.

### Power Requirements
*   **Operating Voltage:** 3.0 V to 3.6 V.
*   **Current Capacity:** The power supply must be capable of providing at least **500 mA**, as WiFi operations can cause significant current spikes.
*   **Flash:** The module includes internal 4 MB or 8 MB SPI flash (model-dependent).

### Thermal Range
*   **Ambient Temperature:** -40 °C to 85 °C (N-series) or -40 °C to 105 °C (H-series).
