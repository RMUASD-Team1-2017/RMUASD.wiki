## Abort Modes
This page will describe which abort modes should be implemented, both onboard the drone as well as from the GCS.
It will also describe which features are currently implemented, and which are yet to be implemented.
[*] means that the feature is impleneted,  [ ]  means that it is not.

# Discaimer: Hard abort from the OES does not currently trigger anything, but will just write an entry to the syslog. This is due to the possibility of coding errors, which would make the drone crash if a hard abort was triggers errorously. 

## Abort modes:
There are three ways which we do an abort. 1st is RTL, return to launch site, which happens en communication link failure. If the GPS link fails, we instead do a landing on site. On flight controller failure, we will perform a power cut.


## Link loss abort:
### GCS
- [x] GSM link loss: If the OES stops sending heartbeats for 20 seconds, the GSM connection is assumed lost. The GCS sends a RTL command.
- [x]  Telemetry link is lost: GCS will request an RTL through GSM, which the OES then performs

### OES
- [x] Telemetry loss: if telemetry is lost for more than 20 seconds, the OES request a RTL.
- [x] GSM loss: The OES monitors the network connectivity. If the GSM connection is lost but telemetry is still available, nothing is done. If network connectivity is available, but GCS connection is not, the GCS is assumed crashed and a RTL is triggered.



## GPS loss abort
OES:
- [x] If primary GPS is lost for more than 5 seconds, a landing is performed at the current postition [*]
- [x] If the primary and secondary GPS disagrees with more than 15 m + 10 m/s, a landing on the current position is performed.

## Flight controller failure
OES: - [x] if the flight controller failure is detected, a hard abort is performed by cutting motor power

## Manual Abort:
A hard abort(disarm or power cut) as well as a soft abort should be requestable through both GSM and 433 MHz
- [x] OES (GSM):
- [ ] GCS (433 MHz)

## Geofence abort:
- [x] Both the OES and GCS continuesly check that the drone does not breach the defined geofence. If a geofence breach is detected, the following actions are taken:
- Breach > 1m: RTL
- Breach > 20m: Land
- Breach > 40m: Motor abort

## Height abort:
- [x] Both the OES and GCS continuesly check that the drone does fly above the allowed altitude. If this is detected, the following actions are taken:
- Above 50m: RTL
- Above 80m: LAND
- Above 100m: Motor abort

## Battery abort abort:
Both the OES and GCS continuesly check that the battery voltage  does not drop below 3.5V per cell. If this is detected, the drone immediately changes to LAND mode 
- [x] OES
- [ ] GCS
