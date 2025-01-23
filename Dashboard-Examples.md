## Dashboard Page
<img width="1178" alt="hass_dashboard" src="https://github.com/user-attachments/assets/450c8b72-4bf9-43f3-8ccc-10c4f5835708" />

### YAML
```
code
```


## Entities Card
<img width="500" alt="entities" src="https://github.com/user-attachments/assets/fd805751-8088-46bb-a2bd-edc4bf28fd7a" />

### YAML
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
