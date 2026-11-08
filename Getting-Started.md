<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Getting-Started-dark.jpg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Getting-Started-light.jpg">
  <img alt="HomePod Sensor Link — Getting Started" src="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Getting-Started-light.jpg" width="1800">
</picture>

# Setup and device management

## Before starting

You need a HomePod mini or HomePod (2nd generation) running software 16.3 or newer, with Home Assistant able to reach it on your local network.

Have your controller credentials ready before starting. Follow the [credential extraction guide](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Credential-Extraction) to prepare the fields or selected export needed during setup.

## Installation

The integration requires **Home Assistant 2026.10.0+**. Use built-in Marketplace on **2026.11+**, or HACS on **2026.10**.

### Home Assistant Marketplace — HA 2026.11+

[![Open HomePod Sensor Link in Home Assistant Marketplace](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=barneyonline&repository=ha-homepod-sensor-link&category=integration)

1. Select the button above. Alternatively, open **Settings → Marketplace → Add from link**, enter `https://github.com/barneyonline/ha-homepod-sensor-link`, then select **Add**.
2. Connect GitHub if prompted. If Marketplace asks for the repository type, choose **Integration** and select **Add** again.
3. Open **HomePod Sensor Link**, select **Install**, review the offered version and confirm.
4. Follow any restart prompt. Continue the integration setup prompt, or open **Settings → Devices & services → Add integration → HomePod Sensor Link**.
5. Follow **Guided flow** below to select devices and import credentials.

### HACS — HA 2026.10

1. With HACS installed, [open HomePod Sensor Link in HACS](https://my.home-assistant.io/redirect/hacs_repository/?owner=barneyonline&repository=ha-homepod-sensor-link&category=integration). Add the custom repository as **Integration** when prompted.
2. Open the repository, download the offered version and restart Home Assistant.
3. Open **Settings → Devices & services → Add integration → HomePod Sensor Link**, then follow **Guided flow** below.

The older HACS repository link opens Marketplace on HA 2026.11+. Do not install a second copy alongside the Marketplace version.

## Guided flow

1. Open **Settings → Devices & services → Add integration → HomePod Sensor Link**. The integration discovers available HomePods and existing native HomeKit entries.
2. Select one or more HomePods. Recovery is **on by default** for each device; clear it for devices you want to monitor without recovery.
3. From a local HA administrator session, open the credential-import link in another tab. Use HTTPS to protect credentials in transit; HTTP does not encrypt them.
4. Upload your selected HAP CSV or JSON export, or enter the controller and accessory fields manually. Return to setup and select **Continue**. Import links expire after ten minutes; open a new link if needed.
5. Wait for each device’s setup result. New devices receive a dedicated sensor connection while existing native sensor entries keep their entities and history.
6. Check that temperature and humidity readings appear for each device. Devices still awaiting credentials or setup can be completed separately; see [troubleshooting](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Troubleshooting-and-Support).

After an interrupted setup or restart, open **Reconfigure → Manage existing devices → Resume** for the pending device. **Cancel** pauses its setup. Ready devices continue working independently.

## Accepted credential formats

Typed JSON:

```json
{
  "controllers": [
    {"iOSPairingId": "exported-controller-id", "iOSDeviceLTSK": "exported-32-byte-seed-as-hex"}
  ],
  "accessories": [
    {"AccessoryPairingID": "exact-exported-accessory-id", "AccessoryLTPK": "exported-32-byte-public-key-as-hex"}
  ]
}
```

The text placeholders are deliberately not usable credentials. An optional controller `iOSDeviceLTPK` is checked against the derived public key. A single JSON record containing these four fields and optional controller public key is also supported.

The selected CSV format requires `Account`, `Password`, `App / Group` columns. Every row must belong to `com.apple.hap.pairing`. Printable 128-hex-character identity payloads contain public key followed by private seed; 64-character accessory payloads are public pins. Conflicting duplicates, wrong public/private pairs, unrelated password rows, binary placeholders and oversized exports are rejected without echoing values. Upload cap: 128 KiB; up to 64 controller and accessory records. Keep exports minimal.

The exact exported accessory identifier spelling is retained for Pair Verify, whose comparison is case-sensitive. Normalised IDs are used only for discovery/deduplication. Native-entry pins are read from HA’s existing public config-entry interface; native private keys are never copied to a new entity or altered.

## Recovery, freshness and credentials

Recovery is on by default but cannot act without a verified, separately trusted administrator credential. It preserves the existing five-minute fresh checks, three confirmed failures spanning ten minutes, ten-minute startup grace, one repair per hour and three per rolling day. Network, discovery and cleanup-only failures never authorise repair. Pending native reloads persist and retry at most three times per rolling hour without re-adding an accepted pairing.

New controllers have User permission; adopted native controllers retain their pinned permission. Recovery restores exactly the pinned HA row and permission. Identity/key/permission mismatches fail closed.

For new entities, values become unavailable when their verified sample is stale or setup is not ready; native adoption also requires recent numeric reports. Recovery success requires actual reports after reload/publication. An unchanged temperature still has a heartbeat; the optional `blueprints/automation/homepod_sensor_link/heartbeat-watchdog.yaml` blueprint lets you select diagnostic entities.

The imported administrator identity is retained while setup is incomplete or recovery is enabled. After completed monitoring-only setup it is removed from the private record; the dedicated HA private key remains for reads. Enabling recovery again requires re-import and verification against the retained public administrator pin.

## Reconfigure and removal

One integration entry manages all devices. Reconfigure offers Add/import and Manage actions: Resume, Cancel, enable/disable recovery, and Remove. Explicitly prepared additions appear without reloading healthy devices. Device removal stops its work, deletes its credentials and recovery state, and leaves other devices intact. A registry row referenced by a foreign entity is retained to preserve that link. Integration removal automatically deletes all owned credentials, journals and recovery history, including when setup failed. Unload/reload preserves data.

Confirmed administrator rejection can start HA’s reauthentication flow. Continue from a local administrator session and re-import the existing pinned identity. Reauthentication cannot rotate pins, reset limits or claim success for an unmatched/blocked device. Repairs explain actionable credential, sensor-access, competing-engine or check failures; ordinary unload preserves those issues.

Removal leaves on-device pairings, native HomeKit entries and their measurement history intact. Delete any external backup or export copies separately when no longer needed. Deleting and re-adding the integration starts fresh repair counters and cooldown history; ordinary restarts preserve them.
