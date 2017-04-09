# Overview
In order to initially access and decode CAN data from the car, as much pre-made hardware and software was used.  The hardware setup consists of a CAN interface board from eBay that has an onboard TJA1050 transceiver and MCP2515 CAN controller.  This is then connected through a level shifter to the SPI bus on a Raspberry Pi.  The Pi's native support for the Linux [SocketCAN](http://www.pengutronix.de/software/libsocketcan/download/) library is leveraged alongside the [can-utils](https://github.com/linux-can/can-utils) package and a set of software forked from the ["toyothack" repository](https://github.com/fabiobaltieri/toyothack).  For live debugging, a portable HDMI screen and wireless keyboard is used for display and input.

Add image of setup

# Data Analysis
At first, CAN traffic on the BCAN network was captured and logged to a file to establish a baseline traffic image.  This revealed 51 unique CAN arbitration IDs presented on the network, with varying contents and payload lengths.  From there, further captures were made where one feature in the car was changed a few times, such as a turn indicator turned on and off or a door opened and closed.  The IDs pertaining to the feature being examined were found by comparing the capture where the feature was changed to the baseline "idle" capture and seeing which IDs presented more unique values.  For example if the passenger side door was exercised during a capture, the ID list was filtered such that only IDs with two unique payloads (open and closed states, we would assume) were visible.  The IDs matching these criteria were then monitored live while the feature was exercised to confirm the payload data was correct.

Other non-flag based data, such as the trip counters, steering wheel angle, clock, etc were harder to analyze, but with a combination of the above procedure and live monitoring while driving via the HDMI screen, most of the IDs and the data within them have been identified.  The data representations also required additional analysis, such as the scaling for the data from the individual wheel RPM sensors.  A full analysis of the bus data can be found [here](link!).  This listing will be updated as additional data is decoded from the car.

# Data Visualization
An application based on the original toyothack code is being developed that allows a user to see all of the decoded fields in real time, and in human-readable values.

# Discoveries
- There's a lot of data exposed on the BCAN network!
- It appears the head unit does not pay attention to its dedicated parking brake input signal.  Also, the parking brake signal is also available on the BCAN bus alongside the gear shifter position data.
- The BCAN bus enables other features on the head unit, such as:
  - The dynamic positioning lines in the rearview camera.  They used the steering wheel angle.
  - Trip counters, gas mileage, and fuel range
  - Setting the clock in the gauge cluster