We use 3 WS2812B LED rings to provide an Ambulance-like blink, as well as for debugging.

A mounted arduino Nano is used for controlling the LED's
The for debugging purposes, the arduino is connected to the toradex board using the SPI0 port of the toradex.

The protocol between the arduino and toradex is:

Payload Length: 11

**Byte 1:** I2C address (Arduino address: 0x08)

**Byte 2:** Mode (0x00 : Off, 0x01 : Blink mode, 0x02 : Rotate mode, 0x11 : Debug ring 1, 0x12 Debug ring 2, 0x13 : Debug ring 3)

In the debug mode, the toradex will control the colors of the rings using the rest of the bytes). The different debug modes will all change the arduino into debug mode, but they will only change the color of the specified ring.

**Byte 3-5:** RGB color of the specified ring



### Debug colors


