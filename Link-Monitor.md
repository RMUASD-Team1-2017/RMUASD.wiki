The link monitor node will monitor the two links to the drone, namely the telemetry and GSM link. 
Each link is checked every second using a timer, and will publish a true/false message when the link is established/lost. 

## Topics
The status of the telemetry link which uses MAVROS is published on /link_monitor/timeout_mavros.
The status of the GSM link is published on /link_monitor/timeout_GSM

## Example
The drone is connected with the telemetry link and GSM link, and the monitor is started. The telemetry link is lost for more than the accepted downtime (20 seconds as of this writing, can be seen in link_monitor_node.py class), and a single message with a bool = false is published on /link_monitor/timeout_mavros. After 50 seconds the link returns, and a single message bool = true is published on /link_monitor/timeout_mavros. 
