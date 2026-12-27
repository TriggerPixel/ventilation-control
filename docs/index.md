---
title: Ventilation Control
description: A Home Assistant integration that lets your mechanical ventilation follow the temperature, humidity and CO₂ of every room.
order: 0
---

Mechanical ventilation usually follows one sensor at best, often in the living room. It does not notice a stuffy bedroom or a steamy bathroom.

Ventilation Control is an integration for Home Assistant that uses the sensors in **all** your rooms. Each room asks for the air it needs, and the ventilation unit follows the room that needs it most.

![The Ventilation Control page in Home Assistant, with a bathroom and a living room](./images/overview.png)

## What it does

- **Ventilates only when it helps.** Outside air has to be cooler to cool a room, and drier to dry it.
- **Does not work against the heating.** A room is not cooled while its thermostat is in a heating mode.
- **Keeps quiet at night.** You can limit the speed between two times.
- **Adapts to each room.** A bathroom can respond more strongly than a bedroom.
- **Runs locally.** You set it up entirely in Home Assistant, in English or Dutch.

## What you need

- Home Assistant 2026.9 or newer.
- A ventilation unit whose speed you can set from Home Assistant. It can be a dimmable `light` (such as a 0–10 V dimmer), a `fan` with adjustable speed, or a `number`.
- A weather entity, or your own outside temperature sensor. To control humidity with your own sensors, you also need an outside humidity sensor.
- In each room, at least one of these:
  - a CO₂ sensor
  - a temperature sensor
  - a temperature sensor and a humidity sensor

## Where to start

1. [Install the integration](./installation/).
2. [Set up your fan and rooms](./setup/).
3. After a few days, [adjust the response](./tuning/) if something is not to your liking.

## All pages

- [Installation](./installation/)
- [Setup guide](./setup/)
- [How it works](./how-it-works/): how the speed is calculated, with examples
- [Settings](./settings/): all defaults and allowed values
- [Entities](./entities/): with a dashboard and an automation example
- [Tuning](./tuning/)
- [Troubleshooting](./troubleshooting/)
