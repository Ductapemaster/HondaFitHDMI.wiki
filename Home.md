# Honda Fit HDMI Hack Wiki

## Project Goals
The main goal of this project is to modify the entertainment system in the 2015 Honda Fit in order to enable HDMI input while driving.  The purpose of this is so a user can use their phone or other HDMI device to display maps or other navigational aids on the display.  Currently, the HDMI input is only enabled while the car is in 'Park', or when the car ignition is off.  There are flags in the diagnostic menu of the head unit that indicate these states, among others.

The secondary goal of this project is to learn about CAN busses and to decode as much data as possible from the Fit's B-CAN network (and possibly the other CAN busses in the future).

## Background
The B-CAN or Body CAN network in a car carries data about the status of various non-critical sensors, such as the door-open sensors, lock/unlock sensors, HVAC status, etc.  This is in contrast to the F-CAN network, which generally carries data about more critical devices, like ABS brake control, traction control, engine timing, etc.  The head unit in the Fit is connected to both networks, but preliminary investigation shows that when the B-CAN network was disconnected, the HDMI port was disabled at all times.

## Possible Attack Vectors (make pages for each?)
* Head unit internals
* Wireless (WiFi/Bluetooth)
* HondaLink Application/Mirrorlink Protocol
* CAN Busses

## Project Resources
### Proof of Concept (Page + picture)
* Raspberry Pi
* CAN interface board from eBay
  * MCP2515 SPI CAN controller
  * TJA1050 CAN bus interface
* Linux socketCAN library (link)
* can-utils (link)
* Portable HDMI display for the RasPi, wireless keyboard

### Prototype Device (needs page + block diagram)
* Teensy 3.1
  * 1 native CAN bus interface
  * SPI port + MCP2515 for second interface
  * USB for data capture and debugging
* "MITM" PCB
  * Provides female header for data port from car (B-CAN network)
  * Provides male header to plug into head unit
* Monitors all data on CAN bus, injects correct "park" signal, forwards on to head unit
  * Also must pass reverse signal when appropriate in order to use the reverse camera

## Progress
So far, a majority of the data on the B-CAN bus has been decoded.  Out of about 55 unique CAN arbitration IDs, only 15 or so remain undecoded.  Among the decoded data is the gear shifter state.  The "park" value has been sent to the head unit (disconnected from the car's B-CAN network) which resulted in the proper flags being set in the head unit's diagnostic menu.  However, HDMI was not enabled in this case.

The VIN number is also sent over the bus to the head unit and displayed in the diagnostic menu.  The proper sequence of bytes was recorded and played back in addition to the park signal which had the same effect as the prior test - related flags set, no HDMI.  It's likely that the unit does not enable HDMI unless it receives proper data for all of the fields it is looking at (of which there are many more).
