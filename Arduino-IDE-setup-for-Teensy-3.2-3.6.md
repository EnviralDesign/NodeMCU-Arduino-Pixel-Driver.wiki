### IDE setup

NOTE: If you do not want to change or modify the code, or would just prefer a less complicated way to flash your device, you can skip this and go straight to [this page](https://github.com/EnviralDesign/NodeMCU-Arduino-Pixel-Driver/wiki/Programming-your-Teensy-board) to download the simple flasher.

1. Install Arduino IDE 1.8.3 or later.
2. Download and install the [Teensyduino addon](https://www.pjrc.com/teensy/td_download.html) for the Arduino IDE.
4. When a teensy is plugged in via usb, the computer should recognize it in device manager as a serial device in the COM and LPT section (windows).
5. You'll want to install some libraries. Ultimately, these will need to be included in your file. Go to Tools -> Manage Libraries and install the following:

    * **OctoWS2811**: Version **1.4** or greater
    * **FastLED**: Version **3.1.6** or greater
    * **EEPROM**: Version **2.0** or greater

7. **EnviralDesign.h** is a library located within the sketch folder. You do not need to install it.