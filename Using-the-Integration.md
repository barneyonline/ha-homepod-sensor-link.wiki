<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Using-the-Integration-dark.jpg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Using-the-Integration-light.jpg">
  <img alt="HomePod Sensor Link — Using the Integration" src="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Using-the-Integration-light.jpg" width="1800">
</picture>

# Using the integration

One integration entry manages one or more HomePods. Add or manage devices through Settings → Devices & services → HomePod Sensor Link → Reconfigure.

## Entities

| Entity | Purpose |
|---|---|
| Temperature | Fresh authenticated Celsius reading for a newly provisioned device |
| Humidity | Fresh authenticated relative humidity percentage for a newly provisioned device |
| Sensor access diagnostic | Current check/recovery state and completed-check timestamps |

Existing HomeKit Device temperature/humidity sensors keep their entities and history. Adoption adds monitoring. Newly provisioned sensors belong to HomePod Sensor Link.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/setup/07-four-homepods-configured-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/setup/07-four-homepods-configured-light.png">
  <img alt="One HomePod Sensor Link entry with four devices and twelve entities" src="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/setup/07-four-homepods-configured-light.png" width="1038">
</picture>

Device names and room labels in the screenshots are anonymised.

Measurements can stay constant while fresh reads continue. Use diagnostic `last_checked` to detect stalled checks and the diagnostic status to identify access failures. Owned measurements become unavailable when setup is incomplete, access is blocked or their sample becomes stale.

## Actions

| Action | Behaviour |
|---|---|
| `homepod_sensor_link.check_now` | Run a check, including enabled recovery and pending setup or reloads |
| `homepod_sensor_link.check_recovery_access` | Perform a read-only administrator audit for recovery-enabled devices |

Both actions require a Home Assistant administrator and an active integration. Normal background checks run every five minutes. Manual checks use the same recovery limits.

## Device management

Open the integration’s menu and choose **Reconfigure** to add or manage HomePods.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/setup/01-reconfigure-menu-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/setup/01-reconfigure-menu-light.png">
  <img alt="Reconfigure options for adding devices, importing a pairing export, or managing existing devices" src="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/setup/01-reconfigure-menu-light.png" width="580">
</picture>

When adding devices, review the selection and recovery policy, then complete credential verification. Home Assistant confirms the update while healthy devices keep running.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/setup/06-setup-complete-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/setup/06-setup-complete-light.png">
  <img alt="Confirmation after adding devices to an existing integration" src="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/setup/06-setup-complete-light.png" width="580">
</picture>

Recovery is on by default per selected device and requires verified administrator credentials. Monitoring-only setup discards the imported administrator secret after setup completes. Enabling recovery again requires re-importing it.

**Resume** continues pending setup using the saved controller identity. **Cancel** pauses setup for that device. Ready devices continue working independently.

Removing a device deletes its owned credentials and recovery history. Removing the integration deletes all its owned credentials/history. Accessory pairing records remain on the HomePod; native sensors/history and unrelated storage remain untouched. See [setup](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Getting-Started) and [security](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Security).
