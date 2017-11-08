We use 3 WS2812B LED rings to provide an Ambulance-like blink, as well as for debugging.

A mounted arduino Nano is used for controlling the LED's
The for debugging purposes, the arduino is connected to the toradex board using the SPI0 port of the toradex.

The protocol between the arduino and toradex is:

#### Set the color of a ring or change mode
Payload Length: 5

**Byte 1:** I2C address (Arduino address: 0x08)

**Byte 2:** Mode (0x00 : Off, 0x01 : Blink mode, 0x02 : Rotate mode, 0x11 : Debug ring 1, 0x12 Debug ring 2, 0x13 : Debug ring 3, 0x20 : Debug mode)

In the debug mode, the toradex will control the colors of the rings using the rest of the bytes). The different debug modes will all change the arduino into debug mode, but they will only change the color of the specified ring.
Debug mode will only be activated by 0x20, and not 0x11, 0x12, 0x13.

**Byte 3-5:** RGB color of the specified ring

#### Set a single color component of a ring
Payload Length: 4
**Byte 1:** I2C address (Arduino address: 0x08)

**Byte 2:** Mode (0x11 : Debug ring 1, 0x12 Debug ring 2, 0x13 : Debug ring 3)

**Byte 3:** Color component (0x01 : red, 0x02 : green, 0x03 : blue)
**Byte 4:** value for the color component

#### Read color of a ring:
** Set ring to read from **

**Byte 1:** I2C address (Arduino address: 0x08)

**Byte 2:** Ring (0x11 : Debug ring 1, 0x12 Debug ring 2, 0x13 : Debug ring 3)

** Read the color **

** Byte 1-3 ** Color RGB

### Debug colors


