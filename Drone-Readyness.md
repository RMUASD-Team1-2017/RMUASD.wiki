Before starting a mission, the system checks whether the drone and system is in a healthy state and ready to start the mission.
The following checks will be made:
## OES
* The drone have a GPS fix on both its GPS's
* The drone got a working GSM connection
* The drone got a working MAVLINK connection to the flight controller.
* The drone is within the geofence, and geofence checking is operational.

## GCS
* 