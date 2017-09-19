### Description
Onboard the UAV there is three serial connections. Two 433MHz telemetry modules and a U-Blox Sara-G340 module. One telemetry module is for the telemetry data from the PixHawk 2 flight controller. The other telemetry module is to be connected to the onboard SOC, the Toradex VF61 board. The GSM module is also connected to the VF61 board. The two connections to the Toradex VF61 board is two redundant links to the drone enabling the ground control station to terminate the UAV in flight, even though the communication to the flight controller is lost.

### 433MHz Telemetry Modules

### U-Blox Sara-G340 GSM Module