<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Known-Limitations-dark.jpg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Known-Limitations-light.jpg">
  <img alt="HomePod Sensor Link — Known Limitations" src="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Known-Limitations-light.jpg" width="1800">
</picture>

# Known limitations

- HomePod Sensor Link needs a reachable HomeKit service with readable temperature and humidity sensors. Apple added these readings to the original HomePod mini and HomePod (2nd generation) in software 16.3. [Apple’s HomePod software notes](https://support.apple.com/en-us/108045)
- HomePod mini 2 has temperature and humidity sensors. Compatibility with HomePod Sensor Link is unverified. [Apple’s HomePod mini 2 specifications](https://support.apple.com/en-us/149360)
- Each new sensor connection requires independently obtained administrator credentials and the HomePod’s accessory identity, even with recovery off.
- Resuming setup or re-importing credentials for an existing device uses its original pinned identities and keys. See [device management](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Using-the-Integration#device-management).
