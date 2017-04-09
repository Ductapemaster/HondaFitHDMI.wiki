# Overview
The Raspberry Pi is great for prototyping, but is overkill for an eventual device that is to be embedded in the car.  A smaller device based on an embedded processor is necessary.  For this prototype the [Teensy 3.1](https://www.pjrc.com/teensy/teensy31.html) was chosen because of its CAN interface, library support, and low cost.

# Block Diagram
![Prototype Block Diagram](https://github.com/Ductapemaster/HondaFitHDMI/blob/master/wiki/images/proto_block_diagram.png)

# Design
The prototype is being built on a combination protoboard and breadboard.  The MCP2515 CAN interface board that was used for the Raspberry Pi is repurposed for the secondary CAN interface.  A TJA1040 CAN transceiver IC was removed from an OBDII reader and will be used for the main CAN interface.

## Power
For the prototype, USB will supply 5V power to the Teensy and the CAN peripherals.  The Teensy has a built-in 3.3V regulator for the processor, and all of the CAN peripherals require a 5V supply.  A ground wire will be connected to the chassis of the car as a reference point.

## Connectors
The BCAN connector is a MX34-series connector from JAE.  These can be found online cheaply.

* Female PCB Socket (On head unit): JAE [MX34020NF1](https://estore.heilind.com/MX34020NF1/JAEMX34020NF1.html)
* Male Plug (From car): JAE [MX34020SF1](http://www.mouser.com/ProductDetail/JAE-Electronics/MX34020SF1/?qs=sGAEpiMZZMs7eK6h2EBtKnWTrtNQq8%252bVtTwgaPJDb5g%3d)
* Crimp Pins: [M34S75C4F1](http://www.mouser.com/Search/ProductDetail.aspx?R=M34S75C4F1virtualkey65610000virtualkey656-M34S75C4F1)

## Hardware
As of October 27th, 6 prototype boards have been ordered for first round hardware.  The layout and BOM can be found [here](https://github.com/Ductapemaster/HondaFitHDMI/tree/master/pcb/v1.0).

## Datasheets
[Microchip MCP2515 CAN Controller](http://ww1.microchip.com/downloads/en/DeviceDoc/21801G.pdf)

[NXP TJA1050 CAN Transceiver](http://www.nxp.com/documents/data_sheet/TJA1050.pdf)

[NXP TJA1040 CAN Transceiver](http://www.nxp.com/documents/data_sheet/TJA1040.pdf)

[Freescale MK20 Processor Series](https://www.pjrc.com/teensy/K20P64M72SF1.pdf)
