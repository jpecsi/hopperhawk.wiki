## Methods
* [Configure via Serial Connection](https://github.com/jpecsi/hopperhawk/wiki/Wifi-Setup#configure-via-serial)
* [Configure via Wireless](https://github.com/jpecsi/hopperhawk/wiki/Wifi-Setup#configure-via-wireless)


***


## Configure via Serial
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

<br>

## Configure via Wireless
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