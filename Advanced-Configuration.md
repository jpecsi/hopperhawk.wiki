## What is considered 'Advanced Configuration'?

The stock firmware for HopperHawk is not customizable, so you may wish to make changes or enhancements which would require a manual/advanced configuration. Below are a few situations that would warrant an advanced configuration:

1. You are using your own hardware
2. You want to enable an OTA password and/or API encryption (with Home Assistant)
3. You want to add/remove functionality (sensors, buttons, entity exposure, etc.)
4. You want to modify the hardware

<br>

## Instructions
In order to make HopperHawk customizable, you basically just need to load stock ESPHome firmware on it and upload my configuration file (at least as a starter). From there you can make any changes that you'd like! These steps assume you have installed ESPHome Dashboard on your Home Assistant instance, if not you can [refer to the official documentation](https://esphome.io/guides/getting_started_hassio.html).

1. [Follow the steps for your hardware version here for firmware flashing (but **do not upload the HopperHawk firmware**)](https://github.com/jpecsi/hopperhawk/wiki/Hardware-Setup)
2. On [https://web.esphome.io](https://web.esphome.io) instead of choosing `Install` select the `Prepare for first time use` button
3. Once the install completes, power cycle the device
4. Configure your wifi credentials via serial (click the three stacked dots (on the right side), then select `Configure Wifi` and enter your credentials when prompted)
5. Click `Connect` and wait for HopperHawk to connect to your network 
6. Wait for HopperHawk to connect to your network, and head to Home Assistant
7. Go to the ESPHome Dashbord in Home Assistant and adopt the new device
8. Configure your secrets file in Home Assistant to match the format [provided here](https://github.com/jpecsi/hopperhawk/blob/main/esphome/secrets.yaml)
9. Upload or copy/paste the contents of [hopperhawk.yaml](https://github.com/jpecsi/hopperhawk/blob/main/esphome/hopperhawk.yaml) into the configuration for the device and apply