The drone logic node is responsible for communicating and controlling the drone through the main telemetry link using MAVROS.

## State Machine
The node is build around a state machine, which represents the state of the UAV.
The following states are currently implemented:

1. Idle - The state in which the drone waits for a new mission.
2. Failed - For whenever a fail happens.
3. Send Mission - Sends the mission received from path planner.
4. Arm - Sends arm commando to UAV.
5. Waiting State - Waits untill arm is done.
6. Auto Mission - Sends a request to go into mission mode
7. Start Mission - Checks if the drone has reached 5 meters height.
8. On Mission - When the drone is on its way and flying the mission.
9. Mission Done - When the drone has landed and is disarmed.
10. Soft Abort RTL - Sends RTL commando to drone (can be activated through ROS service).
11. Soft Abort Land - Same as above, but with Land commando.
12. Hard Abort - Same as above, but will disarm the drone anytime.
13. Wait for Continue - State for waiting after Soft aborts, which enables it to continue if necessary.

## Mission Mode
The pixhawks own Mission mode is used for autonomous flight. It requires one to send a mission containing all the intended waypoints with latitude/longitude coordinates. Different actions can be taken for each waypoint, and we use the three main ones; takeoff (22), navigate (16), and land (21). 
Each waypoint can take various parameters to alter the behaviour of the drone during the execution. These parameters can be found on the [[Mavlink Common Messages|http://mavlink.org/messages/common]] page. 
After successfully sending a mission, the drone can be set to mission mode by changing its state to AUTO.MISSION. As soon as the drone is armed (also if it is done prior to setting the mode) the drone will try to execute the given mission.  
The flow of the drone logic is to first clear whatever mission might be on the drone, and check that it is gone by requesting the mission afterwards and checking there is no waypoints. The reason is that the service return values (whether it was successfully sent or not) does not always seem to be right, therefore we need to do the check by requesting again. After clearing, the mission is sent and checked in the same manner. The drone is then armed, and the mode is set to AUTO.MISSION. 

## Aborts
It is possible to sent aborts

## MAVROS
To avoid sending/requesting parameters during flight, comment out lines 513 - 518 in param.cpp under plugins in MAVROS source code. 
 