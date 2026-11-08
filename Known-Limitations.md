<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Known-Limitations-dark.jpg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Known-Limitations-light.jpg">
  <img alt="HomePod Sensor Link — Known Limitations" src="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Known-Limitations-light.jpg" width="1800">
</picture>

# Known limitations

- Temperature/humidity sensors require HomePod mini or HomePod (2nd generation), software 16.3+.
- Required HomeKit records may be missing from an export or unavailable as usable text. The HA integration accepts credentials you provide; the optional macOS extraction wizard is a separate user-run tool.
- The macOS wizard requires an Apple silicon Mac, Python 3.9+, Xcode or its Command Line Tools and a valid Apple Development certificate. Compilation and synthetic conversion/cleanup are tested; real signing, extraction and HomePod authentication remain unverified. SIP/AMFI changes and restarts are manual.
- Native HomeKit Device has no supported prepared-credential import in the tested HA versions. Existing native entries are adopted untouched; new measurements are owned by this integration.
- A dedicated User pairing reduces administrator authority but is not an accessory-enforced temperature-only capability.
- HTTP import sends credentials without encryption; use HTTPS to protect them in transit.
- Setup requires verified credentials and a readable temperature/humidity sensor layout.
- Resume and re-import require the original controller identity and keys.
- Removal deletes local owned credentials and recovery history, but does not revoke on-device pairing records or erase backups/exports.

See [credential extraction](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Credential-Extraction), [setup](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Getting-Started) and [security](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Security) for practical guidance.
