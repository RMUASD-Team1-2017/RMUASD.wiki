### Description
Onboard the UAV there is three serial connections. Two 433MHz telemetry modules and a U-Blox Sara-G340 module. One telemetry module is for the telemetry data from the PixHawk 2 flight controller. The other telemetry module is to be connected to the onboard SOC, the Toradex VF61 board. The GSM module is also connected to the VF61 board. The two connections to the Toradex VF61 board is two redundant links to the drone enabling the ground control station to terminate the UAV in flight, even though the communication to the flight controller is lost. The page about the VF61 board can be seen at [[Toradex VF61|VF61 board]]

### 433MHz Telemetry Modules
To setup the telemetry modules, a mission planner like APM (http://ardupilot.org/planner2/docs/installation-for-linux.html) can be used to setup both antennas through one of them. The key idea is to set the baud rate and the frequency range for the module accordingly. In order to connect the module to the the SOC board, the wires needs to be re soldered to fit the GPIOs on the Iris Carrier (extension) board.

### U-Blox Sara-G340 GSM Module
This module is features with a ROS node implemented in python. This node handles simple UDP communication with the module. There is however some simple steps for connection in order for the module to connect correctly; a) connect the antenna, b) connect the battery, c) connect the USB cable. Start the node with roslaunch (for debug messages, set DEBUG to true in the python node).

The module is tested and is able to send UDP packets to the server that runs the user interface (https://drone.stefanrvo.dk/). However, the modules retrieves a private IP address from the carrier (Telia-Telenor). So, at this moment, messaging to the module is not a possibility. 