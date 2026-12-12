<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Security-dark.jpg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Security-light.jpg">
  <img alt="HomePod Sensor Link — Security" src="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Security-light.jpg" width="1800">
</picture>

# Security and private data

## Import and transport

- Import independently obtained controller credentials and accessory identity from a local Home Assistant administrator session. Use HTTPS to encrypt credentials in transit. A reverse proxy must preserve the client address for Home Assistant’s local-access check.
- Use selected HAP records or a [locally reduced irestore export](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Troubleshooting-and-Support#reduce-an-irestore-export) to limit the data you paste. Pasted text is visible during editing. The manual private-key field is masked.
- Raw exports are processed in memory. The flow keeps only the normalized HAP records it needs and clears them when consumed or discarded. Keep the source export private and follow the [cleanup steps](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Getting-Started#clean-up-after-successful-setup) after setup.

## Pairing and credential lifetime

- Administrator credentials can authorise pairing changes. The integration uses the credentials you supply and its own regular User controller for sensor access, separate from native HomeKit connections. User permissions can authorise more than temperature and humidity reads.
- Verified administrator credentials are kept while setup is incomplete or recovery is enabled. After monitoring-only setup completes, the integration deletes its saved administrator credential. Enabling recovery again requires importing it.
- Recovery restores the integration’s missing pinned controller pairing after confirmed authentication failures and verifies fresh sensor readings. Identity, key or permission mismatches block pairing changes. The [architecture notes](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Architecture#recovery-and-lifecycle) describe the checks and repair limits.

## Removal and data

The integration stores credentials and recovery state in `.storage/homepod_sensor_link/data.json` with owner-only permissions. Removing a device deletes its stored credentials and recovery history. Removing the integration also clears its pending imports and private storage. On-device pairing revocation, removal of native HomeKit entries and deletion of external export copies are separate actions.

## Combining credential exports

Only combine authorised exports from the same Apple Home. The tool runs locally and leaves both originals unchanged.

Keep all exports private. After successful setup, delete both original exports and the combined file or move them to secure encrypted storage. Never share keychain exports or credentials.

## Extraction and support

The [direct macOS extraction procedure](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Credential-Extraction#option-3-direct-extraction-wizard-macos) requires temporary changes to system protections. Follow its restoration steps immediately after extraction, including after a failure.

Review diagnostic attachments before sharing them. Keep keys, exports, backups and Home Assistant storage private. Use [Troubleshooting and Support](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Troubleshooting-and-Support#reporting-a-problem) for general reporting. For security concerns, request a private reporting channel before sharing details. [Repository security policy](https://github.com/barneyonline/ha-homepod-sensor-link/blob/main/SECURITY.md)
