<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Security-dark.jpg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Security-light.jpg">
  <img alt="HomePod Sensor Link — Security" src="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Security-light.jpg" width="1800">
</picture>

# Security and private data

Controller administrator identities can authorise pairing changes. HomePod Sensor Link defaults recovery **on**, per device, and retains the verified administrator credential while that feature needs it.

- Import selected HAP records through the local administrator page. Use HTTPS to encrypt credentials in transit. If HA is behind a proxy, configure it to preserve the real client address so local-access checks work correctly.
- Raw exports and parsed credentials stay in the administrator-owned flow’s memory until consumed or cleared on flow removal. Standard HA forms accept pasted exports or manual credentials; the manual private-key field is masked.
- Credentials and recovery state are stored in `.storage/homepod_sensor_link/data.json`, with directory permissions 0700 and file permissions 0600. Writes are atomic. Identity, key or permission mismatches block pairing changes.
- New devices receive User controller permissions. This is not an accessory-enforced “temperature-only” capability. Adopted native controllers retain their existing permissions. Administrator credentials are used for provisioning and recovery.
- Recovery restores the missing saved HA pairing and preserves existing pairings. It requires confirmed authentication failures and verifies fresh sensor reports afterward. Repair limits and blocked states persist across restarts.
- Removing a device deletes its owned credentials and recovery history. Removing the integration deletes all owned credentials, pending imports and history. On-device pairings, native sensors and external backups/exports remain. Delete unnecessary export copies separately.
- Disable other recovery engines before using HomePod Sensor Link.
- Review diagnostics before sharing. Keep keys, exports, backups and HA storage private. The integration’s diagnostics use anonymous device numbers and controlled status/error categories.

The optional [macOS KeychainKit procedure](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Credential-Extraction#macos-extract-directly-with-keychainkit) temporarily disables SIP/AMFI. Build the tool before changing protections, keep its output private, and restore SIP and the original boot arguments immediately after extraction, including after a failure.

Use GitHub issues for general support. For security concerns, request a private reporting channel before sharing details. Never post vulnerability details, credentials or complete HA storage/diagnostics in public issues.
