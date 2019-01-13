### ESP8266:

When using the esp8266, this platform only supports 1 strip of pixels connected to the hardware accelerated pin of the nodeMCU. **GPIO3 aka RXD0** seen below - fourth from the bottom, on the right.

![alt tag](https://pradeepsinghblog.files.wordpress.com/2016/04/nodemcu_pins.png?w=616)

Generally it's best practice to use a high speed level shifter when driving 5v leds from a 3.3v device, but in most cases where the data wire between the driving pin and the first led is short, you can get away with no level shifter.

I've had hit or miss performance with breadboards, so if you're staying with 3.3v be sure all connections between wires and joints are as solid as possible.

### ESP32:

The ESP 32 can drive pixels from any pin below 32. In the example, we use pin 21

![alt tag](https://cdn.instructables.com/FOL/YWLI/JEOILQ5U/FOLYWLIJEOILQ5U.LARGE.jpg)

### Teeensy 3.2:
[TODO]