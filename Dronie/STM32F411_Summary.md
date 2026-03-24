# STM32F411CC Datasheet Summary (UFQFPN48 / LQFP48)

This document provides a summary of the pinout, bootstrap pins, and critical connections for the STM32F411CC microcontroller.

## 1. Pin Definitions and Functions

The STM32F411CC in the 48-pin package (UFQFPN48 or LQFP48) is commonly used for compact designs.

| Pin | Name | Type | Structure | Main Function (After Reset) | Alternate / Additional Functions |
|:---:|:---|:---:|:---:|:---|:---|
| 1 | **VBAT** | S | - | Backup Power | RTC, 32.768 kHz osc, Backup Registers |
| 2 | **PC13** | I/O | FT | GPIO / RTC_TAMP1 | RTC_AF1, RTC_TS, RTC_OUT |
| 3 | **PC14-OSC32_IN** | I/O | FT | GPIO / OSC32_IN | Low speed external crystal input |
| 4 | **PC15-OSC32_OUT** | I/O | FT | GPIO / OSC32_OUT | Low speed external crystal output |
| 5 | **PH0-OSC_IN** | I/O | FT | GPIO / OSC_IN | High speed external crystal input |
| 6 | **PH1-OSC_OUT** | I/O | FT | GPIO / OSC_OUT | High speed external crystal output |
| 7 | **NRST** | I/O | FT | **System Reset** (Active Low) | - |
| 8 | **VSSA / VREF-** | S | - | Analog ground | - |
| 9 | **VDDA / VREF+** | S | - | Analog power | 1.7 V to 3.6 V |
| 10 | **PA0-WKUP** | I/O | TC | GPIO / WKUP1 | TIM2_CH1/ETR, TIM5_CH1, USART2_CTS, ADC1_0 |
| 11 | **PA1** | I/O | FT | GPIO | TIM2_CH2, TIM5_CH2, SPI4_MOSI, USART2_RTS, ADC1_1 |
| 12 | **PA2** | I/O | FT | GPIO | TIM2_CH3, TIM5_CH3, TIM9_CH1, USART2_TX, ADC1_2 |
| 13 | **PA3** | I/O | FT | GPIO | TIM2_CH4, TIM5_CH4, TIM9_CH2, USART2_RX, ADC1_3 |
| 14 | **PA4** | I/O | FT | GPIO | SPI1_NSS, SPI3_NSS, USART2_CK, ADC1_4 |
| 15 | **PA5** | I/O | FT | GPIO | TIM2_CH1/ETR, SPI1_SCK, ADC1_5 |
| 16 | **PA6** | I/O | FT | GPIO | TIM1_BKIN, TIM3_CH1, SPI1_MISO, SDIO_CMD, ADC1_6 |
| 17 | **PA7** | I/O | FT | GPIO | TIM1_CH1N, TIM3_CH2, SPI1_MOSI, ADC1_7 |
| 18 | **PB0** | I/O | FT | GPIO | TIM1_CH2N, TIM3_CH3, SPI5_SCK, ADC1_8 |
| 19 | **PB1** | I/O | FT | GPIO | TIM1_CH3N, TIM3_CH4, SPI5_NSS, ADC1_9 |
| 20 | **PB2** | I/O | FT | GPIO | **BOOT1** function (See Boot configuration) |
| 21 | **PB10** | I/O | FT | GPIO | TIM2_CH3, I2C2_SCL, SPI2_SCK, I2S3_MCK |
| 22 | **VCAP_1** | S | - | Internal Regulator Cap | **Critical**: Requires 4.7µF cap to VSS |
| 23 | **VSS** | S | - | Ground | - |
| 24 | **VDD** | S | - | Digital Power | 1.7 V to 3.6 V |
| 25 | **PB12** | I/O | FT | GPIO | TIM1_BKIN, I2C2_SMBA, SPI2_NSS, SPI4_NSS |
| 26 | **PB13** | I/O | FT | GPIO | TIM1_CH1N, SPI2_SCK, SPI4_SCK |
| 27 | **PB14** | I/O | FT | GPIO | TIM1_CH2N, SPI2_MISO, SDIO_D6 |
| 28 | **PB15** | I/O | FT | GPIO | TIM1_CH3N, SPI2_MOSI, SDIO_CK |
| 29 | **PA8** | I/O | FT | GPIO | MCO_1, TIM1_CH1, I2C3_SCL, USART1_CK, USB_SOF |
| 30 | **PA9** | I/O | FT | GPIO | TIM1_CH2, I2C3_SMBA, USART1_TX, **USB_VBUS** |
| 31 | **PA10** | I/O | FT | GPIO | TIM1_CH3, SPI5_MOSI, USART1_RX, **USB_ID** |
| 32 | **PA11** | I/O | FT | GPIO | TIM1_CH4, SPI4_MISO, USART1_CTS, **USB_DM** |
| 33 | **PA12** | I/O | FT | GPIO | TIM1_ETR, SPI5_MISO, USART1_RTS, **USB_DP** |
| 34 | **PA13** | I/O | FT | **JTMS-SWDIO** | **Serial Wire Debug Data** |
| 35 | **VSS** | S | - | Ground | - |
| 36 | **VDD** | S | - | Digital Power | - |
| 37 | **PA14** | I/O | FT | **JTCK-SWCLK** | **Serial Wire Debug Clock** |
| 38 | **PA15** | I/O | FT | GPIO / JTDI | TIM2_CH1/ETR, SPI1_NSS, SPI3_NSS, USART1_TX |
| 39 | **PB3** | I/O | FT | GPIO / **JTDO-SWO** | TIM2_CH2, SPI1_SCK, SPI3_SCK, USART1_RX |
| 40 | **PB4** | I/O | FT | GPIO / JTRST | TIM3_CH1, SPI1_MISO, SPI3_MISO, I2C3_SDA |
| 41 | **PB5** | I/O | TC | GPIO | TIM3_CH2, I2C1_SMBA, SPI1_MOSI, SPI3_MOSI |
| 42 | **PB6** | I/O | FT | GPIO | TIM4_CH1, I2C1_SCL, USART1_TX |
| 43 | **PB7** | I/O | FT | GPIO | TIM4_CH2, I2C1_SDA, USART1_RX, SDIO_D0 |
| 44 | **BOOT0** | I | B | **BOOT0** | **Bootstrap**: Determines Boot Mode |
| 45 | **PB8** | I/O | FT | GPIO | TIM4_CH3, TIM10_CH1, I2C1_SCL, SPI5_MOSI |
| 46 | **PB9** | I/O | FT | GPIO | TIM4_CH4, TIM11_CH1, I2C1_SDA, SPI2_NSS |
| 47 | **VSS** | S | - | Ground | - |
| 48 | **VDD** | S | - | Digital Power | - |

