<img width="750" alt="HopperHawk" src="https://github.com/user-attachments/assets/2c2652fa-62c4-4501-b838-67db134b600e">

## What is HopperHawk?
HopperHawk is an ESPHome-based smart monitoring device designed for pellet smoker enthusiasts. Using a TOF10120 time-of-flight sensor, it continuously measures the pellet level in your smoker's hopper and reports real-time fill status directly to Home Assistant. This integration enables automated low-fuel notifications, ensuring your long smoking sessions never run out of pellets unexpectedly. The device features an 18650 LiPo battery with approximately 24 hours of operational battery life, making it a reliable, wireless solution for both overnight and extended smoking sessions. HopperHawk bridges the gap between traditional smoking and smart home automation, providing peace of mind for your low-and-slow cooking adventures.


<br>


## How do I use it?
_More specific setup/usage instructions are included in this wiki, this section is just an overview_


### First Time Setup
If you buy my hardware, the device will come pre-flashed with HopperHawk firmware. The only required steps will be to configure your wifi credentials using either the built in hotspot/portal or via serial connection to https://web.esphome.io

<br>

### Home Assistant
HopperHawk is based on ESPHome firmware which means it can integrate natively with Home Assistant! Once the device has been joined to your network you'll be able to add it as a device and begin using it right away. The following controls and sensors are provided in Home Assistant from the device:

**Controls**
- Measure the hopper **empty** (_required for calibration_)
- Measure the hopper **full** (_required for calibration_)
- Take a measurement (_take a measurement whenever you want outside of the normal frequency)

**Sensors**
- Battery life remaining (%)
- Battery status (_charging, not plugged in, no battery, etc._)
- Battery voltage (_used to estimate battery life remaining_)
- Calibration values for empty and full hopper measurements
- Current hopper level (mm)
- Pellets remaining (%)

<img width="503" alt="HASS Dashboard" src="https://github.com/user-attachments/assets/61885e4b-8cda-4cbc-9d6a-2501e197b93e">

<br> <br>


### Built-in Web Interface
If you don't use Home Assistant, the firmware includes a _simple_ built-in web interface that exposes the same controls and sensors. The only limitation here is that you won't be able to configure alerts or use the device for automations, scripts, etc.
