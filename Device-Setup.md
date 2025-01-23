### Hardware Versions
| Version | Release Date |
|:--------:|:------------:|
| [1.0](#version-10) | 12/12/2024 |

<br>

### Considerations
1. USB-C port is power only, no data
2. In order to flash the board you will need to use a <a href="https://www.amazon.com/gp/product/B08BLKBK1K/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1" target="_blank">USB to TTL cable (4 pin)</a>
3. There is no BOOT button, instead there are two pins labeled FLASH that need to be tied together when flashing

<br>

### Install the Firmware
Note: Out of the box, HopperHawk should be flashed with the latest compatible version of the firmware. Use these steps if you are experiencing issues or need to factory reset the device. Before proceeding, be sure to [download the latest compatible firmware.](https://github.com/jpecsi/hopperhawk/releases/)

1. Connect your USB to TTL cable to the 4 pin header on the board (do not plug into your computer yet)
```
5v -> 5v
TX -> TXD      (The TX pin maps to RX on the ESP32)
RX -> RXD      (The RX pin maps to TX on the ESP32)
GND -> GND
```
2. Use a jumper to connect the **FLASH** pins (`GND -> IO0`)
3. Connect the USB TTL cable to your computer and flip the power switch on HopperHawk **ON**
4. Visit [https://web.esphome.io](https://web.esphome.io) using either _Google Chrome_ or _Microsoft Edge_
5. Click `Connect` and select the USB Serial connection when prompted
6. Click `Install` and upload the `.bin` file you downloaded previously
7. Click `Install` once again and while the firmware is installing disconnect the jumper placed in step 2 (on the **FLASH** pins)
8. Once the install completes, leave HopperHawk connected but power cycle the device using the switch

The firmware is now installed! The next step is connect your device to your home network!