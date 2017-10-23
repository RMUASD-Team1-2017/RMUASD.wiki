The drone logic node is responsible for communicating and controlling the drone through the main telemetry link using MAVROS.

## State Machine
The node is build around a state machine, which represents the state of the UAV.
The following states are currently implemented:


1. Idle
2. Failed
3. Send Mission