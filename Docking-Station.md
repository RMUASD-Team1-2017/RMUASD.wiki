### About
This node opens and closes the docking station.

### Important
The docking station node is intended to be able to simulate the operation of a docking station, as well as to actually open the real docking station. Therefore, a `var` is included called `simulation`, which should be set to `0` if simulating a docking station, and set to `1` (or some other value aside from `0`), if operating the real docking station. 

The simulation simply works by waiting for `5` seconds, and then returning that it has opened.