## Contents
- [Adding the Device to Home Assistant](#add-the-device-to-home-assistant)
- [Exposed Entities](#exposed-entities)
- [Example Dashboard](#example-dashboard)
- [Example Automation](#example-automation)

<br>


## Configuration
_All configuration sections assume that HopperHawk has the latest compatible firmware running and is connected to your home network._

### Add the Device to Home Assistant
1. Turn HopperHawk **ON**
2. Login to Home Assistant
3. Install the `ESPHome` add-on via the add-on store in Home Assistant
`Settings -> Add-ons -> Add-On Store`

     Note: _If you don't have the ESPHome repository installed you can add it by [clicking this link](https://my.home-assistant.io/redirect/supervisor_addon/?addon=5c53de3b_esphome&repository_url=https%3A%2F%2Fgithub.com%2Fesphome%2Fhome-assistant-addon)_

     For additional support installing ESPHome, [check out the official documentation](https://esphome.io/guides/getting_started_hassio.html)

4. Once the ESPHome add-on is installed, HopperHawk should be immediately visible in `Settings -> Devices & services`

5. If you do not see the device in the **Discovered** section, click on the `ESPHome` tile - you should see HopperHawk appear as a configurable device

6. Once HopperHawk appears as a discoverable device, click `Configure` and add it


### Exposed Entities
| Entity Name | Entity ID | Data |
|:--|:--|:--|
| Hopper Level | sensor.hopperhawk_hopper_level | Distance from sensor to pellets (millimeters) |
| Battery Voltage | sensor.hopperhawk_battery_voltage | Current battery voltage|
| Battery Remaining | sensor.hopperhawk_battery_remaining| Battery life remaining (%) |
| Battery Status | sensor.hopperhawk_battery_status | Battery status (e.g. charging, charge complete, not plugged in) |
| Pellets Remaining | sensor.hopperhawk_pellets_remaining | Estimated pellets remaining (%) |
| Full Hopper Measurement | sensor.hopperhawk_full_hopper_measurement | Currently set measurement for a full hopper |
| Empty Hopper Measurement | sensor.hopperhawk_empty_hopper_measurement | Currently set measurement for an empty hopper |
| Measure Empty Hopper | button.hopperhawk_measure_empty_hopper | Calibration: Take a new measurement of an empty hopper |
| Measure Full Hopper | button.hopperhawk_measure_full_hopper | Calibration: Take a new measurement of a full hopper |
| Take Measurement | button.hopperhawk_take_measurement | Take a new/current measurement outside of the normal refresh cycle |



### Example Dashboard
#### YAML
```
type: vertical-stack
cards:
  - type: custom:mushroom-entity-card
    entity: input_boolean.smoking
    tap_action:
      action: toggle
  - graph: line
    type: sensor
    entity: sensor.hopperhawk_pellets_remaining
    detail: 1
    icon: mdi:fire
    name: Pellets Remaining
  - type: entities
    entities:
      - entity: sensor.hopperhawk_battery_remaining
        name: Battery Remaining
      - entity: sensor.hopperhawk_battery_status
        name: Battery Status
      - entity: sensor.hopperhawk_battery_voltage
        name: Battery Voltage
      - entity: sensor.hopperhawk_hopper_level
        name: Hopper Level
      - entity: button.hopperhawk_take_measurement
        name: Take a Measurement
title: Pellet Smoker


```

#### Screenshot/Demo
<img width="500" alt="Dashboard" src="https://github.com/user-attachments/assets/ecd63d35-b2fb-4c67-823d-847bb3278b3c">


### Example Automation
#### YAML
The below notification will send an alert once the hopper level reaches below 25% capacity. For my own setup, and to reduce false notifications, I created a toggle called "Smoking" that I enable when I turn the smoker on. This automation will check to make sure "Smoking" is enabled before sending an alert.

```
alias: "[Notify] Pellets Low in Smoker"
description: ""
triggers:
  - trigger: numeric_state
    entity_id:
      - sensor.hopperhawk_pellets_remaining
    below: 25
conditions:
  - condition: state
    entity_id: input_boolean.smoking
    state: "on"
actions:
  - action: notify.joe
    metadata: {}
    data:
      message: Pellets are running low!
      title: HopperHawk
mode: single
```
