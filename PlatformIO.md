This Wiki relates to PIO (Platform IO), and the Espressif ESP32-C5.

# Typical platformio.ini 

`[env:esp32-c5-devkitc-1]`
`; platform = espressif32`
`platform = https://github.com/pioarduino/platform-espressif32/releases/download/stable/platform-espressif32.zip`
`board = esp32-c5-devkitc-1`
`framework = arduino`


# PIO Errors

Information below is at the users risk.

## Unknown Board

Processing esp32-c5-devkitc-1 (platform: espressif32@6.7.0; board: esp32-c5-devkitc-1; framework: arduino)
-----------------------------------------------------------------------------
UnknownBoard: Unknown board ID 'esp32-c5-devkitc-1'

- Clear Corrupted Packages: Delete the folder C:\Users\<your_user>\.platformio\packages\framework-arduinoespressif32 to ensure a clean download of the updated framework.

- Build Again: Run the build command in VSCode. PlatformIO will download the correct framework


## Missing SConscript file

Error for the ESP32-C5 occurs because PlatformIO is trying to use an older framework structure or a broken package that does not contain the required build scripts for this new MCU.

- Clear Corrupted Packages: Delete the folder C:\Users\<your_user>\.platformio\packages\framework-arduinoespressif32 to ensure a clean download of the updated framework.

- Build Again: Run the build command in VSCode. PlatformIO will download the correct framework and the SConscript error should be resolved. 

### Other Solution

If the above does not work, it is because the official Arduino core is still catching up. Using the pioarduino platform, which maintains a more up-to-date version of the core, often resolves this

`platform = https://github.com/pioarduino/platform-espressif32/releases/download/53.03.10/platform-espressif32.zip`

