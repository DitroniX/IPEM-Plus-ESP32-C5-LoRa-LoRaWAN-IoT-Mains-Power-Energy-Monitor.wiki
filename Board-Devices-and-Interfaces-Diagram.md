# Board devices and interfaces diagram

Graphical device, interface, and power overviews for the board revisions below. Each variant is checked against its own schematic.

[Board devices and functions](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/wiki/Board-Devices-and-Functions) is the canonical device and firmware reference. [Schematic diagrams](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/wiki/Schematic-Diagrams) provide the component-level wiring.

## IPEM Plus — 1.2606.104P

<a href="https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/Diagrams/ipem-plus-Board-Devices-and-Interfaces-1.2606.104P-r2.pdf" target="_blank" rel="noopener noreferrer">Printable PDF — IPEM Plus — A3 landscape</a> · <a href="https://raw.githubusercontent.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/main/Datasheets%20and%20Information/Diagrams/ipem-plus-Board-Devices-and-Interfaces-1.2606.104P-r2.svg" target="_blank" rel="noopener noreferrer">Vector SVG</a>

<a href="https://raw.githubusercontent.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/main/Datasheets%20and%20Information/Diagrams/ipem-plus-Board-Devices-and-Interfaces-1.2606.104P-r2.png" target="_blank" rel="noopener noreferrer"><img src="https://raw.githubusercontent.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/main/Datasheets%20and%20Information/Diagrams/ipem-plus-Board-Devices-and-Interfaces-1.2606.104P-r2.png" alt="IPEM Plus board devices and interfaces diagram" /></a>

**Click the image to open it full size in a new tab.** The PDF is one A3 landscape page with 8 mm print margins; scale it to the paper size selected in your print dialog.

- E22-900M22S radio uses SPI and control GPIO.
- ATM90E36A measures phase + neutral current.
- AP63203 → 3.3 V; LM2775 → auxiliary 5 V.

Schematic source: **IPEM Plus ESP32-C5 SX1262 E22-900M22S LoRa 1.2606.104P.sch**, 2 sheets. The source fingerprint is recorded in the coverage file. Assembly options and user-added peripherals are not automatically fitted.

<details>
<summary>Schematic-to-diagram coverage — 283 physical parts</summary>

Every packaged part in the reviewed schematic is accounted for below. Named devices appear on the diagram; resistors, capacitors, protection devices, connectors, and test points may be grouped in a functional block or supporting-circuit detail. Drawing frames and supply symbols are not physical devices.

