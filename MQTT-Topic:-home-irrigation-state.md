[Back](https://github.com/jfghent/pumpcontroller/wiki/MQTT-Message-Library)

This message publishes the current state of the pump controller's finite state machine logic. We are archiving the states here as the sole source of documentation for this logic until the wiki is further developed.

### Payload:
**NONE** - Placeholder; should never happen.

**INIT** - occurs when the program is starting or is coming out of WELL_REST.

**FULLY_CHARGED** - system is at its maximum pressure and the pump is off. Will transition to PARTIALLY_CHARGED when the pressure drops below some threshold.

**PARTIALLY_CHARGED** - system is less than its maximum pressure but more than its trip point for turning on the pump. Once the pressure drops below the minimum it will transition to PUMP_START_INIT.

**PUMP_START_INIT** - housekeeping for PUMP_START; immediately transitions to PUMP_START

**PUMP_START** - starts the pump and ensures the current is within tolerance before transitioning to PUMPING. If there is a problem with the current it will transition to WELL_REST_START.

**PUMPING** - pump is running and monitoring current. If the current drops below a threshold it will transition to WELL_REST_START. If the pressure meets or exceeds the maximum pressure it will transition to FULLY_CHARGED and turn off the pump.

**PUMP_REST** - when the pump turns off it has a 30-second (programmable) cool-down period where no other requests will be honored. They will be stored and resume once the timeout has finished.

**WELL_REST_START** - housekeeping and initialization of the WELL_REST.

**WELL_REST** - time out state for letting the well recharge. When the timeout expires this state transitions to INIT.

**ERROR** - virtual state for handling errors. The ERROR state may be entered at anytime from any state. In early build it will be used to log error messages and halt the program to prevent hardware damage.

![pump_controller_state_diagram](https://github.com/jfghent/pumpcontroller/blob/master/images/pump_controller_state_diagram.png)<p>

[Edit Image](https://draw.io/?title=pump_controller_state_diagram.xml&url=https%3A%2F%2Fraw.githubusercontent.com%2Fjfghent%2Fpumpcontroller%2Fmaster%2Fimages%2Fpump_controller_state_diagram.xml) _Remember to save XML and export as PNG._ 