<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Getting-Started-dark.jpg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Getting-Started-light.jpg">
  <img alt="HomePod Sensor Link — Getting Started" src="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Getting-Started-light.jpg" width="1800">
</picture>

# Setup and device management

## Before starting

You need a HomePod mini or HomePod (2nd generation) running software 16.3 or newer, with Home Assistant able to reach it on your local network.

Have your controller credentials ready before starting. Follow the [credential extraction guide](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Credential-Extraction) to prepare the fields or selected export needed during setup.

On an Apple silicon Mac, the [guided extraction wizard](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Credential-Extraction#macos-guided-extraction-wizard) builds our bundled helper and creates the selected JSON automatically. Choose records by menu number without copying individual keys. Security changes and restarts remain manual; real signing and extraction are still experimental.

## Installation

The integration requires **Home Assistant 2026.11.0+** and installs through the built-in Marketplace.

### Home Assistant Marketplace — HA 2026.11+

[![Open HomePod Sensor Link in Home Assistant Marketplace](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=barneyonline&repository=ha-homepod-sensor-link&category=integration)

1. Select the button above. Alternatively, open **Settings → Marketplace → Add from link**, enter `https://github.com/barneyonline/ha-homepod-sensor-link`, then select **Add**.
2. Connect GitHub if prompted. If Marketplace asks for the repository type, choose **Integration** and select **Add** again.
3. Open **HomePod Sensor Link**, select **Install**, review the offered version and confirm.
4. Follow any restart prompt. Continue the integration setup prompt, or open **Settings → Devices & services → Add integration → HomePod Sensor Link**.
5. Follow **Guided flow** below to select devices and import credentials.

## Guided flow

Device names in the screenshots are anonymised.

1. Open **Settings → Devices & services → Add integration → HomePod Sensor Link**. The integration discovers available HomePods and existing native HomeKit entries.
2. Select one or more HomePods.

   <img alt="Select the HomePods to add" src="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/setup/04-select-homepods-light.png" width="580">

   Recovery is **on by default** for each device; clear it for devices you want to monitor without recovery.

   <img alt="Choose automatic recovery per selected HomePod" src="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/setup/05-recovery-options-light.png" width="580">

3. From a local HA administrator session, choose **Paste a CSV or JSON export** or **Enter controller credentials** in the standard setup dialog. Use HTTPS to protect credentials in transit; HTTP does not encrypt them.

   <img alt="Choose a credential export or manual credential entry" src="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/setup/02-import-method-light.png" width="580">

4. Open the selected HAP CSV or JSON export in a text editor and paste its contents, or enter the controller and accessory fields manually. The manual private-key field is masked. Submit the form to continue.

   <img alt="Paste an authorised CSV or JSON credential export into the native form" src="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/setup/03-credential-export-light.png" width="580">

   Alternatively, enter the existing controller and accessory fields manually:

   <img alt="Manual controller credential form with a password field for the private key" src="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/setup/08-manual-credentials-light.png" width="580">

5. If the JSON includes address hints, setup discovers again and returns to **Select HomePods**. Review the new candidates and recovery choices before continuing. Then wait for each device’s setup result. New devices receive a dedicated sensor connection while existing native sensor entries keep their entities and history.

   <img alt="Credential verification in progress while matching selected HomePods" src="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/setup/09-verification-light.png" width="580">

6. Check that temperature and humidity readings appear for each device. You can [change device names and assign areas](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Using-the-Integration#device-names-and-areas) from the integration’s device list. Devices still awaiting credentials or setup can be completed separately; see [troubleshooting](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Troubleshooting-and-Support).

After an interrupted setup or restart, open **Reconfigure → Manage existing devices → Resume** for the pending device. **Cancel** pauses its setup. Ready devices continue working independently.

If multicast browsing misses devices, open **Reconfigure → Import pairing export to find missing devices**. Paste your authorised aiohomekit pairing dictionary into the native export form and continue. Current HAP advertisements supply the endpoints; the exported port is never used. Already active devices stay configured and are omitted from the add-device selection.

After setup succeeds, delete the generated JSON/export file or move it to secure encrypted storage, and clear copied credentials from the clipboard. The macOS wizard removes its temporary key dump only after verifying the saved JSON; it retains signing certificates and original HomeKit records.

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

An optional controller `iOSDeviceLTPK` is checked against the derived public key. A single JSON record containing these four fields and optional controller public key is also supported.

An aiohomekit JSON dictionary keyed by `AccessoryPairingID` is also accepted. Each value contains the same controller and accessory fields. Optional `AccessoryIP` and `AccessoryIPs` literal unicast addresses are deduplicated into at most 64 directed DNS-SD queries; invalid, loopback, multicast, unspecified and link-local hints are ignored. `AccessoryPort` and `Connection` are accepted historical metadata and are unused. Discovery never replaces the imported identity pins.

The selected CSV format requires `Account`, `Password`, `App / Group` columns. Every row must belong to `com.apple.hap.pairing`. Controller identity values contain 128 hexadecimal characters: the public key followed by the private seed. Accessory public keys contain 64 hexadecimal characters. Selected CSV/JSON export cap: 128 KiB; up to 64 controller and 64 accessory records. Builds with native irestore v0.4.0 support also accept complete `keychain.json` dumps up to 2 MiB of UTF-8 input, with the same record limits. See [direct irestore import and availability](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Credential-Extraction#4-import-keychainjson-directly).

Keep accessory identifiers exactly as exported; authentication compares them case-sensitively.

## Recovery, freshness and credentials

Recovery is on by default and requires a verified administrator credential. Checks run every five minutes. Repair requires three confirmed authentication failures spanning ten minutes, with a ten-minute startup grace and limits of one repair per hour and three per rolling day. Network, discovery and cleanup-only failures do not trigger repair. Pending native reloads retry at most three times per rolling hour.

New controllers have User permission; adopted native controllers retain their existing permission. Recovery restores the saved HA pairing and permission. Identity, key or permission mismatches block recovery.

For newly provisioned sensors, measurements become unavailable when their sample is stale or setup is incomplete. An unchanged temperature can still be a fresh reading. Use the optional [heartbeat blueprint](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Automation-Examples#alert-when-checks-stop) to monitor check timestamps.

The imported administrator identity is retained while setup is incomplete or recovery is enabled. After completed monitoring-only setup it is removed from the private record; the dedicated HA private key remains for reads. Enabling recovery again requires re-import and verification against the retained public administrator pin.

## Reconfigure and removal

One integration entry manages all devices. Reconfigure offers Add/import and Manage actions: Resume, Cancel, enable/disable recovery, and Remove. Added devices appear without reloading healthy devices. Removing a device deletes its credentials and recovery state; other devices continue working. Removing the integration deletes all its credentials and recovery history. Unload/reload preserves data.

If HA requests reauthentication, continue from a local administrator session and re-import the existing controller identity. Check **Settings → System → Repairs** for credential, sensor-access or conflicting recovery-engine issues.

Removal leaves on-device pairings, native HomeKit entries and their measurement history intact. Delete any external backup or export copies separately when no longer needed. Deleting and re-adding the integration starts fresh repair counters and cooldown history; ordinary restarts preserve them.
