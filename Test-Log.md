#Testing with Raspberry Pi Proof of Concept Hardware
##Test One
In order to test how much data the head unit requires to enable the HDMI input, the following test was carried out:
- Disconnect the BCAN network from the head unit
- Connect the RasPi and CAN bus interface directly to the head unit to act like the BCAN bus
- Ground the parking brake signal to tell the unit the parking brake is enabled
- Send the "I'm in park" data frame to the head unit at regular intervals
- Test the HDMI input and see what the related flags say in the diagnostic menu

Unfortunately, this did not have the intended effect and the HDMI input was not enabled during the test.  However, the correct flags for enabling the video signal in the head unit's diagnostic menu were triggered!

##Test Two
It was also discovered that the vehicle's VIN is sent over the BCAN bus and displayed in the diagnostic menu.  This feature is likely intended to prevent theft of the head unit, as it is "registered" to the car's VIN.  The following test was carried out to test if this had an effect on the HDMI input:
- Same hardware setup as test one
- Modify script from test one to also send the appropriate VIN number sequence to the head unit
- Test diagnostic flags and HDMI input

The results were the same as test one, but the VIN flag was correctly triggered in the diagnostic menu.  From this test, it can be deduced that the head unit likely requires a minimum valid configuration of the BCAN bus before it enables the HDMI input.

##Further Testing
Further testing was planned with this hardware, but since the new Teensy-based hardware was easy to put together, it was abandoned.  All new tests will be performed with the Teensy hardware.

#Testing with Teensy-based Hardware
##CAN Passthrough/Monitoring
Using the internal CAN bus and a MCP2515 CAN module, a one-way CAN passthrough device was created.  It takes all the data received from the car's BCAN bus and mirrors it to the head unit's CAN bus.  Additionally, when a frame is received from the car, it is decoded into human-readable format and sent to the USB serial port on the Teensy.

All functions of the head unit, with the exception of the clock (it requires data in the other direction than the unit was communicating) appeared to work normally.

The firmware used for this test is available in the repo here: [can_passthrough_monitor](https://github.com/Ductapemaster/HondaFitHDMI/blob/master/teensy/can_passthrough_monitor/)

##CAN Data Manipulation
Using the framework that the previous test provided, the appropriate CAN data to enable HDMI input while driving was injected into the CAN bus datastream before it was sent off to the head unit.  Initially, only the gear shifter signal was modified so that only the "park" state was sent.  This worked while the car was stationary (as in the prototype demo video), however when the car was moving, HDMI was once again disabled.

To get around this, the vehicle speed frame was also modified so that the speed reported to the head unit was 0.  This not only enabled HDMI input at all times, but also had the effect of disabling all of the "safety lockout" features of the head unit.  Menus and features that were disabled while the vehicle was in motion became permanently enabled.

This test's firmware is available here: [hdmi_enable](https://github.com/Ductapemaster/HondaFitHDMI/blob/master/teensy/hdmi_enable/)

Some modifications are planned for the libraries used to implement this firmware, but other than that, this code achieves the project's main goal!

##Further testing
More data on the BCAN bus needs to be decoded.  There are features that exist on the bus that either have been observed and undocumented/unanalyzed, or totally unobserved.  This testing is ongoing.

#Could Be Interesting?
1. What happens when we send a different VIN to the head unit than it has seen before?  Might want to have the radio unlock key on hand for this one.
2. What happens when we tell the unit the gear shifter is in reverse and no steering angle is sent to the bus?  What about when only the gear shifter frame is sent with no other data?