### Description
Onboard the UAV there is three serial connections. Two 433MHz telemetry modules and a U-Blox Sara-G340 module. One telemetry module is for the telemetry data from the PixHawk 2 flight controller. The other telemetry module is to be connected to the onboard SOC, the Toradex VF61 board. The GSM module is also connected to the VF61 board. The two connections to the Toradex VF61 board is two redundant links to the drone enabling the ground control station to terminate the UAV in flight, even though the communication to the flight controller is lost. The page about the VF61 board can be seen at [[Toradex VF61|VF61 board]]

### 433MHz Telemetry Modules
To setup the telemetry modules, a mission planner like APM (http://ardupilot.org/planner2/docs/installation-for-linux.html) can be used to setup both antennas through one of them. The key idea is to set the baud rate and the frequency range for the module accordingly. In order to connect the module to the the SOC board, the wires needs to be re soldered to fit the GPIOs on the Iris Carrier (extension) board.

### U-Blox Sara-G340 GSM Module
This module is features with a ROS node implemented in python. This node handles simple UDP communication with the module. There is however some simple steps for connection in order for the module to connect correctly; a) connect the antenna, b) connect the battery, c) connect the USB cable. Start the node with roslaunch (for debug messages, set DEBUG to true in the python node).

The module is tested and is able to send UDP packets to the server that runs the user interface (https://drone.stefanrvo.dk/). However, the modules retrieves a private IP address from the carrier (Telia-Telenor). So, at this moment, messaging to the module is not a possibility. 

### Attach GSM Module as a GSM ppp modem
For convenience and compability, it is possible to attach the GSM module as a normal ppp interface in Linux. This means, that it is possible to use like any other interface (e.g. Ethernet, wifi). To do that, follow these steps:
If you attach the module using this method, be sure to connect CTS and RTS as well as TX and RX. The LCP negtiation will fail otherwise!.
As we need these lines, the module should be attached to Serial-B, see image below:

![GSM serial setup](https://lh5.googleusercontent.com/LfGXBQ9AboVZM5Jq5WecyVQ_NZr3kYbM6zLPlKcEaoFNmvJtGeI8E8UWalPnBvNdFR0pUPs3LHIBgQw=w1920-h991)

#### Compile ppp kernel module.
The normal kernel does not come with all the required kernel modules to run ppp. This you need to compile the needed modules (see [here](https://www.toradex.com/blog/how-to-use-gsm-3g-4g-in-embedded-linux-systems) and [http://developer.toradex.com/knowledge-base/build-u-boot-and-linux-kernel-from-source-code](here))

for convienience, you can download modules for kernel 4.4.73 [here](https://github.com/RMUASD-Team1-2017/RMUASD/raw/master/modules.zip). Replace them with the existing modules.

#### Setup
Now you should setup the modem. You need to copy the files from setup/ppp to /etc/ppp on your device.
Edit /etc/ppp/peers and use the right serial device
Now you can start the connection using pon mobile-noauth. Exit using poff -a

#### Issues
Sometimes communication with the GSM module fails. This seems to be caused by some power issue, and can most of the time be fixed by unplugging GND and VCC and plugging them in with GND first followed by VCC. If VCC is plugged in first, the module startup seems to fail consistently.

The issue may be related to insufficient power being supplied by the carrier board. The issue seems to be mostly migigated if the module gets power from the battery at the same time as from the board.



#### Speed
The GPRS speed seems to be approximately 10Kbit/s in both directions (tested with iperf3).

#### Stability
Apart from the issues of the start sequence, the connection seems to be quite stable.
The packet loss and round trip time to googles DNS servers (8.8.8.8) was tested over a period of 8.5 hours, and gave the following results:

--- 8.8.8.8 ping statistics ---

30624 packets transmitted, 30570 packets received, 0% packet loss

round-trip min/avg/max = 444.819/650.421/6308.437 ms


#### Debugging GSM startup sequence.
Since the startup for the GSM module is sometimes unreliable, some debug measures is implemented:
* LED on pin 15:
A LED can be attached between pin 15 and VCC (3.3V). The pin will be pulled low when a ppp connection have been established, and pulled high if the connection breaks.

* LED on GSM TX
A LED can be attached between the GSM modules TX pin (carrier board RX pin. Beware, the silkscreen on the GSM board have reversed TX/RX markings) and VCC (3.3V). This will cause the LED to flash when data is transmitted from the module to the carrier board. The expected behavior is that the led will flash for the first seconds after power on as the board sets up the pin. After about 30 seconds, the ppp connection will begin to be initialised, and you should see some flashing on the LED After the connection have been established, the LED should flash approximately every second. This is caused by an enabled service, which pings googles DNS service every second. When a ping respond arrives, the RX pin will transmit data.

A video of a nominal startup sequence can be seen here: https://drive.google.com/file/d/0B2gnyToYzY49NElYTXpTR2dValk/view


## UART port usage:
* UART_B (/dev/ttyLP2) -- PX4 connection
* USB_1 (/dev/ttyGSM) -- GSM module 
* UART_A (dev/ttyLP0) --  Boot prompt, firmware upload etc.
* USB_2 (dev/ttyGPS) -- GPS module
* UART_C (/dev/ttyLP1) -- TELEM1 TX (communication from the telem1 radio link)
