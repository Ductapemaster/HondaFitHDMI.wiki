#Overview
The Raspberry Pi is great for prototyping, but is overkill for an eventual device that is to be embedded in the car.  A smaller device based on an embedded processor is necessary.  For this prototype the [Teensy 3.1](https://www.pjrc.com/teensy/teensy31.html) was chosen because of its CAN interface, library support, and low cost.

# Block Diagram
![Prototype Block Diagram](https://github.com/Ductapemaster/HondaFitHDMI/blob/master/wiki/images/proto_block_diagram.png)

#Design
The prototype is being built on a combination protoboard and breadboard.  The MCP2515 CAN interface board that was used for the Raspberry Pi is repurposed for the secondary CAN interface.  A TJA1040 CAN transceiver IC was removed from an OBDII reader and will be used for the main CAN interface.

##Power
For the prototype, USB will supply 5V power to the Teensy and the CAN peripherals.  The Teensy has a built-in 3.3V regulator for the processor, and all of the CAN peripherals require a 5V supply.  A ground wire will be connected to the chassis of the car as a reference point.

##Datasheets
[Microchip MCP2515 CAN Controller](http://ww1.microchip.com/downloads/en/DeviceDoc/21801G.pdf)

[NXP TJA1050 CAN Transceiver](http://www.nxp.com/documents/data_sheet/TJA1050.pdf)

[NXP TJA1040 CAN Transceiver](http://www.nxp.com/documents/data_sheet/TJA1040.pdf)

[Freescale MK20 Processor Series](https://www.pjrc.com/teensy/K20P64M72SF1.pdf)
