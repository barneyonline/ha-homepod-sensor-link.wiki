<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Troubleshooting-and-Support-dark.jpg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Troubleshooting-and-Support-light.jpg">
  <img alt="HomePod Sensor Link — Troubleshooting and Support" src="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Troubleshooting-and-Support-light.jpg" width="1800">
</picture>

# Troubleshooting and support

## Discovery shows no devices

Check that the HomePods are powered on and your local network allows HomeKit and mDNS traffic between them and Home Assistant.

HomePods already managed by this integration are hidden from the add-device list. Use **Manage existing devices** for those devices. If the list is empty, choose **Search again** or **Import pairing export**. A failed search has its own error screen. Searching again keeps the current import; importing a new export replaces it.

<img alt="No HomePods found with Search again and Import pairing export options" src="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/setup/13-no-homepods-light.jpg" width="580">

## Some HomePods appear only in AirPlay discovery

AirPlay and HomeKit sensors advertise separately. If a HomePod appears in AirPlay but setup cannot find it, choose **Reconfigure → Import pairing export to find missing devices** with an authorised aiohomekit pairing export containing local address hints. Review the devices found and check network connectivity if discovery still fails.

## Credential import is refused

Start the setup flow from a local Home Assistant administrator session, and start a new flow if the administrator changes. If Home Assistant is behind a proxy, check the [client address requirements](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Security#import-and-transport).

Use the [credential extraction guide](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Credential-Extraction) to prepare an export. Check for missing keys, mismatched key pairs or conflicting records. A HomeKit setup code cannot replace controller credentials.

### Check the result

| Message or symptom | What to do next |
|---|---|
| No HomeKit pairing records | Check that you exported the correct encrypted backup and that the device has access to the intended Apple Home. |
| `irestore_no_controller` | [Try a second administrator backup](#recover-using-another-encrypted-backup). Accessory keys alone cannot authenticate. |
| No accessory keys or a missing accessory record | Use the original export with the paired accessory records for the missing HomePods. Adding a controller alone cannot supply those records. |
| `irestore_controller_key_mismatch` or `irestore_conflicting_records` | Start with a fresh encrypted backup from one administrator. Keep key pairs together and leave the original files unchanged. |
| `irestore_invalid_records` or `irestore_unsupported_key_format` | Export again with irestore v0.4.0. Use the complete JSON file. If the problem persists, report only the error code. |
| File too large | [Reduce the export](#reduce-an-irestore-export). If it still exceeds 6 MiB or there are more than 64 records of either kind, select fewer complete records. |
| Checks pass but a HomePod is missing | [Check discovery](#discovery-shows-no-devices). The accessory count can include other HomeKit devices. |

### No HomeKit controller identity found

If you receive `irestore_no_controller`, your export may contain accessory public keys without the controller credentials needed to authenticate.

#### Recover using another encrypted backup

1. Keep your original `keychain.json` unchanged.
2. Create an encrypted backup from another iPhone or iPad with administrator access to the same Apple Home.
3. Extract its keychain using irestore and save it as `admin.json` in a private folder.
4. Download and unzip the [HomePod Sensor Link source code](https://github.com/barneyonline/ha-homepod-sensor-link/archive/refs/tags/v1.5.2.zip). In the extracted folder, run the command for your platform. Replace both example paths with your file paths.

   **macOS**

   ```sh
   python3 scripts/reduce_irestore_export.py "/path/to/keychain.json" --controller-from "/path/to/admin.json"
   ```

   **Windows PowerShell**

   ```powershell
   py -3 scripts/reduce_irestore_export.py "C:\path\to\keychain.json" --controller-from "C:\path\to\admin.json"
   ```

5. Open the new `homepod-irestore-….json` beside your original export and paste its contents into Home Assistant.

If the tool reports that the original already contains possible controller records, try the original on its own first. If Home Assistant still reports `irestore_no_controller`, use a separate copy containing only confirmed accessory records as the first file. Stop if you cannot identify them.

The tool keeps your original accessory records and adds possible controller identities from the second export. Home Assistant verifies the credentials and administrator permissions.

If neither export contains a usable controller identity, try another administrator’s device or review the [direct macOS extraction method](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Credential-Extraction#option-3-direct-extraction-wizard-macos).

### CSV contains byte counts

If a CSV field reads `64 bytes (binary)` or `32 bytes (binary)`, it contains a byte count in place of a key. Export `keychain.json` from the encrypted backup with irestore. [Reported iPhone Backup Explorer example](https://github.com/barneyonline/ha-homepod-sensor-link/issues/30)

### Export size limits

Limits are measured in UTF-8 bytes.

| Export format | HomePod Sensor Link version | Limit |
| --- | --- | --- |
| irestore v0.4.0 `keychain.json` | v1.3.1 and later | 6 MiB |
| irestore v0.4.0 `keychain.json` | v1.0.0 through v1.3.0 | 2 MiB |
| Selected HAP CSV or other supported JSON | All supported versions | 128 KiB |

The [v1.3.1 release](https://github.com/barneyonline/ha-homepod-sensor-link/releases/tag/v1.3.1) raised the irestore limit and added the local reduction tool.

### Reduce an irestore export

Reduce every irestore export before copying it to the clipboard, even if it fits the form. The smaller file still contains private keys. Keep both files outside synced or shared folders.

#### Reduce the export with the local tool

Download and unzip the [v1.5.2 source code](https://github.com/barneyonline/ha-homepod-sensor-link/archive/refs/tags/v1.5.2.zip). Open Terminal or PowerShell in the extracted folder containing `scripts`. With Python 3 installed, run the command for your computer. Replace the example path with the location of your original export.

**macOS**

```sh
python3 scripts/reduce_irestore_export.py "/path/to/keychain.json"
```

**Windows PowerShell**

```powershell
py -3 scripts/reduce_irestore_export.py "C:\path\to\keychain.json"
```

The tool names a new `homepod-irestore-….json` beside the original. [Import that file](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Credential-Extraction#import-into-home-assistant). The released tool checks formats only. If it stops, [check the result](#check-the-result).

#### Check key pairs locally before adding devices

**Unreleased** · The development reducer adds `--validate`. This option is unavailable in v1.5.2. Use the following commands only with a source checkout whose `--help` lists that option. The first two commands set up an isolated Python environment once.

**macOS**

```sh
python3 -m venv .venv
.venv/bin/python -m pip install cryptography
.venv/bin/python scripts/reduce_irestore_export.py --validate "/path/to/keychain.json"
```

**Windows PowerShell**

```powershell
py -3 -m venv .venv
.\.venv\Scripts\python.exe -m pip install cryptography
.\.venv\Scripts\python.exe scripts/reduce_irestore_export.py --validate "C:\path\to\keychain.json"
```

You can add `--controller-from` and the second file path when [using another backup](#recover-using-another-encrypted-backup). The tool checks controller key pairs and counts unique accessory records before writing the reduced file. A failed check creates no new file. Home Assistant still needs to match the HomePods, connect to them and verify permissions.

#### Reduce the export in a text editor

1. In a local text editor, create a new private file starting with `{"General":[]}`. Copy entire objects from the original file's `General` array into the new array. Put commas between objects and close the array and object with `]}` after the final record.
2. Keep records whose `agrp` is `com.apple.hap.pairing`, or `Y29tLmFwcGxlLmhhcC5wYWlyaW5n` when the declared type for `agrp` is `[]uint8`. Keep the live **HomeKit Pairing Identity** or **HomeKit Pairing Identity Backup** records and the **Paired HomeKit Accessory** records for your HomePods. A controller record can carry the description **Backup of identity used to pair with HomeKit accessories**. The integration uses the record's declared fields and validates the key pair. Leave out deleted records (`tomb` set to `1`) and **BTLE HomeKit Accessory Identifier** rows. If you are unsure which paired accessory row matches a selected HomePod, keep the candidates so the integration can match them.
3. Preserve every field of each copied object, including `_fieldOrder` and `_fieldTypes`. Paste the entire smaller JSON file into the form and submit it. If the form says **The export could not be read**, check the `General` wrapper and commas, or run the local reducer on the original export to create a fresh copy.

## Some imported HomePods were skipped

A single export can add the selected HomePods whose accessory identities match and whose administrator credentials are verified. Import again with credentials that cover the skipped devices. The integration keeps devices with matching saved identities and skips discovery if every HomePod in the export already matches. Choose **Search again** if you expected another device.

## Setup is pending after restart

Select **Reconfigure → Manage existing devices**, choose the HomePod, then select **Resume setup** to continue with its saved controller identity.

## Monitoring has stalled

Check connectivity and inspect `last_completed` in the **Sensor access** diagnostic. Reload the integration if checks remain stalled. If the alert clears but readings are still unavailable, use the diagnostic status to investigate the access failure. See [how monitoring alerts work](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Using-the-Integration#monitoring-alerts).

## Recovery is waiting or blocked

| Condition | Meaning and next step |
|---|---|
| Network or discovery failure | Restore local connectivity |
| Startup grace or insufficient confirmed failures | Allow the normal five-minute checks to collect evidence |
| Hourly or daily attempt limit | Wait before retrying. **Resume setup** and automatic recovery share a limit of one pairing attempt per HomePod per hour and three per rolling 24 hours. |
| Cannot disable recovery | Keep recovery enabled until the HomePod is reachable and the next sensor check verifies the previous pairing change. Then try again. |
| Administrator permission denied | Reauthenticate with the original administrator credentials when prompted. Working sensors can continue reporting readings. |
| Accepted pairing, sensor publication pending | Check measurement availability; persisted publication retries are bounded |
| Identity/key/permission mismatch | Investigate the exact device and imported identity; Resume cannot replace the pin |
| Competing recovery engine | Remove/disable the conflicting helper using its own supported process before using this one |

## Readings are missing or unchanged

Compare the [measurement and diagnostic states](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Using-the-Integration#entities). If setup is pending, resume it. For unreachable devices, check local connectivity. For blocked devices, review the identity or permission mismatch before attempting setup again.

## Reporting a problem

Record the integration version, HA version, HomePod model/software, whether a device needs a separate connection or is already configured, recovery policy, controlled status/error category and steps to reproduce. For credential import problems, include the extraction tool and operating system versions and the record count if known. Review exported diagnostics before sharing them.

Never attach keys, import files, backups, complete HA storage, addresses, controller/device IDs, household names, raw exceptions or unreviewed logs. For security concerns, follow the [security reporting guidance](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Security).
