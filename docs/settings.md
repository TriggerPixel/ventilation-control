---
title: Settings
description: All shared settings and room settings of Ventilation Control, with their defaults and allowed values.
order: 4
---

## Shared settings

These settings apply to all rooms. On the integration page, select the gear next to **Ventilation Control** to change them.

![The settings form with sections for temperature, humidity, CO₂, and speed and night](./images/settings.png)

### Temperature

| Setting | Default | Allowed | Effect |
|---|---:|---:|---|
| Target temperature | 21 °C | 10–35 °C | Rooms are cooled above this temperature when it is cooler outside. |
| Temperature response | 5 %/°C | 0–20 %/°C | Demand for each degree above the target. Higher is stronger. |
| Maximum temperature demand | 50% | 0–100% | The most air that temperature can ask for. |

Temperatures are entered in °C. Sensors in °F also work, and are converted.

### Humidity

| Setting | Default | Allowed | Effect |
|---|---:|---:|---|
| Minimum humidity | 40% | 1–50% | Below this, a room is humidified when the outside air is more humid. |
| Maximum humidity | 60% | 50–90% | Above this, a room is dried when the outside air is drier. |
| Humidity range | 20% | 1–100% | How far outside the limits the maximum demand is reached. Lower is stronger. |
| Maximum humidity demand | 50% | 0–100% | The most air that humidity can ask for. |

### CO₂

| Setting | Default | Allowed | Effect |
|---|---:|---:|---|
| Target CO₂ | 500 ppm | 300–2,000 ppm | Above this, a room asks for air. Outside air is already above 400 ppm. |
| CO₂ range | 1,500 ppm | 100–5,000 ppm | How far above the target the demand would be 100%. Lower is stronger. |
| Maximum CO₂ demand | 75% | 0–100% | The most air that CO₂ can ask for. |

### Speed and night

| Setting | Default | Allowed | Effect |
|---|---:|---:|---|
| Minimum speed | 1% | 0–100% | The speed when no room needs air. 0% turns the fan off. |
| Maximum speed at night | 100% | 0–100% | The highest speed at night. 100% means no limit. Has priority over the minimum speed. |
| Night start | 22:00 | Any time | When the night limit starts. |
| Night end | 08:00 | Any time | When the night limit ends. If it equals the start, there is no night. |

## Room settings

Select the gear next to a room to change it.

| Setting | Purpose |
|---|---|
| Name | The name of the room and its device |
| Temperature sensor | Needed for cooling and for humidity |
| Cool with outside air | Ventilates above the target temperature when it is cooler outside. On by default. |
| Thermostat | Optional. Prevents cooling while it is in a heating mode. |
| Humidity sensor | Optional. Needs a temperature sensor in the same room. |
| CO₂ sensor | Optional |

A room can replace these shared settings with its own value:

- Temperature response and maximum temperature demand
- Humidity range and maximum humidity demand
- CO₂ range and maximum CO₂ demand

Leave a field empty to use the shared setting. The target temperature, humidity limits and target CO₂ are always the same for all rooms.
