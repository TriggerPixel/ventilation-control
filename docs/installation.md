---
title: Installation
description: Install Ventilation Control from the Home Assistant Marketplace or by hand, or upgrade from Smart Ventilation.
order: 1
---

Ventilation Control requires Home Assistant 2026.9 or newer.

## From the Marketplace

The Marketplace is available in Home Assistant 2026.11 and newer. Adding an integration from a link needs a GitHub account. Home Assistant asks you to connect it if you have not done so yet.

1. Go to **Settings → Marketplace** and select **Add from link**.
2. Enter this address and select **Add**:

   ```text
   https://github.com/TriggerPixel/ventilation-control
   ```

3. Install Ventilation Control.
4. Restart Home Assistant.

![The Add from a GitHub link dialog with the address of Ventilation Control](./images/marketplace.png)

## By hand

Use this method on versions before 2026.11, or if you do not want to connect a GitHub account.

1. Download the files from [GitHub](https://github.com/TriggerPixel/ventilation-control).
2. Copy the folder `custom_components/ventilation_control` to the `custom_components` folder in your Home Assistant configuration folder. Create that folder if it does not exist.
3. Restart Home Assistant.

Next, [set up your fan and rooms](../setup/).

## Upgrading from Smart Ventilation

This integration used to be called Smart Ventilation (`smart_ventilation`). Home Assistant cannot move a setup to a new name, so you have to set it up again.

1. Write down your fan, rooms and settings.
2. Under **Settings → Devices & services**, delete the Smart Ventilation integration.
3. Uninstall it from the Marketplace, or remove the folder `custom_components/smart_ventilation`.
4. Install Ventilation Control as described above and restart Home Assistant.
5. [Set it up](../setup/) with the values you wrote down.
6. Update the entity IDs in your dashboards and automations.
