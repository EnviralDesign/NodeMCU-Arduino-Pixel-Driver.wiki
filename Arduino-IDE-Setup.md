### IDE:

1. Install Arduino IDE 1.8.3 or later.
2. Go to File -> Preferences and add `http://arduino.esp8266.com/stable/package_esp8266com_index.json` to the Additional Boards Manager URLs
3. Go to boards manager, and install **esp8266** version **2.4.2** by *ESP8266 Community*
4. When a nodeMCU is plugged in the computer should recognize it in device manager as a serial device on **COM [NUM]** for windows.
5. You'll want to install some libraries. ultimately these will need to be included in your file:
6. Go to Sketch -> Include Library -> Manage Libraries
[TODO get actual names libraries as they appear in library manager]
```
#include <ArduinoJson.h>
#include <ESP8266WiFi.h>
#include <ESP8266WebServer.h>
#include <WiFiUdp.h>
#include <NeoPixelBrightnessBus.h>
#include <NeoPixelAnimator.h>
#include <WiFiManager.h>
#include <DoubleResetDetector.h>
#include <ESP8266mDNS.h>
#include <FS.h>
#include <EnviralDesign.h>
```
**EnviralDesign.h** is a library you'll find in this repository. You'll want to copy it to

5. Install the [ESP8266 FileSystem Uploader]. You will need this to upload other system files that are not compiled but come with the repo.

6. [OPTIONAL] You can quickly and easily flash a nodeMCU with this python based flasher utility. Download and decompress this folder to a location on your computer. [TODO]


[ESP8266 FileSystem Uploader]: <https://github.com/esp8266/arduino-esp8266fs-plugin>