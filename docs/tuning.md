---
title: Tuning
description: What to change when the ventilation is too loud, too weak or never becomes quiet.
order: 6
---

The default settings are a careful starting point. Use them for a few days before you change anything.

## Find the cause first

1. Look at the attribute `deciding_room` of the **Target speed**. That room decides the speed.
2. Look at the attributes of the **Ventilation demand** of that room. The highest one is the measurement to adjust.

You find attributes by opening the entity, then the menu (⋮) and **Details**.

## What to change

| If… | Then… |
|---|---|
| The fan is often louder than you like | Lower the maximum demand of the measurement that causes it |
| The fan is too loud at night | Lower **Maximum speed at night** |
| The fan never becomes quiet | Raise **Target CO₂**, because outside air is already above 400 ppm |
| CO₂ stays too high | Lower the **CO₂ range** |
| The bathroom stays damp after a shower | Lower the **Humidity range** of the bathroom, or raise its **Maximum humidity demand** |
| A room reacts too strongly to heat | Lower its **Temperature response** |
| A room should be warm | Turn off **Cool with outside air** for that room |
| Only one room is different | Change the response, range or maximum of that room, and leave the shared settings alone |

Change one setting at a time and look at the result for a day or two.

## Range and maximum

These two are easy to confuse:

- The **range** decides how quickly the demand rises. A lower range is stronger.
- The **maximum** decides where the demand stops.

For example, at 1,000 ppm the default CO₂ range of 1,500 ppm gives a demand of 33%. With a range of 1,000 ppm it becomes 50%. In both cases, CO₂ never asks for more than the maximum of 75%.

For humidity, the two are linked: the maximum demand is reached at the end of the range. Raising the **Maximum humidity demand** therefore also makes the response stronger.

[Settings](../settings/) lists all defaults and allowed values.
