# Demo
A demonstration of the prototype hardware can be found here: https://youtu.be/ffWo1LNsV7A

# Project Goals
The main goal of this project is to modify the entertainment system in the 2015 Honda Fit in order to enable HDMI input while driving.  The purpose of this is so a user can use their phone or other HDMI device to display maps or other navigational aids on the display.  Currently, the HDMI input is only enabled while the car is in 'Park', or when the car ignition is off.  There are flags in the diagnostic menu of the head unit that indicate these states, among others.

The secondary goal of this project is to learn about CAN busses and to decode as much data as possible from the Fit's B-CAN network (and possibly the other CAN busses in the future).

# Background
The B-CAN or Body CAN network in a car carries data about the status of various non-critical sensors, such as the door-open sensors, lock/unlock sensors, HVAC status, etc.  This is in contrast to the F-CAN network, which generally carries data about more critical devices, like ABS brake control, traction control, engine timing, etc.  The head unit in the Fit is connected to both networks, but preliminary investigation shows that when the B-CAN network was disconnected, the HDMI port was disabled at all times.

# Progress
So far, a majority of the data on the B-CAN bus has been decoded.  Out of about 55 unique CAN arbitration IDs, only 15 or so remain undecoded.  Among the decoded data is the gear shifter state.  The "park" value has been sent to the head unit (disconnected from the car's B-CAN network) which resulted in the proper flags being set in the head unit's diagnostic menu.  However, HDMI was not enabled in this case.  

The VIN number is also sent over the bus to the head unit and displayed in the diagnostic menu.  The proper sequence of bytes was recorded and played back in addition to the park signal which had the same effect as the prior test - related flags set, no HDMI.  It's likely that the unit does not enable HDMI unless it receives proper data for all of the fields it is looking at (of which there are many more).

See the Proof of Concept page below for further test details.

* [[Proof of Concept|Proof-of-Concept]]
* [[Prototype Hardware|Embedded-Prototype-CAN-Interceptor]]

## Possible Attack Vectors (make pages for each?)
* [[Head unit internals|Head-Unit-Disassembly]]
* Wireless (WiFi/Bluetooth)
* HondaLink Application/Mirrorlink Protocol
* CAN Busses

# Wiki To-Do
* Add page for CAN bus data decoding
* Upload additional datasheets for disassembly page
* Organize wiki images better in repo
* Sidebar?


