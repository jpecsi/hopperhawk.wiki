## What is considered 'Advanced Configuration'?

The stock firmware for HopperHawk is not customizable, so you may wish to make changes or enhancements which would require a manual/advanced configuration. Below are a few situations that would warrant an advanced configuration:

1. You are using your own hardware
2. You want to enable an OTA password and/or API encryption (with Home Assistant)
3. You want to add/remove functionality (sensors, buttons, entity exposure, etc.)
4. You want to modify the hardware

<br>

## Instructions
In order to make HopperHawk customizable, you basically just need to load stock ESPHome firmware on it and upload my configuration file (at least as a starter). From there you can make any changes that you'd like! These steps assume you have installed ESPHome Dashboard on your Home Assistant instance, if not you can [refer to the official documentation](https://esphome.io/guides/getting_started_hassio.html).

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
5. Instead of choosing `Install` select the `Prepare for first time use` button
6. Once the install completes, power cycle the device
7. Configure your wifi credentials via serial (click the three stacked dots (on the right side), then select `Configure Wifi` and enter your credentials when prompted)
8. Click `Connect` and wait for HopperHawk to connect to your network 
9. Wait for HopperHawk to connect to your network, and head to Home Assistant
10. Go to the ESPHome Dashbord in Home Assistant and adopt the new device
11. Configure your secrets file in Home Assistant to match the format [provided here](https://github.com/jpecsi/hopperhawk/blob/main/esphome/secrets.yaml)
12. Upload or copy/paste the contents of [hopperhawk.yaml](https://github.com/jpecsi/hopperhawk/blob/main/esphome/hopperhawk.yaml) into the configuration for the device and apply