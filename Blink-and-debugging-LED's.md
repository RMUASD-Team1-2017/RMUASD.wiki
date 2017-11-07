We use 3 WS2812B LED rings to provide an Ambulance-like blink, as well as for debugging.

A mounted arduino Nano is used for controlling the LED's
The for debugging purposes, the arduino is connected to the toradex board using the SPI0 port of the toradex.

The protocol between the arduino and toradex is:

Payload Length: 11

**Byte 1:** I2C address (Arduino address: 0x08)

**Byte 2:** Mode (0x00 : Off, 0x01 : Blink mode, 0x02 : Rotate mode, 0x03 : Debug mode, the toradex will control the colors of the rings using the rest of the bytes)

**Byte 3-5:** RGB color of outer ring

**Byte 6-8:** RGB color of middle ring

**Byte 9-11:** RGB color of inner ring


### Debug colors


