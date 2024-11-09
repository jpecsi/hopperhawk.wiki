## Contents
_Follow the link in the table below to get hardware specific instructions for your device_
| Version | Release Date |
|:--------:|:------------:|
| [1.4](#version-14) | 03/23/2024 |

<br>


## Version 1.4

### Considerations
This board was produced for development and testing, so it is lacking a few nice to haves that will be included in version 2.0.
1. USB-C port is power only, no data
2. In order to flash the board you will need to use a <a href="https://www.amazon.com/gp/product/B08BLKBK1K/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1" target="_blank">USB to TTL cable (4 pin)</a>
3. There is no BOOT button, instead there are two pins labeled FLASH that need to be tied together when flashing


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


### Connect to Wi-Fi

#### Configure via Serial
_Note: If you just finished flashing your firmware and everything is still connected, you can skip directly to step 5!_

1. Connect your USB to TTL cable to the 4 pin header on the board (do not plug into your computer yet)
```
5v -> 5v
TX -> TXD      (The TX pin maps to RX on the ESP32)
RX -> RXD      (The RX pin maps to TX on the ESP32)
GND -> GND
```
2. Connect the USB TTL cable to your computer and flip the power switch on HopperHawk **ON**
3. Visit [https://web.esphome.io](https://web.esphome.io) using either _Google Chrome_ or _Microsoft Edge_
4. Click `Connect` and select the USB Serial connection when prompted
5. Click the three stacked dots (on the right side), then select `Configure Wifi` and enter your credentials when prompted
6. Click `Connect` and wait for HopperHawk to connect to your network
7. Disconnect the cables [proceed to configure the device in Home Assistant](https://github.com/jpecsi/hopperhawk/wiki/home-assistant)

If you are not using Home Assistant, you should be able to reach the web interface using the URL [http://hopperhawk.local](http://hopperhawk.local) if that doesn't work, you will want to go onto your router to see what IP address was assigned. As with anything tech related, if for some reason it doesn't connect try power cycling!


#### Configure via Wireless
The serial connection is _technically_ more secure as the built in hotspot/captive portal does not support SSL/TLS so all data is sent unencrypted. However, due to the fact that you are connecting a single device to the hotspot to provide wireless credentials the risk is incredibly low. 

1. Turn on HopperHawk and wait 30-45 seconds
2. A new wifi network will appear `HopperHawk`, connect to it using password `HopperHawk2024`
3. Once connected, open a web browser and visit [http://hopperhawk.local](http://hopperhawk.local)
4. Scroll down and enter your wifi credentials, click `Save`
5. HopperHawk will connect to your wifi and disable the built in hotspot
6. Proceed to configure the device in Home Assistant

If you are not using Home Assistant, you should be able to reach the web interface using the URL [http://hopperhawk.local](http://hopperhawk.local) if that doesn't work, you will want to go onto your router to see what IP address was assigned. As with anything tech related, if for some reason it doesn't connect try power cycling!

You'll be able to use the built in hotspot/captive portal in any of the following situations:
- You are turning HopperHawk on for the first time
- You just installed the firmware
- You previously had the device connected, but your wifi network has changed (and the original is no longer available)