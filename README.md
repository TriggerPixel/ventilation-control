# Ventilation Control

**Make your mechanical ventilation smart by reading every room.**

Mechanical ventilation in most homes is dumb. At best it follows one sensor, usually in the living room, so it does not notice a stuffy bedroom or a steamy bathroom.

You probably already have better information in Home Assistant. This integration uses the temperature, humidity and CO₂ sensors in **all** your rooms. Each room asks for the air it needs, and the ventilation unit follows the room that needs it most.

- Ventilates only when it helps: outside air has to be cooler to cool a room, and has to be drier (at indoor temperature) to dry it.
- Does not cool a room while its thermostat is heating.
- Works with a dimmable `light`, a `fan` with adjustable speed, or a `number`.
- Limits the speed at night.
- Set up entirely in the UI. Runs locally, in English and Dutch.

![The integration page with two rooms](docs/images/overview.png)

## Installation

Requires Home Assistant 2026.9 or newer.

**Marketplace** (Home Assistant 2026.11 and newer): go to **Settings → Marketplace → Add from link**, enter `https://github.com/TriggerPixel/ventilation-control`, install it and restart Home Assistant. This needs a GitHub account.

**Manually**, also on older versions: copy `custom_components/ventilation_control` to the `custom_components` folder in your configuration folder and restart Home Assistant.

### Upgrading from Smart Ventilation

This integration used to be called Smart Ventilation (`smart_ventilation`). Home Assistant cannot move a setup to a new name, so you have to set it up again:

1. Write down your fan, rooms and settings.
2. Under **Settings → Devices & services**, delete the Smart Ventilation integration.
3. Uninstall it from the Marketplace, or remove the `custom_components/smart_ventilation` folder.
4. Install Ventilation Control as described above and restart Home Assistant.
5. Follow the [setup guide](https://triggerpixel.com/integrations/ventilation-control/setup/), and update the entity IDs in your dashboards and automations.

## Documentation

The [documentation](https://triggerpixel.com/integrations/ventilation-control/) covers:

- [Setup guide](https://triggerpixel.com/integrations/ventilation-control/setup/): add your fan and rooms, step by step
- [How it works](https://triggerpixel.com/integrations/ventilation-control/how-it-works/): how the speed is calculated, with examples
- [Settings](https://triggerpixel.com/integrations/ventilation-control/settings/) and [entities](https://triggerpixel.com/integrations/ventilation-control/entities/)
- [Tuning](https://triggerpixel.com/integrations/ventilation-control/tuning/) and [troubleshooting](https://triggerpixel.com/integrations/ventilation-control/troubleshooting/)

## Development

```bash
pip install -r requirements-test.txt -c https://raw.githubusercontent.com/home-assistant/core/2026.10.4/homeassistant/package_constraints.txt
pytest
ruff check . && ruff format --check .
```

The formulas are in [`control.py`](custom_components/ventilation_control/control.py), which does not depend on Home Assistant.

The pages in [`docs`](docs) are included in our website, in the `order` of their front matter. A push to `main` that changes them rebuilds the website. Links between them follow the addresses on that website, so they do not work on GitHub.
