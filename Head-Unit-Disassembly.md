# NR241UH Head Unit
Details on the internals of the Mitsubishi NR-241UH Head Unit.  This page will be updated as details and datasheets are found.
# Service Manual
No service manual has been found for the 241UH model, but a [manual for the 242UM model](https://github.com/Ductapemaster/HondaFitHDMI/blob/master/wiki/manuals/NR-242UM-13LND0_13-WS.pdf) is available.  The unit is similar, but not the same as the 241UH.  The manual contains full schematics and part listings, which are very useful since some pieces are shared or at least similar between the two units.
# Disassembly
## CPU PCB
![](https://github.com/Ductapemaster/HondaFitHDMI/blob/master/wiki/hu_internals/annotated/pcb_cpu_top.JPG)
![](https://github.com/Ductapemaster/HondaFitHDMI/blob/master/wiki/hu_internals/annotated/pcb_cpu_bottom.JPG)
### Datasheets
#### Top-side Components
* [ADV7611 HDMI Receiver](https://github.com/Ductapemaster/HondaFitHDMI/blob/master/wiki/datasheets/ADV7611.pdf)
* [M1S Processor](https://github.com/Ductapemaster/HondaFitHDMI/blob/master/wiki/datasheets/SH7780_hw_manual.pdf)
* TJA1050 CAN Transceiver
* [SN74CBTLV3861 10-bit FET Bus Switch](https://github.com/Ductapemaster/HondaFitHDMI/blob/master/wiki/datasheets/sn74cbtlv3861.pdf)

#### Bottom-side Components
* [AK8858 Composite Video Decoder](https://github.com/Ductapemaster/HondaFitHDMI/blob/master/wiki/datasheets/AK8858.pdf)
* [SN74CBTLV3861 10-bit FET Bus Switch](https://github.com/Ductapemaster/HondaFitHDMI/blob/master/wiki/datasheets/sn74cbtlv3861.pdf)
* [MX29GL640ELT2I-70G 64MBIT Flash](https://github.com/Ductapemaster/HondaFitHDMI/blob/master/wiki/datasheets/MX29GL640E.pdf)
* [TPS43336 Switching Regulator](https://github.com/Ductapemaster/HondaFitHDMI/blob/master/wiki/datasheets/tps43336-q1.pdf)
* [1GBIT DDR3](https://github.com/Ductapemaster/HondaFitHDMI/blob/master/wiki/datasheets/1Gb_AIT_AAT_DDR3_SDRAM.pdf)
* [PCM1808 Stereo ADC](https://github.com/Ductapemaster/HondaFitHDMI/blob/master/wiki/datasheets/pcm1808.pdf)

## Audio PCB
![](https://github.com/Ductapemaster/HondaFitHDMI/blob/master/wiki/hu_internals/annotated/pcb_audio_top.JPG)
![](https://github.com/Ductapemaster/HondaFitHDMI/blob/master/wiki/hu_internals/annotated/pcb_audio_bottom.jpg)
### Datasheets
#### Top-side Components
* SAF7741HV/135 Digital Audio Processor
* 70F3939B V850 CPU
* [24C128 EEPROM](https://github.com/Ductapemaster/HondaFitHDMI/blob/master/wiki/datasheets/24c128.pdf)
* [TDA7051 Audio Power Amp](https://github.com/Ductapemaster/HondaFitHDMI/blob/master/wiki/datasheets/CD00278573.pdf)
* [HA12240 2-wire Serial Transceiver](https://github.com/Ductapemaster/HondaFitHDMI/blob/master/wiki/datasheets/HA12240.pdf)

#### Bottom-side Components
* [L9820 High Side FET Driver](https://github.com/Ductapemaster/HondaFitHDMI/blob/master/wiki/datasheets/l9820.pdf)
* [RRH050 PFET](https://github.com/Ductapemaster/HondaFitHDMI/blob/master/wiki/datasheets/rrh050p03.pdf)
* [NJM4580 Audio Op-amp](https://github.com/Ductapemaster/HondaFitHDMI/blob/master/wiki/datasheets/njm4580.pdf)
* TJA1040 CAN Transceiver


## V850 JTAG
The Debug/JTAG port of the V850 processor is broken out to connector C6251 (shown below) on the Audio board.  All signals are routed through 100k series resistors, so the connector is designed only for watching debug information rather than sending it.

|Pin|Function|
|:-:|:------:|
|2|V850 DDI/TDI|
|3|V850 DDO/TDO|
|4|V850 DCK/TCK|
|5|V850 DMS/TMS|

![](https://github.com/Ductapemaster/HondaFitHDMI/blob/master/wiki/hu_internals/annotated/pcb_audio_v850detail.JPG)
![](https://github.com/Ductapemaster/HondaFitHDMI/blob/master/wiki/hu_internals/annotated/v850_debug_signals.png)

## Display PCB
![](https://github.com/Ductapemaster/HondaFitHDMI/blob/master/wiki/hu_internals/annotated/pcb_display_bottom.jpg)
### Datasheets
* NJM2115 Op-amp
* CY8CTMA616AA Touch Screen Controller (No datasheet available)
* UGKZ2-E06A WiFi/Bluetooth Module
