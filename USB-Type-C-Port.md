The **IPEM Plus** has one USB Type C connector, plus another on the (optional), Panel Display.

Both USB Interfaces provide a COM port on the host PC and either can be used for flashing the board, and/or monitor the serial output.

Either USB Port can also power 5V to the board.

# **UART Com Port**

 - This connection provides a standard Com port and allows for development, flashing and serial monitoring
   
 - This port may be used to provide 5V power to the board, as well as for flashing applications to the ESP32-C6 chip
   
 - A CH343P UART provides the interface between the ESP32-C6 and the UART Com Port
   
 -  Auto control of the Reset and Programming mode is included.  This enables you to flash the board, without having to press any buttons

 -  Fast upload speed of 921,600 Baud

   
 -  This port may be used at the same time as an External high voltage DC input and is protected by diodes

 -  This **IPEM Plus** is DEVKIT interface compliant in Arduino IDE and PlatformIO as an [ESP32 C5 DevKitM 1](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32c6/esp32-c6-devkitm-1/user_guide.html#getting-started)


# **Secondary ESP32-C6 USB Port**

If the **IPEM Plus Panel Interface** is connected, then this has an additional Type C USB Port.  This is _paralleled _ with the main **IPEM Plus** UART USB Interface.

_Note:_

__You cannot use both the **IPEM Plus** UART USB and the **ESP32-C6 USB Port** at the same time._  

# **External DC Power and Type Connected**

You can safely power the IPEM Plus using the external DC Input, whilst any (1 x Main USB or 1 x Panel USB), of the Type C interfaces are connected.

All of the boards USB ports are protected by separate Schottky diodes.

