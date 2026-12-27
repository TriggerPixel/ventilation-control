---
title: Setup guide
description: Add your ventilation unit, a living room and a bathroom, and limit the speed at night.
order: 2
---

This guide sets up a ventilation unit with a living room and a bathroom. [Install the integration](../installation/) first.

> **Caution:** If another automation already controls the ventilation unit, turn it off before you start. Otherwise the two keep changing each other's speed.

## 1. Add the ventilation system

1. Go to **Settings → Devices & services** and select **Add integration**.
2. Choose **Ventilation Control**.
3. Under **Fan**, select the entity that sets the speed of your ventilation unit.
4. Under **Outside air**, select a weather entity, your own sensors, or both. A sensor replaces the value of the weather entity.
5. Select **Submit**.

![The form for a new ventilation system, with a fan and a weather entity selected](./images/setup.png)

The fan does not change yet, because there are no rooms to base a speed on.

## 2. Add the living room

On the integration page, select **Add room**. Fill in the sensors that the room has and leave the rest empty.

![The top of the room form, with a temperature sensor, cooling switched on and a thermostat](./images/room-temperature.png)

- **Temperature sensor** is needed for cooling. It is also needed for humidity, because humidity can only be compared with outside air at the same temperature.
- **Cool with outside air** ventilates when the room is warmer than the target temperature and it is cooler outside. Turn it off in rooms that are supposed to be warm.
- **Thermostat** prevents cooling while the thermostat is in a heating mode.

Further down the form are the humidity and CO₂ sensors:

![The rest of the room form, with a humidity sensor and a CO₂ sensor](./images/room-air.png)

The response, range and maximum fields are optional. A field that you leave empty follows the shared settings.

The fan starts following the room as soon as you submit the form. Repeat this step for your other rooms.

## 3. Add the bathroom

A shower needs more air, and faster. Add the bathroom with these differences:

1. Turn off **Cool with outside air**.
2. Under **Humidity**, set **Humidity range** to 10%.
3. Set **Maximum humidity demand** to 80%.

![The humidity section of the bathroom, with a range of 10% and a maximum demand of 80%](./images/bathroom.png)

With these values, the bathroom asks for 80% speed at 70% humidity. With the default settings that would be 25%.

## 4. Limit the speed at night

1. On the integration page, select the gear next to **Ventilation Control**.
2. Under **Speed and night**, set **Maximum speed at night**, for example to 40%.
3. Change **Night start** and **Night end** if 22:00 to 08:00 does not suit you.
4. Select **Submit**.

![The Speed and night settings with a maximum of 40% between 22:00 and 08:00](./images/settings-night.png)

## 5. Check the result

Open the **Ventilation demand** of a room to see how much air it asks for. To see which measurement causes it, open the menu (⋮) and select **Details**.

![Details of the living room demand: CO₂ asks for 32%, temperature for 12% and humidity for 0%](./images/demand.png)

Here, CO₂ asks for the most air, so the living room asks for 32%.

Look at these values for a few days before you change settings. [Tuning](../tuning/) explains what to change when the fan does too much or too little.

## Changing the setup later

- **Fan or outside air:** open the menu (⋮) next to **Ventilation Control** and select **Reconfigure**.
- **Room:** select the gear next to the room.
- **Shared settings:** select the gear next to **Ventilation Control**.
