---
title: How it works
description: How Ventilation Control turns the measurements in your rooms into one fan speed, with worked examples.
order: 3
---

Ventilation Control calculates the speed in three steps:

1. Each measurement in a room gives a demand from 0 to 100%.
2. The highest measurement decides the demand of the room.
3. The highest room decides the speed of the fan.

It recalculates whenever a sensor changes. The speed follows directly from the current readings, so there is no learning period and no delay.

The examples below use the default settings.

## Temperature

> Demand = temperature response × degrees above the target temperature

Outside air can only cool a room when it is cooler. The demand is therefore also limited to the temperature response × the number of degrees that it is cooler outside.

With a target of 21 °C and a response of 5% per degree, a room of 24 °C asks for:

| Outside | Demand | Why |
|---:|---:|---|
| 10 °C | 15% | 3 degrees above the target |
| 23 °C | 5% | Only 1 degree cooler outside |
| 26 °C | 0% | Outside air would warm the room |

The demand is also 0% while the thermostat of the room is in the mode `heat` or `heat_cool`. It is the mode that counts, not whether the heating is running. Other modes, such as `auto`, do not prevent cooling.

## Humidity

> Demand = maximum humidity demand ÷ humidity range × % outside the comfort band

The comfort band lies between the minimum and maximum humidity, 40% to 60% by default. Inside it, the demand is 0%.

Relative humidity depends on temperature, so the integration first calculates what the humidity of the outside air would be at the temperature of the room. Cold outside air is often much drier than the weather report suggests:

| Outside air | In a room of | Becomes |
|---|---:|---:|
| 5 °C and 90% | 21 °C | 32% |
| 11 °C and 70% | 22.5 °C | 34% |
| 25 °C and 70% | 22 °C | 84% |

In the first two cases, ventilating dries a humid room. In the last case it would make the room more humid, so the demand is 0%.

It also works the other way around: a room below the minimum humidity is ventilated when the outside air makes it more humid.

The closer the outside air is to the humidity of the room, the less ventilating helps, and the lower the demand can become.

### Example: a shower

A bathroom of 22.5 °C has a humidity range of 10% and a maximum humidity demand of 80%, as in the [setup guide](../setup/#3-add-the-bathroom). It is 11 °C and 70% outside.

| Humidity | Demand of this bathroom | With the default settings |
|---:|---:|---:|
| 58% | 0% | 0% |
| 62% | 16% | 5% |
| 65% | 40% | 12% |
| 70% | 80% | 25% |
| 80% | 80% | 50% |

![History of a simulated shower: humidity rises and falls, and the bathroom demand and fan speed follow](./images/shower.png)

This graph shows a simulated shower that is much shorter than a real one. The bathroom decides the speed until its demand drops below that of the living room, which then takes over again.

## CO₂

> Demand = 100 ÷ CO₂ range × ppm above the target

Outside air always lowers CO₂, so this does not depend on the weather.

| CO₂ | Demand |
|---:|---:|
| 500 ppm | 0% |
| 800 ppm | 20% |
| 1,250 ppm | 50% |
| 1,625 ppm and higher | 75% |

## Fan speed

The highest demand becomes the speed of the fan, within these limits:

- It is never lower than the **Minimum speed**.
- At night it is never higher than the **Maximum speed at night**, even if the minimum speed is higher.

A fan with fixed steps runs at the nearest step. That step can be slightly above the night limit.

## Missing readings

A missing or impossible reading only disables the measurement that needs it. Without outside air, for example, CO₂ keeps working. If no room has a usable reading, the fan is left at its current speed.

## When you change the fan yourself

Your speed holds until the demand of any room changes, or until the night starts or ends. To keep your own speed for longer, turn off [**Automatic control**](../entities/#automatic-control).
