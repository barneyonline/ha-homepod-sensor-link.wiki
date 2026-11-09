<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Known-Limitations-dark.jpg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Known-Limitations-light.jpg">
  <img alt="HomePod Sensor Link — Known Limitations" src="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Known-Limitations-light.jpg" width="1800">
</picture>

# Known limitations

- Temperature/humidity sensors require HomePod mini or HomePod (2nd generation), software 16.3+.
- An export may omit required HomeKit records or contain incomplete key values. The HA integration imports credentials you provide; it does not extract backups or keychains. See the [credential extraction methods](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Credential-Extraction) for macOS and Windows.
- Native irestore JSON import is implemented on `main` but is not part of the published v0.2.0 release as of 9 November 2026. Its 2 MiB input allowance applies only to builds containing that feature; other accepted CSV/JSON formats retain a 128 KiB limit. See [credential import troubleshooting](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Troubleshooting-and-Support#credential-import-is-refused).
- The macOS wizard requires an Apple silicon Mac, Python 3.9+, Xcode or its Command Line Tools and a valid Apple Development certificate. Compilation and synthetic conversion/cleanup are tested; real signing, extraction and HomePod authentication remain unverified. SIP/AMFI changes and restarts are manual.
- Existing native HomeKit Device entries are adopted without replacing their entities or history. Newly provisioned measurements are owned by this integration.
- A dedicated User pairing reduces administrator authority but is not an accessory-enforced temperature-only capability.
- HTTP import sends credentials without encryption; use HTTPS to protect them in transit.
- New sensor access and automatic recovery require verified controller credentials and a readable temperature/humidity sensor layout. Existing native sensors can be adopted with recovery disabled without importing administrator credentials.
- Resume and re-import require the original controller identity and keys.
- Removal deletes local owned credentials and recovery history, but does not revoke on-device pairing records or erase backups/exports.

See [credential extraction](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Credential-Extraction), [setup](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Getting-Started) and [security](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Security) for practical guidance.
