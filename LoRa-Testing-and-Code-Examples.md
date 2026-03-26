A number of example LoRa Arduino code samples are provided in repository for the **IPEM Plus**.

Typically these are basic examples of getting the LoRa E22-900M22S talking to the ESP32-C5.

## LoRa Enable:

Remember to put the LoRa Enable jumper on, or no LoRa code will work.   

This jumper adds 3V3 supply to the E22-900M22S.

## Important:

More importantly, you MUST ENSURE AN ANTENNA, OR RF LOAD, IS CONNECTED TO THE LORA MODULE - BEFORE TX

**Failure to do so, may damage the LoRa Transmitter PA and invalidate all warranty.**

## Point to Point Test

A example application is provided called 'LoRa_Point_to_Point_Test'.  This can be used to send and receive an example message between, two or more **IPEM Plus** / LoRa devices.

Simply flash the code to two, or more devices, and by pressing the USER button, the device will broadcast a LoRa message.

BLUE Led = TX Message
GREEN Led = RX Received

### Example Serial Monitor Output
    
    [SX1262] Initializing ... [SX1262] Initializing ... Initialise Success!

    Ready!
    
    IPEM Plus MAC Address:	10:20:BA:F5:25:40
    
    IPEM Plus - LoRa Point-to-Point Messaging
    
    Press USER Button to send Message
    
    Button Pressed	Sending: 			TX: Hello from ESPKnack 408278CC  #0
    
    Button Pressed	Sending: 			TX: Hello from ESPKnack 408278CC  #1
    
    Button Pressed	Sending: 			TX: Hello from ESPKnack 408278CC  #2
    
    Button Pressed	Sending: 			TX: Hello from ESPKnack 408278CC  #3
    
    Received:  RSSI: -37.00 dBm   SNR: 10.00 dB	RX: Hello from AQIL 4087F30C  #0  #3
    
    Received:  RSSI: -31.00 dBm   SNR: 10.25 dB	RX: Hello from ESPRanger #0C  #0  #3
    
    Received:  RSSI: -31.00 dBm   SNR: 10.00 dB	RX: Hello from ESPRanger #1C  #0  #3
    
    Button Pressed	Sending: 			TX: Hello from ESPKnack 408278CC  #4
    
    Received:  RSSI: -38.00 dBm   SNR: 11.00 dB	RX: Hello from AQIL 4087F30C  #2  #4
    
    Button Pressed	Sending: 			TX: Hello from ESPKnack 408278CC  #5
    
    Button Pressed	Sending: 			TX: Hello from ESPKnack 408278CC  #6
