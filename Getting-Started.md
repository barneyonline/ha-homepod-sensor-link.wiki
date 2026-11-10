<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Getting-Started-dark.jpg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Getting-Started-light.jpg">
  <img alt="HomePod Sensor Link — Getting Started" src="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Getting-Started-light.jpg" width="1800">
</picture>

# Setup and device management

## Before starting

You need a HomePod mini or HomePod (2nd generation) running software 16.3 or newer, with Home Assistant able to reach it on your local network.

Have independently obtained administrator credentials and each accessory’s identifier and public key ready before starting. Follow the [credential extraction guide](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Credential-Extraction) to prepare the fields or selected export needed during setup.

## Installation

### Home Assistant Marketplace — HA 2026.11+

[![Open HomePod Sensor Link in Home Assistant Marketplace](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=barneyonline&repository=ha-homepod-sensor-link&category=integration)

1. Select the button above. Alternatively, open **Settings → Marketplace → Add from link**, enter `https://github.com/barneyonline/ha-homepod-sensor-link`, then select **Add**.
2. Connect GitHub if prompted. If Marketplace asks for the repository type, choose **Integration** and select **Add** again.
3. Open **HomePod Sensor Link**, select **Install**, review the offered version and confirm.
4. Follow any restart prompt. Continue the integration setup prompt, or open **Settings → Devices & services → Add integration → HomePod Sensor Link**.
5. Follow **Guided flow** below to select devices and import credentials.

## Guided flow

Device names in the screenshots are anonymised.

1. Open **Settings → Devices & services → Add integration → HomePod Sensor Link**. The integration discovers public HomePod sensor services on the local network.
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

5. If the JSON includes address hints, setup discovers again and returns to **Select HomePods**. Review the new candidates and recovery choices before continuing. Then wait for each device’s setup result. Each selected HomePod receives a dedicated integration-owned regular User controller; native entries and history remain untouched.

   <img alt="Credential verification in progress while matching selected HomePods" src="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/setup/09-verification-light.png" width="580">

6. Check that temperature and humidity readings appear for each device. You can [change device names and assign areas](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Using-the-Integration#device-names-and-areas) from the integration’s device list. Devices still awaiting credentials or setup can be completed separately; see [troubleshooting](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Troubleshooting-and-Support).

After an interrupted setup or restart, open **Reconfigure → Manage existing devices**, choose the HomePod, then select **Resume setup**. **Cancel setup** pauses its setup. Ready devices continue working independently.

If multicast browsing misses devices, open **Reconfigure → Import pairing export to find missing devices**. Paste your authorised aiohomekit pairing dictionary into the native export form and continue. Current HAP advertisements supply the endpoints; the exported port is never used. Already active devices stay configured and are omitted from the add-device selection.

## Recovery, freshness and credentials

Automatic recovery is enabled by default and requires administrator credentials. The integration checks connections every five minutes and attempts repair after repeated authentication failures. Network or discovery problems do not trigger pairing repairs.

Sensors created by the integration show as unavailable while setup is incomplete or readings are stale. An unchanged temperature can still be a fresh reading. [Built-in monitoring alerts](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Automation-Examples#alert-when-checks-stop) report when checks stop completing.

Administrator credentials are kept while setup is incomplete or recovery is enabled. Once setup finishes with recovery disabled, they are removed. Enabling recovery later requires importing them again.

## Reconfigure and removal

Use **Reconfigure** to add devices, resume or cancel incomplete setup, change recovery settings, or remove devices. Each device can be managed without interrupting the others.

If prompted to update the integration's credentials, re-import your controller credentials from a local administrator session. Check **Settings → System → Repairs** for issues that need attention.

Removing a device deletes its stored credentials and recovery history. Removing the integration does this for all its devices. Existing HomeKit pairings, native HomeKit entries and their sensor history are kept. External backups and exports must be deleted separately. Restarting Home Assistant preserves the integration's data.
