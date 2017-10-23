## Abort Modes
This page will describe which abort modes should be implemented, both onboard the drone as well as from the GCS.
It will also describe which features are currently implemented, and which are yet to be implemented.
[*] means that the feature is impleneted, [ ] means that it is not.

# Discaimer: Hard abort from the OES does not currently trigger anything, but will just write an entry to the syslog. This is due to the possibility of coding errors, which would make the drone crash if a hard abort was triggers errorously. 

## Link loss abort:
### GCS
* GSM link loss: If the OES stops sending heartbeats for 20 seconds, the GSM connection is assumed lost. The GCS should identify the closest landing area and request the drone [ ].
* Telemetry link is lost: GCS will request an RTL through GSM, which the OES then performs [ ].

### OES
* Telemetry loss: if telemetry is lost for more than 20 seconds, the OES request a RTL [ ]
* GSM loss: The OES monitors the network connectivity. If the GSM connection is lost but telemetry is still available, nothing is done. If network connectivity is available, but GCS connection is not, the GCS is assumed crashed and a RTS is triggered. [ ].



## GPS loss abort
OES:
* If primary GPS is lost for more than 5 seconds, a landing is performed at the current postition [*]
* If the primary and secondary GPS disagrees with more than 15 m + 10 m/s, a landing on the current position is performed. [*]

## Flight controller failure
OES: if the flight controller failure is detected, a hard abort is performed by cutting motor power [ ]

## Manual Abort:
A hard abort(disarm or power cut) as well as a soft abort should be requestable through both GSM and 433 MHz
* OES (GSM): [*]
* GCS (433 MHz) [ ]