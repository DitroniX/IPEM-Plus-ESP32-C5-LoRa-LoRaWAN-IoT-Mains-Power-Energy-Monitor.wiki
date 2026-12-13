Use Arduino IDE to compile and upload example sketches for **IPEM Plus**.

### Install ESP32 board support

1. In Arduino IDE, open **Preferences** and add the stable Espressif package URL under **Additional Boards Manager URLs**.
2. Open **Boards Manager**, search for **esp32**, and install **esp32 by Espressif Systems**. Choose a version that supports the chip listed under **Select the Board** below.

`https://espressif.github.io/arduino-esp32/package_esp32_index.json`

[Espressif installation instructions](https://docs.espressif.com/projects/arduino-esp32/en/latest/installing.html)

![](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/Arduino%20IDE%20ESP32-C5%20Board%20and%20Port.png)

### COM Serial Port Monitor

_NB. A super Windows utility can be found [here](https://ditronix.github.io/projects/ipem-plus/COM-Serial-Port-Monitor.html), which will automatically monitor the com serial port(s) and display any changes._

### Powering the Board

The **IPEM Plus** board maybe powered from either USB, so simply connect your board.  

You may also power the board from the external DC input 5-20V, and safely plug in the USB at the same time.   These are all diode protected.

### Connect the Board

Select the COM Serial port and then Search the ESP32-C5 device.

Normal use is the right hand Type C USB.  This is connected to the on-board UART.  The port will provide both a COM port and allow you to display the serial print output with Arduino IDE.

### Select the Board

Under **Tools → Board**, choose a profile for the **ESP32-C5**. Use the profile specified by the example when it provides one. The following are starting points.
	 
 1. ESP32C5 Dev Board

![](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor/blob/main/Datasheets%20and%20Information/Arduino%20ESP32C5%20Dev%20Selection.png)

### Verify, upload and monitor

1. Connect the board with a USB data cable. Under **Tools → Port**, select the port that appears when you connect it.
2. Open the example sketch and follow its library and configuration notes. Click **Verify** to compile, then **Upload** to flash it. Uploading replaces the application currently on the board.
3. Open **Serial Monitor** and match its baud rate to the sketch’s `Serial.begin(...)` setting.

If no port appears, try a known USB data cable and check that you are using the programming port described above. If the port is busy, close other serial monitors or terminal programs. For further checks, see [Arduino upload troubleshooting](https://support.arduino.cc/hc/en-us/articles/4403365313810-If-your-sketch-doesn-t-upload).

