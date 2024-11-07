## Update Intervals
| Statistic | Frequency |
| :-------: | :-------- |
| Battery Voltage | 10 Minutes |
| Battery Remaining (%) | 10 Minutes | 
| Hopper Level | 15 Minutes |
| Pellets Remaining (%) | 15 Minutes |


Note: _These frequencies can be customized by manually uploading the ESPHome configuration file to a fresh ESPHome install (more information is [provided here](https://github.com/jpecsi/hopperhawk/wiki/advanced-configuration))_

<br>

## Core Components

| Component | Description |
| --------- | ----------- |
| Microcontroller | ESP32-WROOM-32E-N4 |
| Battery Charge Controller | MCP73871T |
| Measurement Sensor | TOF10120 |

<br>

## Schematics & STLs
| Hardware Version | Compatible Enclosure |
| ---------------- | -------------------- |
| [Version 1.4 (03/23/2024)](https://github.com/jpecsi/hopperhawk/blob/main/hardware/schematics/HopperHawk_Rev1.4.pdf) | [Case/Enclosure](https://github.com/jpecsi/hopperhawk/tree/main/hardware/enclosure) |