<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Known-Limitations-dark.jpg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Known-Limitations-light.jpg">
  <img alt="HomePod Sensor Link — Known Limitations" src="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Known-Limitations-light.jpg" width="1800">
</picture>

# Known limitations

- Temperature/humidity sensors require HomePod mini or HomePod (2nd generation), software 16.3+.
- Required HomeKit records may be missing from an export or unavailable as usable text. The integration accepts credentials you provide; it does not extract them.
- Native HomeKit Device has no supported prepared-credential import in the tested HA versions. Existing native entries are adopted untouched; new measurements are owned by this integration.
- A dedicated User pairing reduces administrator authority but is not an accessory-enforced temperature-only capability.
- Local administrator HTTP import is allowed without an extra acknowledgement. HTTP does not encrypt credentials in transit. Existing HTTPS verification is never weakened.
- Only selected HomePods with verified pins and a readable unambiguous temperature/humidity layout can complete setup. A model name, discovery record or setup code is insufficient.
- One config entry manages multiple devices. Keys/identity pins cannot be silently rotated or replaced by Resume/re-import.
- Removal deletes local owned credentials and recovery history, but does not revoke on-device pairing records or erase backups/exports. No legacy transition or storage migration is provided.

See [credential extraction](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Credential-Extraction), [setup](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Getting-Started) and [security](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Security) for practical guidance.
