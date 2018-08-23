
|Topic|Persistence|QoS|Publisher|Subscriber|
|---|---|---|---|---|
|**home/irrigation/state**|True|2|IoTest2 (Pump Controller)|Irrigation Controller<br>Irrigation Web Interface|


### Payload:
**NONE** - should never happen
**INIT** - occurs when the program is starting or is coming out of WELL_REST.
**FULLY_CHARGED** - system is at its maximum pressure and the pump is off. Will transition to PARTIALLY_CHARGED when the pressure drops below some threshold.
**PARTIALLY_CHARGED** - system is less than its maximum pressure but more than its trip point for turning on the pump. Once the pressure drops below the minimum it will transition to PUMP_START_INIT.<br>PUMP_START_INIT - housekeeping for PUMP_START; immediately transitions to PUMP_START<br>PUMP_START - starts the pump and ensures the current is within tolerance before transitioning to PUMPING. If there is a problem with the current it will transition to WELL_REST_START.
PUMPING - pump is running and monitoring current. If the current drops below a threshold it will transition to WELL_REST_START. If the pressure meets or exceeds the maximum pressure it will transition to FULLY_CHARGED and turn off the pump.<br>PUMP_REST - when the pump turns off it has a 30-second (programmable) cool-down period where no other requests will be honored. They will be stored and resume once the timeout has finished.<br>WELL_REST_START - housekeeping and initialization of the WELL_REST.<br>WELL_REST - time out state for letting the well recharge. When the timeout expires this state transitions to INIT.|