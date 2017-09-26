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

### Issues
Sometimes communication with the GSM module fails. This seems to be caused by some power issue, and can most of the time be fixed by unplugging GND and VCC and plugging them in with GND first followed by VCC. If VCC is plugged in first, the module startup seems to fail consistently.

The issue may be related to insufficient power being supplied by the carrier board. The issue seems to be mostly migigated if the module gets power from the battery at the same time as from the board.



### Speed
The GPRS speed seems to be approximately 10Kbit/s in both directions (tested with iperf3).