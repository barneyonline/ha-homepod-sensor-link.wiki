<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Troubleshooting-and-Support-dark.jpg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Troubleshooting-and-Support-light.jpg">
  <img alt="HomePod Sensor Link — Troubleshooting and Support" src="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Troubleshooting-and-Support-light.jpg" width="1800">
</picture>

# Troubleshooting and support

## Discovery shows no devices

Check that HA and the HomePods are reachable on the local network and that your network allows HAP/mDNS traffic between them. Existing enabled native HomeKit entries also appear during setup.

## Some HomePods appear only in AirPlay discovery

AirPlay (`_airplay._tcp`) and the HomeKit sensor service (`_hap._tcp`) advertise separately. Seeing a speaker in AirPlay does not supply its HAP endpoint. If HAP multicast browsing is incomplete, use **Reconfigure → Import pairing export to find missing devices** with an authorised aiohomekit dictionary containing address hints. The integration sends bounded directed HAP DNS-SD queries through temporary unicast UDP reply sockets, reads current ports from fresh replies, and returns to device selection before pairing. Check local connectivity if those queries also fail; exported ports may be stale.

## Credential import is refused

Use an HA administrator session on the local network. Credential forms are tied to the administrator who started the setup flow. Start a new flow if that administrator changes. Trusted proxies must preserve the real client address.

Check the [credential extraction guide](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Credential-Extraction) for the required controller and accessory fields. Use selected HAP rows or the documented JSON format, within the 128 KiB export limit. Check for missing keys, mismatched key pairs or conflicting records. A HomeKit setup code cannot replace controller credentials.

## Setup is pending after restart

Select **Reconfigure → Manage existing devices → Resume** to continue setup with the saved controller identity. **Cancel** keeps setup paused. Ready devices continue independently.

## Recovery is waiting or blocked

| Condition | Meaning and next step |
|---|---|
| Network/discovery failure | Restore connectivity; these failures never authorise a pairing change |
| Startup grace or insufficient confirmed failures | Allow the normal five-minute checks to collect evidence |
| Hourly/daily attempt limit | Wait for the rolling window; repeated manual checks do not bypass it |
| Accepted pairing, publication/reload pending | Check measurement availability; persisted reload retries are bounded |
| Identity/key/permission mismatch | Investigate the exact device and imported identity; Resume cannot replace the pin |
| Competing recovery engine | Remove/disable the conflicting helper using its own supported process before using this one |

Removing and re-adding the integration deletes saved credentials and recovery history, requiring setup again. Wait for the recovery window instead.

## Readings are missing or unchanged

An unchanged numeric value can still be a fresh reading. Inspect completed check timestamps and diagnostic status. For adopted sensors, check the native HomeKit Device entry’s status too.

## Reporting a problem

Record the integration version, HA version, HomePod model/software, whether sensors are native or integration-owned, recovery policy, controlled status/error category and steps to reproduce. Curated integration diagnostics use anonymous device ordinals, but review any attachment yourself before sharing.

Never attach keys, import files, backups, complete HA storage, addresses, controller/device IDs, household names, raw exceptions or unreviewed logs. For security concerns, follow the [security reporting guidance](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Security).
