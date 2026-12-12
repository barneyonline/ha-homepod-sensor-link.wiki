<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Using-the-Integration-dark.jpg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Using-the-Integration-light.jpg">
  <img alt="HomePod Sensor Link — Using the Integration" src="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Using-the-Integration-light.jpg" width="1800">
</picture>

# Using the integration

One integration entry manages one or more HomePods. At startup, the integration becomes ready after the first authenticated reading and checks the remaining HomePods in the background. If all HomePods are unreachable, Home Assistant retries setup automatically.

## Entities

| Entity | Purpose |
|---|---|
| Temperature | Authenticated temperature reading in Celsius |
| Humidity | Authenticated relative humidity reading as a percentage |
| Sensor access diagnostic | Current check/recovery state and completed-check timestamps |

<img alt="One HomePod Sensor Link entry with four devices and twelve entities" src="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/setup/07-four-homepods-configured-light.png" width="1038">

Measurements can stay constant while fresh reads continue. In the **Sensor access** diagnostic, `last_completed` shows when the last check finished and `last_checked` shows when the latest attempt started. Use the diagnostic status to identify access failures. Measurements are unavailable until the pairing is verified and a fresh sample arrives. They also become unavailable when the device is paused or blocked, or the sample is more than ten minutes old.

## Monitoring alerts

After fifteen minutes without a completed check, the integration raises a **HomePod Sensor Link monitoring has stalled** Repairs issue and a persistent notification. A completed check clears the alert for that device, even if sensor access failed. Monitoring works with pairing recovery disabled. Paused or blocked devices and devices awaiting credentials are excluded. See [automation examples](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Automation-Examples#alert-when-a-measurement-is-unavailable) for optional unavailable-measurement alerts.

## Device names and areas

Open **Settings → Devices & services → HomePod Sensor Link** and select the pencil icon beside a device. Enter a name or choose an area, then select **Update**. The integration uses the AirPlay name when it can confirm a unique match. For devices still named `HomePodSensor`, the integration retries AirPlay name discovery every five minutes. A name you set in Home Assistant takes precedence.

<img alt="Device editor for changing a HomePod name and assigning an area" src="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/setup/10-device-name-area-light.png" width="580">

## Actions

| Action | Behaviour |
|---|---|
| `homepod_sensor_link.check_now` | Run a check, including enabled recovery and pending setup or owned sensor publication |
| `homepod_sensor_link.check_recovery_access` | Perform a read-only administrator audit for recovery-enabled devices |

Both actions require a Home Assistant administrator and an active integration. Normal background checks run every five minutes. Manual checks use the same recovery limits.

## Device management

Open **Settings → Devices & services → HomePod Sensor Link → Reconfigure** to add or manage HomePods. Under **Manage existing devices**, choose a HomePod first, then choose its action. Review the confirmation before submitting; removal also requires a confirmation checkbox. The recovery action shown matches the device's current setting.

<img alt="Reconfigure options for adding devices, importing a pairing export, or managing existing devices" src="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/setup/01-reconfigure-menu-light.png" width="580">

To add HomePods, follow the [guided setup](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Getting-Started#guided-flow).

<img alt="Confirmation after adding devices to an existing integration" src="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/setup/06-setup-complete-light.png" width="580">

Changing the recovery setting may require a fresh credential import. See [pairing and credential lifetime](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Security#pairing-and-credential-lifetime).

Previously adopted devices need a separate connection through **Reconfigure → Create separate connections for previously adopted devices**, using independently obtained administrator credentials and accessory identity. This creates new sensor entities with recovery off; update dashboards or automations if needed. Existing dedicated connections retain their entities, history and settings. Native HomeKit entries and history remain untouched.

**Resume setup** continues pending setup using the saved controller identity. **Cancel setup** pauses setup for that device. Paused devices stay paused during reauthentication and automatic recovery. **Resume setup** and automatic recovery share the same pairing attempt limits. Ready devices continue working independently.

See [what removal deletes](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Security#removal-and-data) before removing a device or the integration.
