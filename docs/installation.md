---
title: Installation
description: Install Ventilation Control from the Home Assistant Marketplace or by hand.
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