*Notes: S=Supply, I=Input, I/O=Input/Output, FT=5V Tolerant, TC=Standard 3.3V.*

---

## 2. Important Information

### Bootstrap Pins (Boot Modes)
The boot mode is determined by the state of the **BOOT0** pin (sampled on reset release) and the **nBOOT1** bit within the user option bytes (or the **PB2/BOOT1** pin's state).

| Boot Selection Mode | BOOT0 | nBOOT1 (Option Byte) | Mode |
| :--- | :--- | :--- | :--- |
| **Main Flash Memory** | 0 | Any | Boot from flash |
| **System Memory** | 1 | 1 | Boot from bootloader (UART/USB/etc.) |
| **SRAM** | 1 | 0 | Boot from internal SRAM |

*   **Tip:** Pull **BOOT0** to ground (VSS) via a 10kΩ resistor for normal operation, and pull it to VDD for firmware updating via system bootloader (DFU).

### Critical Layout and Connections
*   **VCAP_1 (Pin 22):** This is for the internal core voltage regulator. You **must** connect a 4.7 µF (low ESR) capacitor between this pin and VSS. Without it, the MCU will not operate reliably.
*   **NRST (Pin 7):** This is the active-low reset pin. It has an internal pull-up resistor, but an external 0.1 μF capacitor helps reduce noise-induced resets.
*   **VDD / VDDA:** Digital and analog power supplies. They should be decoupled with 100 nF capacitors close to the pins.
*   **Debug (SWD):** Use **PA13 (SWDIO)** and **PA14 (SWCLK)** for programming and debugging.

### Oscillators
*   **HSE:** Use Pins 5 and 6 for a high-speed external crystal (4-26 MHz). This is recommended for applications requiring precise timing (like USB).
*   **LSE:** Use Pins 3 and 4 for a 32.768 kHz crystal for the Real Time Clock (RTC).

### USB OTG FS
*   Supports USB through **PA11 (DM)** and **PA12 (DP)**.
*   **PA9 (VBUS)** is used for detecting when a USB cable is connected.
*   **PA10 (USB_ID)** is used for OTG host/device determination.
