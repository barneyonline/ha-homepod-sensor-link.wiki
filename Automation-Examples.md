<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Automation-Examples-dark.jpg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Automation-Examples-light.jpg">
  <img alt="HomePod Sensor Link — Automation Examples" src="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Automation-Examples-light.jpg" width="1800">
</picture>

# Automation examples

Choose the entities you want to monitor in Home Assistant’s automation editor.

## Alert when checks stop

Use the [built-in monitoring alert](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Using-the-Integration#monitoring-alerts) for stalled sensor checks.

## Alert when a measurement is unavailable

In the automation editor, add a state trigger, select a temperature or humidity entity, set the destination state to `unavailable`, and set a duration of fifteen minutes. Add your preferred notification action. Use a separate recovery notification if you want to be told when a numeric state returns.

This automation can report access failures or stale measurements even while sensor checks are completing.
