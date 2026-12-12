<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Getting-Started-dark.jpg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Getting-Started-light.jpg">
  <img alt="HomePod Sensor Link — Getting Started" src="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Getting-Started-light.jpg" width="1800">
</picture>

# Setup and device management

## Before starting

HomePod Sensor Link v1.5.0 requires **Home Assistant 2026.12.0 or newer**. Upgrade Home Assistant first if needed. Make sure Home Assistant can reach your HomePods on the local network. Check the [sensor requirements](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Known-Limitations) before setup.

Have independently obtained administrator credentials and each accessory’s identifier and public key ready before starting. Follow the [credential extraction guide](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Credential-Extraction) to prepare the fields or selected export needed during setup.

## Installation

<a id="home-assistant-marketplace--ha-202611"></a>

### Home Assistant Marketplace

[![Open HomePod Sensor Link in Home Assistant Marketplace](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=barneyonline&repository=ha-homepod-sensor-link&category=integration)

1. Select the button above, or open **Settings → Marketplace** and search the catalog for **HomePod Sensor Link**.
2. Open **HomePod Sensor Link**, select **Install**, review the offered version and confirm.
3. Restart Home Assistant if prompted, then follow the guided flow below.

## Guided flow

Device names in the screenshots are anonymised.

1. Open **Settings → Devices & services → Add integration → HomePod Sensor Link**. To add devices to an existing entry, use **Reconfigure → Add or import devices**. The integration discovers public HomePod sensor services on the local network.
2. Select one or more HomePods. Each gets a separate connection. Existing HomeKit entries and their history stay unchanged.

   Recovery is **on by default** for each device; clear it for devices you want to monitor without recovery.

   <img alt="Choose automatic recovery per selected HomePod" src="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/setup/05-recovery-options-light.png" width="580">

3. From a local HA administrator session, choose **Paste a CSV or JSON export** or **Enter controller credentials** in the standard setup dialog. Use HTTPS to protect credentials in transit.

   <img alt="Choose a credential export or manual credential entry" src="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/setup/02-import-method-light.png" width="580">

4. Open your irestore `keychain.json`, wizard JSON output or selected HAP CSV/JSON export in a local text editor and paste its contents unchanged. For irestore, [reduce the export locally](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Troubleshooting-and-Support#reduce-an-irestore-export) to keep unrelated keychain records out of the import form. Submit the form to continue.

   <img alt="Paste an authorised CSV or JSON credential export into the native form" src="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/setup/03-credential-export-light.jpg" width="580">

   > **Missing controller identity?** If you receive `irestore_no_controller`, follow the [recovery instructions](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Troubleshooting-and-Support#recover-using-another-encrypted-backup).

   For manual entry, enter the controller identifier and its 64-character hexadecimal private key. For a new HomePod, also enter the accessory identifier and its 64-character hexadecimal public key. The private-key field is masked.

   <img alt="Manual controller credential form with a password field for the private key" src="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/setup/08-manual-credentials-light.jpg" width="580">

5. If a pairing JSON export includes address hints, setup searches again and returns to **Select HomePods**. Review the new candidates and recovery choices before continuing. Wait for setup to match the imported records to the selected HomePods, verify controller permissions and report each device’s result. The integration creates a dedicated HomeKit User pairing for each HomePod whose credentials it verifies.

   <img alt="Credential verification in progress while matching selected HomePods" src="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/setup/09-verification-light.png" width="580">

6. The integration checks newly added HomePods immediately. Confirm that temperature and humidity appear as each device returns its first verified readings. For a partial import, see [how to add the remaining HomePods](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Troubleshooting-and-Support#some-imported-homepods-were-skipped). You can then [name devices and assign areas](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Using-the-Integration#device-names-and-areas).

If a device is missing or setup was interrupted, see [discovery](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Troubleshooting-and-Support#discovery-shows-no-devices) or [resuming setup](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Troubleshooting-and-Support#setup-is-pending-after-restart).

### Clean up after successful setup

After setup succeeds and fresh readings appear, **delete the JSON/export file or move it to secure encrypted storage**. Clear copied credentials from the clipboard, remove unnecessary export copies and keep backups protected. Never share keys, exports, backups, identifiers, the wizard's private working folder or unreviewed logs.

## Recovery, freshness and credentials

See [measurement availability and monitoring](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Using-the-Integration#entities) and [when administrator credentials are kept](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Security#pairing-and-credential-lifetime).

## Reconfigure and removal

Use [device management](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Using-the-Integration#device-management) to add a HomePod, change recovery settings or remove a device. If Home Assistant asks you to update the integration’s credentials, check **Settings → System → Repairs** and [re-import from a local administrator session](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Troubleshooting-and-Support#credential-import-is-refused).
