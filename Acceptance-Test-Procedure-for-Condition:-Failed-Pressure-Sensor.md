# Acceptance Test Procedure for Condition: Failed Pressure Sensor

***

## Failure while pump inactive

1. Open a terminal to the controller (RPi) and tail the app.log:`tail -f app.log`
2. Cycle system until the system is at full pressure and the controller is in the FULLY_CHARGED state.

> <img src="https://upload.wikimedia.org/wikipedia/en/1/15/Ambox_warning_pn.svg" width="30">
> WARNING: If any of the following steps fail be prepared to turn off the pump manually to prevent a dangerous over-pressure situation. 

3. Disconnect the cable from the pressure sensor being careful not to pull on the cable or put lateral force on the sensor.
4. Validate that the following error messages are generated. Note that actual values may vary:

 `Rapid water pressure change detected. System shutdown.`<br>
 `  Change was measured as 40psi in 1.0 seconds.`


***

## Failure while pump inactive

1. Open a terminal to the controller (RPi) and tail the app.log:`tail -f app.log`
2. From either the FULLY_CHARGED or PARTIALLY_CHARGED states open a water draw.

WARNING: Perform the next step before the system reaches 50psi as indicated by the independent mechanical pressure gauge to avoid a possible over-pressure situation
3. Disconnect the cable from the pressure sensor being careful not to pull on the cable or put lateral force on the sensor.
4. Validate that the following error messages are generated. Note that actual values may vary:

> `Rapid water pressure change detected. System shutdown.`<br>
> `  Change was measured as 40psi in 1.0 seconds.`