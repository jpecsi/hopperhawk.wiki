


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
