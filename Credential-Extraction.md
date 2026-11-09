<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Credential-Extraction-dark.jpg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Credential-Extraction-light.jpg">
  <img alt="HomePod Sensor Link — Credential Extraction" src="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Credential-Extraction-light.jpg" width="1800">
</picture>

# Controller-key extraction

Prepare controller credentials on your own device, then import the selected records into Home Assistant.

<a id="choose-your-route"></a>

## Choose an option

**Already have an authorised export? Use Option 1. Need to extract credentials? Start with Option 2.** Option 3 is an advanced, experimental alternative that temporarily requires macOS security changes.

| Option | Recommendation | What you need |
|---|---|---|
| [1. Use an existing export](#option-1-use-an-existing-export) | **Recommended if available.** No new extraction. | An authorised CSV or JSON export with the required fields. |
| [2. Export from an encrypted iPhone/iPad backup](#option-2-export-from-an-encrypted-iphoneipad-backup) | **Recommended for new extraction.** Keeps macOS protections enabled. | An iPhone/iPad backup, its password, and a Mac running macOS 14+ with iPhone Backup Explorer. |
| [3. Use the macOS extraction wizard](#option-3-use-the-macos-extraction-wizard) | **Advanced / experimental.** Temporarily disables SIP and AMFI. | An Apple silicon Mac, developer tools, Python 3.9+ and an Apple Development certificate. |

You need a trusted administrator controller identity. A HomeKit QR/setup code cannot replace it; HA verifies administrator permission.

After completing your chosen option, continue to [check the exported fields](#check-the-exported-fields) and [import into Home Assistant](#import-into-home-assistant).

## Option 1: use an existing export

**Recommended when you already have an authorised CSV or JSON export.** You can skip both extraction procedures.

1. Locate the export containing the controller identity and paired accessory records for your intended HomePods.
2. [Check the exported fields](#check-the-exported-fields) and keep identifiers exactly as exported.
3. [Import into Home Assistant](#import-into-home-assistant), then clean up the export after setup succeeds.

## Option 2: export from an encrypted iPhone/iPad backup

**Recommended for new extraction.** This route reads an encrypted iPhone/iPad backup and keeps normal macOS security protections enabled. It does not read the Mac's own keychain.

**You need:** an iPhone/iPad with access to the intended HomePods, its cable, a Mac running **macOS 14+**, the encrypted backup password, and [iPhone Backup Explorer V1.4.4](https://github.com/dripster82/IphoneBackupExplorer/releases/tag/V1.4.4).

<a id="ios-create-an-encrypted-backup"></a>

### 1. Create an encrypted local backup

1. Open **Home** on your iPhone/iPad and confirm access to the intended HomePods.
2. Connect it to your Mac by cable. Unlock it and complete the normal **Trust** prompt if shown.
3. In **Finder**, select the device → **General**. Choose to back up all device data to this Mac.
4. Enable **Encrypt local backup**, retain its password, and select **Back Up Now**. An existing encrypted backup needs its existing password.
5. After completion, open **Manage Backups** and check the timestamp and lock icon.

This procedure needs a local encrypted backup, not an iCloud backup. [Apple backup steps](https://support.apple.com/en-us/108796), [encryption guidance](https://support.apple.com/en-ie/108353).

<a id="macos-export-from-the-ios-backup"></a>

### 2. Export the selected HomeKit records on the Mac

1. Obtain the linked author release. Keep normal macOS security checks enabled; stop if opening it requires a bypass.
2. Use **Open Backup Folder…** or **Choose Backups Folder…** to select the backup. Use the folder picker instead of broad Full Disk Access.
3. Select the encrypted backup and enter its password in the application, never in HA.
4. Open **Passwords → Options → Show system items**. Search for `com.apple.hap.pairing` and expand **System Items** if needed.
5. Select only the matching **HomeKit Pairing Identity** and **Paired HomeKit Accessory** rows for your selected HomePods.
6. Choose **Export → Export Selected** and save the CSV locally. Do not export unrelated passwords or whole sections.

[Folder-picker instructions](https://github.com/dripster82/IphoneBackupExplorer/blob/V1.4.4/README.md#full-disk-access) · [Selection/export controls](https://github.com/dripster82/IphoneBackupExplorer/blob/V1.4.4/Sources/Views/KeychainListView.swift).

### 3. Check and import the CSV

Continue to [check the exported fields](#check-the-exported-fields), then [import into Home Assistant](#import-into-home-assistant). You do not need to run the macOS extraction wizard.

<a id="macos-guided-extraction-wizard"></a>

## Option 3: use the macOS extraction wizard

**Advanced, experimental alternative for direct extraction from an Apple silicon Mac.** Prefer [Option 1](#option-1-use-an-existing-export) if you already have credentials, or [Option 2](#option-2-export-from-an-encrypted-iphoneipad-backup) for new extraction with macOS protections enabled.

Run the wizard on the Mac signed into the Apple Account that manages your HomePods. The HomePods must be visible in **Home**. The helper source and signing entitlements are included in this repository; it builds against Apple's frameworks without downloading KeychainKit, CodeSignKit or other packages.

> **Security changes required:** this route temporarily requires you to disable **System Integrity Protection (SIP)** and **Apple Mobile File Integrity (AMFI)**, then restore them. The wizard prints the commands and checks the results; security changes and restarts remain manual.
>
> Compilation, synthetic key conversion/cleanup and the HA import format are tested. Real certificate signing, key extraction and HomePod access still require verification.

### Before starting

- Use an **Apple silicon Mac** and a native Terminal session, without Rosetta or running the wizard with `sudo`.
- Install **Xcode or its Command Line Tools**, plus **Python 3.9 or newer**.
- Have a valid **Apple Development** signing certificate. To create one in Xcode, open **Settings → Accounts → Manage Certificates → + → Apple Development**. Keep normal certificate trust checks enabled.
- Start with SIP enabled and no AMFI overrides. Managed Macs and custom security configurations are outside the wizard's supported route; resolve those with the Mac's administrator before proceeding.
- Keep the export folder outside iCloud Drive, shared folders and Git repositories. Leave it in place on the same Mac until restoration is verified.

### 1. Download and start

Review the [wizard](https://github.com/barneyonline/ha-homepod-sensor-link/blob/main/scripts/macos_homekit_wizard.sh), [Swift helper](https://github.com/barneyonline/ha-homepod-sensor-link/blob/main/scripts/macos_homekit/HomeKitExport.swift) and [security guidance](https://github.com/barneyonline/ha-homepod-sensor-link/blob/main/SECURITY.md). The wizard runs from a repository checkout on your Mac; installing the HA integration does not install it on the Mac.

In Terminal, from a local folder outside cloud-synchronised/shared storage:

```sh
git clone https://github.com/barneyonline/ha-homepod-sensor-link.git
cd ha-homepod-sensor-link
bash scripts/macos_homekit_wizard.sh
```

Use an existing reviewed checkout if you already have one. Keep the repository checkout in place across reboots. Run `bash scripts/macos_homekit_wizard.sh --help` to see the command summary without starting extraction.

### 2. First run: build and save the original settings

The wizard confirms prerequisites, compiles the bundled helper with protections enabled and saves the original boot arguments, including whether the setting was absent. Its private working folder is `~/HomePodSensorLink-Export`, with directory permissions 0700 and credential/state file permissions 0600.

If compilation fails, stop with protections enabled. Otherwise, follow the displayed steps to enter **macOS Recovery → Utilities → Terminal**, temporarily disable SIP, return to normal macOS, apply the displayed AMFI boot argument and restart again. Use the wizard's commands for your saved settings.

After the instructed reboots, return to the same repository folder and rerun:

```sh
bash scripts/macos_homekit_wizard.sh
```

### 3. Second run: sign and extract

The wizard verifies that the temporary settings are active in the running system. In **Keychain Access**, copy the complete name of your valid **Apple Development** certificate into the certificate-name prompt. Confirm signing and extraction when asked.

The helper reads only the HomeKit pairing access group and saves its output privately as `~/HomePodSensorLink-Export/homekit-keys.txt`. It does not change HomeKit keychain records or accessory pairings. Keys are not printed to the terminal.

Follow the displayed restoration instructions immediately, including if extraction fails or is cancelled: restore the original boot arguments in normal macOS, return to Recovery to enable SIP, then restart. Keep the private working folder and its saved settings until restoration is verified.

### 4. Third run: create the JSON automatically

Rerun the same wizard command after restoration. It checks SIP, the original boot arguments and the running kernel before reading the private dump.

The wizard automatically parses the extracted keys. If multiple records exist, choose controller identities and paired accessories by **menu number**; only identifiers are displayed. A sole record is selected automatically. Select only the records for the intended HomePods, with up to three controller identities and 64 accessories. If a record cannot be identified, stop rather than guess. You do not copy or type individual keys.

It writes the selected records to a private `homepod-import-….json` file and leaves its exact path visible on the final screen. The JSON is synced and read back before the temporary key dump is deleted. Failed writes or verification keep the dump. If cleanup is interrupted, rerunning the wizard verifies and reuses the recorded JSON and retries cleanup; changed files or unsafe permissions stop cleanup.

Signing certificates and the original HomeKit keychain records are retained.

### 5. Import and clean up

The generated JSON is ready for the shared [Home Assistant import steps](#import-into-home-assistant) below. Use the file path shown on the wizard's final screen. After setup succeeds, follow the cleanup instructions there.

### Restoration and failures

To display the saved restoration instructions at any time after the original settings have been recorded, run from the same checkout:

```sh
bash scripts/macos_homekit_wizard.sh --restore
```

This prints the instructions; you perform the privileged commands and restarts yourself. Restore protections even if extraction fails. Do not delete the private working folder before restoration is verified, or overwrite unrelated boot arguments.

Missing, malformed or conflicting records stop automatic conversion. No JSON is created from an invalid dump. Retain any files needed for recovery privately and report only OS/application versions, record counts and controlled error messages.

## Check the exported fields

**Options 1 and 2:** check your existing export or selected backup records before importing. **Option 3:** the wizard creates import-ready JSON automatically, so continue to [import into Home Assistant](#import-into-home-assistant). Raw helper text is not an HA import format.

CSV headers must include `Account`, `Password` and `App / Group`. Each row's group must be `com.apple.hap.pairing`.

| Record | Account | Password |
|---|---|---|
| Controller identity | `iOSPairingId` | 128 hexadecimal characters: public key followed by the 64-character private seed, without a separator |
| Paired accessory | `AccessoryPairingID` | 64-character public key (`AccessoryLTPK`) |

For JSON/manual entry, provide `iOSPairingId`, `iOSDeviceLTSK` (private seed), `AccessoryPairingID` and `AccessoryLTPK`. Optional `iOSDeviceLTPK` must match the derived public key. Keep identifiers exactly as exported. [Accepted JSON format](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Getting-Started#accepted-credential-formats), [field reference](https://github.com/pseudorandomuser/KeychainKit#extract-information-from-dump).

**Stop if records are missing, blank or show `N bytes (binary)`.** The export must contain the hexadecimal key values described above.

## Import into Home Assistant

**All options finish here.** Use your selected CSV or JSON export; the wizard's output is a JSON file. Use HTTPS to protect credentials in transit.

1. Add **HomePod Sensor Link**, or use **Reconfigure → Add or import devices** on the existing entry. Select your HomePods.
2. From a **local HA administrator session**, choose **Paste a CSV or JSON export** and paste the selected file’s contents, or choose **Enter controller credentials** for the masked private-key form.
3. Submit the native form. HA checks identities, key pairs, pins and permissions. Confirm fresh temperature/humidity readings; follow [setup and retry guidance](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Getting-Started) if incomplete.

### Clean up after successful setup

After setup succeeds and fresh readings appear, **delete the JSON/export file or move it to secure encrypted storage**. Clear copied credentials from the clipboard, remove unnecessary export copies and keep backups protected. Never share keys, exports, backups, identifiers, the wizard's private working folder or unreviewed logs.

If blocked, report only application/OS versions, record counts and the integration's controlled error code.
