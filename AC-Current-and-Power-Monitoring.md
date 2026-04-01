AC Mains Current on the **IPEM Plus**, is safely monitored using an inductive non-direct connection method. 

![IPEM Plus - Current Monitoring](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20Plus%20-%20Current%20Monitoring.png)

### Deriving Power 

In order to derive the Power (P), you need both Current (I) and Voltage (V).  Power is measure in Watts.

The simple formula being P = I x V.  

Example being   240V x 0.5A = 120W

The [mains voltage](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/wiki/AC-Mains-Voltage-Sense-Input ) is derived from safely sensing the mains AC voltage using a 'step-down' transformer, which importantly provides Galvanic Isolation and reduces the voltage from say 240V, down to 12V AC RMS.   A practical example is using a typical bell transformer.

Once we have the AC Voltage, we then monitor the AC Current, which in most home installations, is using a CT Clamp.

The two (AC Voltage and Current), are fed into **IPEM Plus** at a low level (0 to 3.3V AC) and using the special accurate ATM90E36 device on the board, it is able to provide all the calculations and data, which in turn, is send via SPI to the ESP32-C5 MCU.

### Phasing

When measuring AC. we are looking at an Alternating Current.  So we must ensure that the same 'phase' of AC is measured in both Voltage and Current.   If not, then the resulting power direction flow, could be 180 degrees out. 

If you find that import and export values are the wrong way, simply either reverse (rotate), the CT clamp(s), or reverse the AC input to the board.

The same applies to when measuring split, or three phase supplies.   You need to measure BOTH the current and voltages on EACH phase.  So that the align with each other.

![Sinewave Plot](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/AC%20Three%20Phase%20Sinewave%20Plot.jpg)

### CT (Current Transformer) - Home and Office

This typically is by using a CT (Current Transformer), Current Clamp which can measure up to around 100A.   This normally is a split core, such as using the popular YHDC SCT-013 100A-50mA.

Clip on Current Transformers are non-invasive current sensing and are suitable for whole-house, multi-circuit, or solar monitoring.

![YHDC SCT-013 100A-50mA](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/YHDC%20SCT-013%20100A-50mA.JPG)

The YHDC CT Clamps are available in a number of current ranges. although the 100A-50mA works well in most installations.

Example Installation using YHDC SCT-013 100A-50mA.

[Datasheet](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/SCT013-000-100A-50mA.pdf)

![IPEM Plus with YHDC SCT-013 100A-50mA](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/IPEM%20Plus%20CT%20Clamp%20connected%20to%20Consumer%20Unit%20Tails.jpg)

Other CT Clamps are available.  It is important to get the right range Current v Voltage output.

### Split core current transformers, or Rogowski - Commercial and Industrial

For for larger solar farms, commercial and industrial currents, heavy duty split core current transformers, or Rogowski.

The advantages of Rogowski coils, is that that are flexible air-core sensors, providing a wider, non-saturating range, ease of installation, and excellent high-frequency response.6

**Part# PA3202NL**

These allow for the cable to pass through the center hole. As such, installation is not as easy as the clip on CT clamps. However, they are smaller and should fit inside the consumer unit, so on separate circuits.

Through Hole Current Transformers are non-invasive current sensing and are suitable for whole-building, industrial, multi-circuit, or solar monitoring.

[PA3202NL Datasheet](https://github.com/DitroniX/IPEM-PiHat-IoT-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/PA320xNL_Series_DS.pdf)

![PA3202NL](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/PA3202NL%20Transformer%20Pulse%20Electronics.jpg)

**Rogowski Flexible Current Transformer Example**

These flexible current transformers are generally used for high current measuring and are not that ideal for typical domestic or offices etc. due to the size.

Rogowski Current Transformers are non-invasive current sensing and are suitable for whole-building, industrial, multi-circuit, or solar monitoring.

![Rogowski](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/Rogowski%20Current%20Transofrmer%20Coil.jpg))