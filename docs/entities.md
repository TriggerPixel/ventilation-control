---
title: Entities
description: The sensors and the switch that Ventilation Control adds, and how to use them in dashboards and automations.
order: 5
---

Ventilation Control adds one device for the system and one for each room.

![The device page of the system, with the Automatic control switch and the target speed](./images/device.png)

The entity IDs below are the defaults for a room called "Living room". Yours depend on the names you chose.

## Ventilation demand

`sensor.living_room_ventilation_demand`, one for each room.

How much air the room asks for, in %. The attributes show the demand of each measurement:

| Attribute | Present when |
|---|---|
| `temperature_demand` | The room has a temperature sensor and **Cool with outside air** is on |
| `humidity_demand` | The room has a humidity sensor |
| `co2_demand` | The room has a CO₂ sensor |

An attribute without a value means that a reading it needs is missing.

## Target speed

`sensor.ventilation_control_target_speed`

The speed that the fan should have, in %. The attribute `deciding_room` is the room that asks for the most air. It is empty when no room needs air.

![Details of the target speed, with the living room as the deciding room](./images/target-speed.png)

## Automatic control

`switch.ventilation_control_automatic_control`

Turn this off to control the fan yourself. The demands and the target speed are still calculated, but the fan is left alone. When you turn it on again, the fan immediately goes to the target speed. The switch keeps its position when Home Assistant restarts.

## Dashboard example

![A dashboard with a gauge for the target speed, a tile for each room and a switch for automatic control](./images/dashboard.png)

Add a **Manual** card to a dashboard and replace the entity IDs with your own:

```yaml
type: vertical-stack
cards:
  - type: gauge
    entity: sensor.ventilation_control_target_speed
    name: Ventilation
  - type: tile
    entity: sensor.living_room_ventilation_demand
    name: Living room
  - type: tile
    entity: sensor.bathroom_ventilation_demand
    name: Bathroom
  - type: tile
    entity: switch.ventilation_control_automatic_control
    name: Automatic control
```

## Automation example

This script runs the fan at full speed for 15 minutes, for example while you are cooking. After that, Ventilation Control takes over again.

```yaml
alias: Boost ventilation
mode: restart
sequence:
  - action: switch.turn_off
    target:
      entity_id: switch.ventilation_control_automatic_control
  - action: light.turn_on
    target:
      entity_id: light.ventilation_unit
    data:
      brightness_pct: 100
  - delay: "00:15:00"
  - action: switch.turn_on
    target:
      entity_id: switch.ventilation_control_automatic_control
```

If your ventilation unit is a `fan`, use `fan.set_percentage` with `percentage: 100` instead of `light.turn_on`.

> **Note:** If Home Assistant restarts during these 15 minutes, the script stops and **Automatic control** stays off. Turn it on again yourself.
