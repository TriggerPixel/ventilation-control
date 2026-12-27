---
title: Troubleshooting
description: Solutions for form errors, a fan that does not follow, unknown demands, and how to report a problem.
order: 7
---

## The form shows an error

![The form for a new ventilation system with an error above the outside air section](./images/form-error.png)

| Message | Solution |
|---|---|
| This entity does not exist right now. | Check that the device of the fan is connected and its integration has started. |
| The speed of this entity cannot be adjusted. | Choose a light that can be dimmed, a fan with adjustable speed, or a number. |
| Choose a weather entity or an outside temperature sensor. | Fill in at least one of the two under **Outside air**. |
| Enter a name. | Give the room a name. |
| Humidity can only be used together with a temperature sensor. | Add a temperature sensor to the room, or remove the humidity sensor. |
| Choose at least a humidity sensor, a CO₂ sensor, or a temperature sensor with cooling on. | A temperature sensor alone does nothing when **Cool with outside air** is off. |
| This fan is already controlled by another ventilation system. | Add your rooms to the existing system instead. |

## The fan does not follow the target speed

- Check that **Automatic control** is on.
- Check that the fan is available in Home Assistant, and that you can change its speed there yourself.
- If the fan was just changed by hand or by another automation, that speed holds until the demand changes.
- A fan with fixed steps runs at the step nearest to the target speed.

If a command to the fan fails, Ventilation Control writes a warning to the log and tries again at the next update.

## The fan does not run faster at night

This is what **Maximum speed at night** does. The demand of a room can then be higher than the target speed.

## A demand is unknown

None of the measurements in the room can be used. Check that the sensors have a value. Temperature and humidity also need the outside air, so check the weather entity or the outside sensors too. Humidity needs an outside humidity as well as an outside temperature.

## A room is warm but does not ask for air

- It has to be cooler outside than in the room.
- The thermostat of the room must not be in the mode `heat` or `heat_cool`, even if the heating is not running.
- **Cool with outside air** has to be on.

## A room is humid but does not ask for air

On warm, humid days, outside air can make the room even more humid. The integration then does not ventilate for humidity. [How it works](../how-it-works/#humidity) shows how this is calculated.

## Report a problem

1. On the integration page, open the menu (⋮) next to **Ventilation Control** and select **Download diagnostics**.
2. Create an issue on [GitHub](https://github.com/TriggerPixel/ventilation-control/issues), describe what you expected and what happened, and attach the file.

![The menu of the integration with the option Download diagnostics](./images/diagnostics.png)

> **Caution:** The file contains your settings, current readings, and the names of your rooms and entities. Issues on GitHub are public, so check the file before you attach it.