[Download coverage CSV](https://raw.githubusercontent.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/main/Datasheets%20and%20Information/Diagrams/ipem-plus-Board-Devices-and-Interfaces-1.2606.104P-r2-coverage.csv) · [Coverage JSON and source fingerprint](https://raw.githubusercontent.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/main/Datasheets%20and%20Information/Diagrams/ipem-plus-Board-Devices-and-Interfaces-1.2606.104P-r2-coverage.json)

| Reference | Device / value | Schematic sheet | Diagram block or associated detail |
| --- | --- | --- | --- |
| J1 | JST12P | 1 | I²C devices |
| 3V3 | TP | 2 | Supporting circuitry and interconnect |
| 12V | TP | 2 | Supporting circuitry and interconnect |
| U14 | AP63203WU-7 | 2 | Supply and power distribution |
| C72 | 100n 100V | 2 | Supporting circuitry and interconnect |
| L1 | 6u8 2.4A | 2 | Supporting circuitry and interconnect |
| C62 | 100n 100V | 2 | Supporting circuitry and interconnect |
| D17 | RB168VAM150 | 2 | Supporting circuitry and interconnect |
| C69 | 220u 35V | 2 | Supporting circuitry and interconnect |
| C74 | 100n 100V | 2 | Supporting circuitry and interconnect |
| CF1 | TP | 2 | SPI, radio, and storage |
| CF2 | TP | 2 | SPI, radio, and storage |
| ZX1 | TP | 2 | SPI, radio, and storage |
| WO | TP | 2 | SPI, radio, and storage |
| C41 | 22u 6V3 | 2 | Supporting circuitry and interconnect |
| C42 | 100n 10V | 2 | Supporting circuitry and interconnect |
| U13 | ATM90E36A-AU | 2 | SPI, radio, and storage |
| X1 | 16.384 MHz | 2 | SPI, radio, and storage |
| C33 | 100n 10V | 2 | Supporting circuitry and interconnect |
| C32 | 22u 6V3 | 2 | Supporting circuitry and interconnect |
| C34 | 22u 6V3 | 2 | Supporting circuitry and interconnect |
| C35 | 100n 10V | 2 | Supporting circuitry and interconnect |
| C40 | 100n 10V | 2 | SPI, radio, and storage |
| C52 | 18n | 2 | SPI, radio, and storage |
| C53 | 18n | 2 | SPI, radio, and storage |
| C54 | 18n | 2 | SPI, radio, and storage |
| C55 | 18n | 2 | SPI, radio, and storage |
| C56 | 18n | 2 | SPI, radio, and storage |
| C57 | 18n | 2 | SPI, radio, and storage |
| R59 | DNP | 2 | Supporting circuitry and interconnect |
| D5 | Red | 2 | Supporting circuitry and interconnect |
| D6 | Green | 2 | Supporting circuitry and interconnect |
| D7 | Blue | 2 | Supporting circuitry and interconnect |
| D8 | Yellow | 2 | Supporting circuitry and interconnect |
| CF3 | TP | 2 | SPI, radio, and storage |
| CF4 | TP | 2 | SPI, radio, and storage |
| ZX2 | TP | 2 | SPI, radio, and storage |
| ZX3 | TP | 2 | SPI, radio, and storage |
| IRQ1 | TP | 2 | SPI, radio, and storage |
| IRQ2 | TP | 2 | SPI, radio, and storage |
| VP1 | TP | 2 | SPI, radio, and storage |
| VP2 | TP | 2 | SPI, radio, and storage |
| VP3 | TP | 2 | SPI, radio, and storage |
| RST | TP | 2 | SPI, radio, and storage |
| R64 | 1K0 | 2 | SPI, radio, and storage |
| R65 | 1K0 | 2 | SPI, radio, and storage |
| R66 | 1K0 | 2 | SPI, radio, and storage |
| R4 | 5K1 | 1 | SPI, radio, and storage |
| R7 | 5K1 | 1 | Serial interfaces and programming |
| R10 | 5K1 | 1 | I²C devices |
| R11 | 5K1 | 1 | I²C devices |
| R16 | 5K1 | 1 | SPI, radio, and storage |
| R12 | 5K1 | 1 | SPI, radio, and storage |
| R13 | 5K1 | 1 | SPI, radio, and storage |
| R14 | 5K1 | 1 | SPI, radio, and storage |
| R70 | 5K1 | 2 | SPI, radio, and storage |
| R71 | 5K1 | 2 | SPI, radio, and storage |
| R72 | 5K1 | 2 | SPI, radio, and storage |
| R73 | 5K1 | 2 | SPI, radio, and storage |
| D13 | Green | 2 | Supporting circuitry and interconnect |
| R78 | 23K7 | 2 | Supporting circuitry and interconnect |
| +VBUS | TP | 2 | Supporting circuitry and interconnect |
| H4 | HOLE-MOUNT2.5 | 2 | Supporting circuitry and interconnect |
| H3 | HOLE-MOUNT2.5 | 2 | Supporting circuitry and interconnect |
| H2 | HOLE-MOUNT2.5 | 2 | Supporting circuitry and interconnect |
| H1 | HOLE-MOUNT2.5 | 2 | Supporting circuitry and interconnect |
| C3 | 100n 10V | 1 | Supporting circuitry and interconnect |
| C2 | 22u 6V3 | 1 | Supporting circuitry and interconnect |
| S1 | SW | 1 | Serial interfaces and programming |
| C11 | 100n 10V | 1 | Serial interfaces and programming |
| S2 | SW | 1 | Serial interfaces and programming |
| C12 | 100n 10V | 1 | Serial interfaces and programming |
| U11 | TMP102 | 1 | I²C devices |
| C29 | 100n 10V | 1 | Supporting circuitry and interconnect |
| U3 | P24C64C | 1 | I²C devices |
| C9 | 100n 10V | 1 | Supporting circuitry and interconnect |
| R40 | 5K1 | 1 | I²C devices |
| JP18 | 2P | 2 | SPI, radio, and storage |
| JP19 | 2P | 2 | SPI, radio, and storage |
| JP22 | 2P | 2 | SPI, radio, and storage |
| JP23 | 2P | 2 | SPI, radio, and storage |
| JP12 | 3P | 2 | SPI, radio, and storage |
| JP13 | 3P | 2 | SPI, radio, and storage |
| R50 | 5K1 | 2 | Supporting circuitry and interconnect |
| R53 | 5K1 | 2 | Supporting circuitry and interconnect |
| JP26 | 2P | 2 | SPI, radio, and storage |
| JP27 | 2P | 2 | SPI, radio, and storage |
| R24 | 5K1 | 1 | Controller and host |
| U12 | DS3231SN | 2 | I²C devices |
| R48 | 5K1 | 2 | I²C devices |
| C31 | 100n 10V | 2 | Supporting circuitry and interconnect |
| J6 | Batt | 2 | Supporting circuitry and interconnect |
| C43 | DNP | 2 | Supporting circuitry and interconnect |
| JP7 | 3P | 2 | SPI, radio, and storage |
| R44 | 5K1 | 2 | Supporting circuitry and interconnect |
| D4 | RB168VAM150 | 1 | Supporting circuitry and interconnect |
| J2 | TYPE C | 1 | Serial interfaces and programming |
| R38 | 5K1 | 1 | Supporting circuitry and interconnect |
| R39 | 5K1 | 1 | Supporting circuitry and interconnect |
| U8 | UMH3N | 1 | Serial interfaces and programming |
| U9 | TPD4E1U06DCKR | 1 | Serial interfaces and programming |
| U10 | CH343P | 1 | Serial interfaces and programming |
| C27 | 100n 10V | 1 | Supporting circuitry and interconnect |
| C26 | 100n 100V | 1 | Supporting circuitry and interconnect |
| C21 | 22u 6V3 | 1 | Supporting circuitry and interconnect |
| C25 | 100n 10V | 1 | Supporting circuitry and interconnect |
| U1 | CS48520AD | 1 | Serial interfaces and programming |
| R6 | 23K7 | 1 | Supporting circuitry and interconnect |
| R9 | 23K7 | 1 | Supporting circuitry and interconnect |
| R2 | 23K7 | 1 | Serial interfaces and programming |
| R5 | 120R | 1 | Serial interfaces and programming |
| R1 | 5K1 | 1 | Serial interfaces and programming |
| R8 | 5K1 | 1 | Serial interfaces and programming |
| D1 | SM712 | 1 | Serial interfaces and programming |
| JP1 | 2P | 1 | Serial interfaces and programming |
| JP4 | PINHD-1X4R | 1 | I²C devices |
| C30 | 100n 10V | 1 | Supporting circuitry and interconnect |
| J5 | PAD-SJ2W-CLOSED | 1 | Supporting circuitry and interconnect |
| J4 | PAD-SJ2W-CLOSED | 1 | Supporting circuitry and interconnect |
| D3 | Red | 1 | Serial interfaces and programming |
| D16 | Green | 2 | Supporting circuitry and interconnect |
| R81 | 23K7 | 2 | Supporting circuitry and interconnect |
| D19 | WS2812B | 2 | GPIO, analogue, and local control |
| C64 | 4u7 6V3 | 2 | Supporting circuitry and interconnect |
| D2 | Yellow | 1 | Serial interfaces and programming |
| C4 | 100n 10V | 1 | Supporting circuitry and interconnect |
| C24 | 100n 10V | 1 | Supporting circuitry and interconnect |
| +5V_ISO | TP | 2 | Supporting circuitry and interconnect |
| R30 | 5K1 | 1 | GPIO, analogue, and local control |
| R3 | 5K1 | 1 | Serial interfaces and programming |
| ALM | TP | 2 | I²C devices |
| U7 | E22-900M22S | 1 | SPI, radio, and storage |
| JP3 | 2P | 1 | Supporting circuitry and interconnect |
| C16 | 100n 10V | 1 | Supporting circuitry and interconnect |
| C15 | 22u 6V3 | 1 | Supporting circuitry and interconnect |
| D12 | Red | 2 | Supporting circuitry and interconnect |
| C13 | 100n 10V | 1 | GPIO, analogue, and local control |
| C14 | 100n 10V | 1 | Supporting circuitry and interconnect |
| R34 | 5K1 | 1 | SPI, radio, and storage |
| C17 | 100n 10V | 1 | Supporting circuitry and interconnect |
| R35 | 5K1 | 1 | SPI, radio, and storage |
| U5 | 2N7002DW | 1 | GPIO, analogue, and local control |
| R36 | 5K1 | 1 | SPI, radio, and storage |
| C20 | 100n 10V | 1 | SPI, radio, and storage |
| R37 | 124K | 1 | SPI, radio, and storage |
| U6 | PC817C | 1 | GPIO, analogue, and local control |
| R77 | 23K7 | 2 | GPIO, analogue, and local control |
| D11 | Red | 2 | Supporting circuitry and interconnect |
| R76 | 23K7 | 2 | Controller and host |
| JP2 | 3P | 1 | SPI, radio, and storage |
| U2 | ESP32-C5 | 1 | Controller and host |
| R41 | 2R4 | 2 | Supporting circuitry and interconnect |
| R45 | 2R4 | 2 | Supporting circuitry and interconnect |
| C37 | 18n | 2 | SPI, radio, and storage |
| R46 | 1K0 | 2 | SPI, radio, and storage |
| R42 | 1K0 | 2 | SPI, radio, and storage |
| R47 | 1K0 | 2 | Supporting circuitry and interconnect |
| R43 | 1K0 | 2 | Supporting circuitry and interconnect |
| C39 | 18n | 2 | Supporting circuitry and interconnect |
| C36 | 18n | 2 | Supporting circuitry and interconnect |
| JP6 | 3P | 2 | Supporting circuitry and interconnect |
| JP9 | 3P | 2 | Supporting circuitry and interconnect |
| JP5 | 3P | 2 | Supporting circuitry and interconnect |
| JP8 | 3P | 2 | Supporting circuitry and interconnect |
| C38 | 18n | 2 | SPI, radio, and storage |
| R49 | 2R4 | 2 | Supporting circuitry and interconnect |
| R54 | 2R4 | 2 | Supporting circuitry and interconnect |
| C45 | 18n | 2 | SPI, radio, and storage |
| R55 | 1K0 | 2 | SPI, radio, and storage |
| R51 | 1K0 | 2 | SPI, radio, and storage |
| R56 | 1K0 | 2 | Supporting circuitry and interconnect |
| R52 | 1K0 | 2 | Supporting circuitry and interconnect |
| C47 | 18n | 2 | Supporting circuitry and interconnect |
| C44 | 18n | 2 | Supporting circuitry and interconnect |
| JP11 | 3P | 2 | Supporting circuitry and interconnect |
| JP15 | 3P | 2 | Supporting circuitry and interconnect |
| JP10 | 3P | 2 | Supporting circuitry and interconnect |
| JP14 | 3P | 2 | Supporting circuitry and interconnect |
| C46 | 18n | 2 | SPI, radio, and storage |
| R57 | 2R4 | 2 | Supporting circuitry and interconnect |
| R61 | 2R4 | 2 | Supporting circuitry and interconnect |
| C49 | 18n | 2 | SPI, radio, and storage |
| R62 | 1K0 | 2 | SPI, radio, and storage |
| R58 | 1K0 | 2 | SPI, radio, and storage |
| R63 | 1K0 | 2 | Supporting circuitry and interconnect |
| R60 | 1K0 | 2 | Supporting circuitry and interconnect |
| C51 | 18n | 2 | Supporting circuitry and interconnect |
| C48 | 18n | 2 | Supporting circuitry and interconnect |
| JP17 | 3P | 2 | Supporting circuitry and interconnect |
| JP21 | 3P | 2 | Supporting circuitry and interconnect |
| JP16 | 3P | 2 | Supporting circuitry and interconnect |
| JP20 | 3P | 2 | Supporting circuitry and interconnect |
| C50 | 18n | 2 | SPI, radio, and storage |
| R67 | 2R4 | 2 | Supporting circuitry and interconnect |
| R82 | 2R4 | 2 | Supporting circuitry and interconnect |
| C59 | 18n | 2 | SPI, radio, and storage |
| R83 | 1K0 | 2 | SPI, radio, and storage |
| R68 | 1K0 | 2 | SPI, radio, and storage |
| R84 | 1K0 | 2 | Supporting circuitry and interconnect |
| R69 | 1K0 | 2 | Supporting circuitry and interconnect |
| C61 | 18n | 2 | Supporting circuitry and interconnect |
| C58 | 18n | 2 | Supporting circuitry and interconnect |
| JP25 | 3P | 2 | Supporting circuitry and interconnect |
| JP29 | 3P | 2 | Supporting circuitry and interconnect |
| JP24 | 3P | 2 | Supporting circuitry and interconnect |
| JP28 | 3P | 2 | Supporting circuitry and interconnect |
| C60 | 18n | 2 | SPI, radio, and storage |
| R85 | 100K | 2 | SPI, radio, and storage |
| R87 | 100K | 2 | SPI, radio, and storage |
| R89 | 100K | 2 | SPI, radio, and storage |
| R86 | 1K0 | 2 | SPI, radio, and storage |
| R88 | 1K0 | 2 | SPI, radio, and storage |
| R90 | 1K0 | 2 | SPI, radio, and storage |
| JP30 | 2P | 2 | Supporting circuitry and interconnect |
| JP31 | 2P | 2 | Supporting circuitry and interconnect |
| JP32 | 2P | 2 | Supporting circuitry and interconnect |
| C22 | 100n 10V | 1 | Supporting circuitry and interconnect |
| C23 | 100n 10V | 1 | Supporting circuitry and interconnect |
| R18 | 124K | 1 | Supporting circuitry and interconnect |
| R22 | 5K1 | 1 | I²C devices |
| R23 | 5K1 | 1 | Supporting circuitry and interconnect |
| R28 | 124K | 1 | Supporting circuitry and interconnect |
| R31 | 5K1 | 1 | I²C devices |
| R32 | 5K1 | 1 | Supporting circuitry and interconnect |
| C5 | 100n 10V | 1 | I²C devices |
| C10 | 100n 10V | 1 | I²C devices |
| R29 | 124K | 1 | I²C devices |
| R19 | 124K | 1 | I²C devices |
| R21 | 124K | 1 | I²C devices |
| VDC | TP | 1 | I²C devices |
| C6 | 100n 10V | 1 | I²C devices |
| C7 | 100n 10V | 1 | Supporting circuitry and interconnect |
| U4 | ADS1115 | 1 | I²C devices |
| C8 | 22u 6V3 | 1 | Supporting circuitry and interconnect |
| ADC2 | TP | 1 | I²C devices |
| ADC1 | TP | 1 | I²C devices |
| ADC3 | TP | 1 | I²C devices |
| R26 | 5K1 | 1 | Supporting circuitry and interconnect |
| J3 | JST6P | 1 | SPI, radio, and storage |
| R20 | 5K1 | 1 | SPI, radio, and storage |
| C28 | 22u 6V3 | 1 | Supporting circuitry and interconnect |
| D15 | Green | 2 | Supporting circuitry and interconnect |
| R80 | 124K | 2 | Supporting circuitry and interconnect |
| TB11 | TB2-OR | 1 | Supporting circuitry and interconnect |
| TB6 | TB2-GY | 1 | Supporting circuitry and interconnect |
| TB5 | TB2-GY | 1 | Supporting circuitry and interconnect |
| TB4 | TB3-GN | 1 | Supporting circuitry and interconnect |
| TB1 | TB3-BK | 1 | Serial interfaces and programming |
| TB2 | TB2-GN | 1 | GPIO, analogue, and local control |
| TB7 | TB2-GY | 1 | Supporting circuitry and interconnect |
| TB8 | TB2-GY | 1 | Supporting circuitry and interconnect |
| TB9 | TB2-GY | 1 | Supporting circuitry and interconnect |
| TB10 | TB2-GY | 1 | Supporting circuitry and interconnect |
| TB3 | TB2-GN | 1 | Supporting circuitry and interconnect |
| U15 | LM2775DSGR | 2 | Supply and power distribution |
| C66 | 100n 10V | 2 | Supporting circuitry and interconnect |
| C63 | 4u7 6V3 | 2 | Supporting circuitry and interconnect |
| C65 | 4u7 6V3 | 2 | Supporting circuitry and interconnect |
| C67 | 22u 6V3 | 2 | Supporting circuitry and interconnect |
| C68 | 100n 10V | 2 | Supporting circuitry and interconnect |
| RTC_RST | TP | 2 | I²C devices |
| !INT_RTC | TP | 2 | I²C devices |
| D10 | Red | 2 | Controller and host |
| R75 | 23K7 | 2 | Supporting circuitry and interconnect |
| ADC_ALRT | TP | 2 | I²C devices |
| C73 | 1000u 6v3 | 2 | Supporting circuitry and interconnect |
| GP14 | TP | 2 | Controller and host |
| D14 | Green | 2 | Supporting circuitry and interconnect |
| R79 | 23K7 | 2 | Supporting circuitry and interconnect |
| C1 | 22u 6V3 | 1 | Supporting circuitry and interconnect |
| C18 | 22u 6V3 | 1 | Supporting circuitry and interconnect |
| C71 | 10u 35V | 2 | Supporting circuitry and interconnect |
| R33 | 5K1 | 1 | Controller and host |
| R25 | 5K1 | 1 | I²C devices |
| R27 | 5K1 | 1 | Supporting circuitry and interconnect |
| D9 | Blue | 2 | Supporting circuitry and interconnect |
| R74 | 23K7 | 2 | SPI, radio, and storage |
| D18 | RB168VAM150 | 2 | Supporting circuitry and interconnect |
| C70 | 100n 100V | 2 | Supporting circuitry and interconnect |
| C19 | 22u 6V3 | 1 | Supporting circuitry and interconnect |
| Z1 | BZX584C3V3 | 1 | Supporting circuitry and interconnect |
| R15 | 5K1 | 1 | Supporting circuitry and interconnect |
| R17 | 1K0 | 1 | Controller and host |

</details>

## Related references

- [Board devices and functions](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/wiki/Board-Devices-and-Functions)
- [Schematic diagrams](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/wiki/Schematic-Diagrams)
