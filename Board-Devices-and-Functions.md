# Board devices and functions

<!-- board-diagram:start -->
## Graphical board overview

[Board devices and interfaces diagram](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/wiki/Board-Devices-and-Interfaces-Diagram) · [Board devices and functions](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/wiki/Board-Devices-and-Functions)

<a href="https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/blob/bfefebbc147c505ed6168e9638fa956f86c74220/Datasheets%20and%20Information/Diagrams/ipem-plus-Board-Devices-and-Interfaces-1.2606.104P-r2.pdf?v=20da8dbbe47f4990" target="_blank" rel="noopener noreferrer">Printable PDF — IPEM Plus — A3 landscape</a>

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/bfefebbc147c505ed6168e9638fa956f86c74220/Datasheets%20and%20Information/Diagrams/ipem-plus-Board-Devices-and-Interfaces-1.2606.104P-r2.png?v=83e8c32ec23c3ee5" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/bfefebbc147c505ed6168e9638fa956f86c74220/Datasheets%20and%20Information/Diagrams/ipem-plus-Board-Devices-and-Interfaces-1.2606.104P-r2.png?v=83e8c32ec23c3ee5" alt="IPEM Plus board devices and interfaces diagram" /></a>

Open a diagram in a new tab. The browser fits it to the window; click the image there to zoom to 100%. The diagram page also provides vector artwork and the device and interface overview.
<!-- board-diagram:end -->

This is the canonical device reference for **IPEM Plus**. It explains what the main devices do and how firmware communicates with them. Code READMEs link here rather than maintaining another copy of the inventory.

## Hardware source and revision

Latest local schematic reviewed: **IPEM Plus ESP32-C5 SX1262 E22-900M22S LoRa 1.2606.104P Schematic.pdf** (2 sheets).

The fitted components, selected jumpers, and board revision determine the available functions. Optional expansion devices are not automatically fitted.

## Devices and firmware interfaces

| Device or circuit | Purpose | How to communicate with it |
| --- | --- | --- |
| ESP32-C5 | Runs the application and provides the board GPIO and wireless interfaces. | ESP32-C5 framework; peripheral GPIO, I2C, SPI, and UART APIs |
| ATM90E36A | Measures phase voltage, phase and neutral current, power, energy, and related metering quantities. | SPI register access through the project meter driver |
| ADS1115 | Four-channel, 16-bit ADC for the connected analogue sensor and divider circuits. | I2C; ADS1115 driver or explicit register access; scaling is board-specific |
| TMP102 | Measures temperature at the PCB sensor location and provides an alert output. | I2C; TMP102 driver or register access |
| DS3231SN | Provides real-time clock and alarm functions with a backup-battery connection. | I2C; DS3231 driver or register access |
| 24C64-family EEPROM | Stores application parameters or other persistent data. | I2C with a 16-bit memory address; EEPROM driver or register transactions |
| RS-485 transceiver | Connects the MCU serial interface to the differential RS-485 bus. Modbus and DMX are application protocols, not functions implemented by the transceiver alone. | UART plus transmit/receive direction GPIO; protocol code when required |
| SX1262 radio module | Provides the LoRa radio interface. LoRaWAN requires the corresponding firmware stack and network settings. | SPI plus reset, busy, and interrupt signals; module-specific radio configuration |
| USB-to-UART bridge | Provides a host serial connection for flashing and console output. | USB host driver and MCU UART; no separate board application library is normally required |
| WS2812B status LED | Provides an addressable RGB status indication. | LED data GPIO; use the LED driver selected by the example |
| PC817C optocoupler output | Provides the optocoupled output circuit shown in the schematic. Shared terminal and jumper functions depend on the board. | GPIO/PWM; see the board pin and jumper documentation |

## Interface and component references

- [24C64 EEPROM](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/wiki/24C64-EEPROM)
- [RS‐485](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/wiki/RS%E2%80%90485)
- [Schematic Diagrams](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/wiki/Schematic-Diagrams)
- [TMP102 Temperature Sensor](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/wiki/TMP102-Temperature-Sensor)

## Firmware and libraries

A board device does not require the same external library in every example. The project source and build configuration determine whether it uses a third-party library, a bundled driver, or framework register access. Power-supply, protection, and simple switching circuitry do not each need a software library.

Start with the [code README](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/blob/main/Code/README.md). Arduino sketches identify their drivers through their includes and local setup instructions. PlatformIO dependency declarations are listed below without implying that every declared library is exercised by every test.

### FliX Lite Development Code for IPEM Plus

[Build configuration](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/blob/main/Code/PlatformIO/FliX%20Lite%20Development%20Code%20for%20IPEM%20Plus/platformio.ini) · [Project README](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/blob/main/Code/PlatformIO/FliX%20Lite%20Development%20Code%20for%20IPEM%20Plus/README.md)

- `gyverlibs/GyverOLED@^1.6.1`
- `adafruit/Adafruit NeoPixel @ ^1.15.5`

### IPEM Plus ESP32-C5 Basic

[Build configuration](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/blob/main/Code/PlatformIO/IPEM%20Plus%20ESP32-C5%20Basic/platformio.ini) · [Project README](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/blob/main/Code/PlatformIO/IPEM%20Plus%20ESP32-C5%20Basic/README.md)

- `xylopyrographer/LiteLED @ ^3.1.1`

### IPEM Plus ESP32-C5 WS2812 RGB Blink

[Build configuration](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/blob/main/Code/PlatformIO/IPEM%20Plus%20ESP32-C5%20WS2812%20RGB%20Blink/platformio.ini) · [Project README](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/blob/main/Code/PlatformIO/IPEM%20Plus%20ESP32-C5%20WS2812%20RGB%20Blink/README.md)

- `xylopyrographer/LiteLED @ ^3.1.1`

### IPEM Plus ESP32-C5 WS2812 RGB

[Build configuration](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/blob/main/Code/PlatformIO/IPEM%20Plus%20ESP32-C5%20WS2812%20RGB/platformio.ini) · [Project README](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/blob/main/Code/PlatformIO/IPEM%20Plus%20ESP32-C5%20WS2812%20RGB/README.md)

- `xylopyrographer/LiteLED @ ^3.1.1`

<details>
<summary>Power, sleep, and current information</summary>

This section can be extended with source-backed operating modes, software power controls, and measured current. Record the supply voltage, device mode, and evidence for every figure. Chip sleep capability is different from the power behaviour of the assembled board. Datasheet values must remain separate from whole-board measurements. No unverified consumption or system sleep figures are asserted here.

</details>
