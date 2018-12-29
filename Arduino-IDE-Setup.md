### IDE:

1. Install Arduino IDE 1.8.3 or later.libraries etc.
2. Go to boards manager, and install **esp8266** version **2.3.0** by *ESP8266 Community*
3. When a nodeMCU is plugged in the computer should recognize it in device manager as a serial device on **COM 3**
4. You'll want to install some libraries. ultimately these will need to be included in your file:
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