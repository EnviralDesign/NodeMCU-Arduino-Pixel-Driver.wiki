### IDE:

1. Install Arduino IDE 1.8.3 or later.
2. Go to File -> Preferences and add `http://arduino.esp8266.com/stable/package_esp8266com_index.json` to the Additional Boards Manager URLs
3. Go to boards manager, and install **esp8266** version **2.4.2** by *ESP8266 Community*
4. When a nodeMCU is plugged in the computer should recognize it in device manager as a serial device on **COM [NUM]** for windows.
5. You'll want to install some libraries. Ultimately, these will need to be included in your file. Go to Tools -> Manage Libraries and install the following:

* ArudinoJson: Version 5.13.4
* DoubleResetDetector: Version 1.0.2
* NeoPixelBus by Makuna: Version 2.4.1

6. WiFi manager is available in the Library Manager, but in order to support ESP32 it must be installed manually to get the latest version. If you do not need ESP32 support feel free to use the Library manager instead. Download the [WiFiManager Development Library] and install the zip with Sketch -> Include Library -> Add .ZIP Library

7. **EnviralDesign.h** is a library located within the sketch folder. You do not need to install it.

8. Install the [ESP8266 FileSystem Uploader plugin] for ESP8266 and [ESP32 FileSystem Uploader plugin] for ESP32. You will need this to upload the data directory that is not included in the compiled binary but needed for the program to function.

9. [OPTIONAL] You can quickly and easily flash a nodeMCU with this python based flasher utility. Download and decompress this folder to a location on your computer. [TODO]


[ESP8266 FileSystem Uploader plugin]: <https://github.com/esp8266/arduino-esp8266fs-plugin>
[ESP32 FileSystem Uploader plugin]: <https://github.com/me-no-dev/arduino-esp32fs-plugin>
[WiFiManager Development Library]: <https://github.com/tzapu/WiFiManager/archive/development.zip>