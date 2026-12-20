The **IPEM Plus** includes a Texas Instruments TMP102.

* Digital Temperature Sensor
* Accuracy 0.5°C (–25°C to +85°C)
* Low Quiescent Current (10uA)
* Resolution 12bit
* I2C Commands
* Supported by Various Libraries

### Datasheet

[TMP102 Datasheet](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/TMP102%20Temperature%20Sensor%20Datasheet.pdf)

### I2C

Control of the TMP102 is via I2C.  The address is 0x4A.

### GPIO

The /Alert output, from the TMP102 Pin 3, is connected to a Test Point.  This is pulled HIGH by default.

This outputs primary function is an Active LOW Output upon a preset temperature Alert.

## Related board reference

[Board devices and functions](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/wiki/Board-Devices-and-Functions) connects the devices with their purpose, interfaces, and firmware references.
