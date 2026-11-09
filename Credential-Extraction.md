<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Credential-Extraction-dark.jpg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Credential-Extraction-light.jpg">
  <img alt="HomePod Sensor Link — Credential Extraction" src="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Credential-Extraction-light.jpg" width="1800">
</picture>

# Controller-key extraction

Prepare controller credentials on your own device, then import selected HAP records or a native irestore keychain JSON export into Home Assistant.

<a id="choose-your-route"></a>
<a id="choose-an-option"></a>
<a id="option-1-export-from-an-encrypted-iphoneipad-backup"></a>
<a id="option-2-export-from-an-encrypted-iphoneipad-backup"></a>
<a id="macos-and-windows-irestore"></a>

## Choose your platform

Start with your computer's section. All tools listed here are free.

| Platform | Recommended starting point | Other methods |
|---|---|---|
| [macOS](#macos) | [iPhone Backup Explorer](#macos-iphone-backup-explorer): graphical export from an encrypted iPhone/iPad backup. | [irestore on macOS](#irestore-on-macos), or the [direct extraction wizard](#direct-extraction-wizard-advanced). Both are experimental; the wizard temporarily requires SIP/AMFI changes. |
| [Windows](#windows) | [irestore on Windows](#irestore-on-windows): free command-line export from an encrypted iPhone/iPad backup. | Experimental. Review the export format and current import requirements in the Windows instructions. |

## macOS

**Recommended:** use iPhone Backup Explorer below. The command-line and direct-extraction alternatives follow it in this macOS section.

<a id="macos-iphone-backup-explorer"></a>

### iPhone Backup Explorer (recommended)

**You need:** an iPhone/iPad with access to the intended HomePods, its cable, a Mac running **macOS 14+**, the encrypted backup password, and [https://github.com/dripster82/IphoneBackupExplorer/releases](https://github.com/dripster82/IphoneBackupExplorer/releases).

<a id="ios-create-an-encrypted-backup"></a>

#### 1. Create an encrypted local backup

1. Open **Home** on your iPhone/iPad and confirm access to the intended HomePods.
2. Connect it to your Mac by cable. Unlock it and complete the normal **Trust** prompt if shown.
3. In **Finder**, select the device → **General**. Choose to back up all device data to this Mac.
4. Enable **Encrypt local backup**, retain its password, and select **Back Up Now**. An existing encrypted backup needs its existing password.
5. After completion, open **Manage Backups** and check the timestamp and lock icon.

This procedure needs a local encrypted backup, not an iCloud backup. [Apple backup steps](https://support.apple.com/en-us/108796), [encryption guidance](https://support.apple.com/en-ie/108353).

<a id="macos-export-from-the-ios-backup"></a>

#### 2. Export the selected HomeKit records on the Mac

1. Obtain the linked author release. Keep normal macOS security checks enabled; stop if opening it requires a bypass.
2. Use **Open Backup Folder…** or **Choose Backups Folder…** to select the backup. Use the folder picker instead of broad Full Disk Access.
3. Select the encrypted backup and enter its password in the application, never in HA.
4. Open **Passwords → Options → Show system items**. Search for `com.apple.hap.pairing` and expand **System Items** if needed.
5. Select only the matching **HomeKit Pairing Identity** and **Paired HomeKit Accessory** rows for your selected HomePods.
6. Choose **Export → Export Selected** and save the CSV locally. Do not export unrelated passwords or whole sections.

[Folder-picker instructions](https://github.com/dripster82/IphoneBackupExplorer/blob/V1.4.4/README.md#full-disk-access) · [Selection/export controls](https://github.com/dripster82/IphoneBackupExplorer/blob/V1.4.4/Sources/Views/KeychainListView.swift).

#### 3. Check and import the CSV

Continue to [check the exported fields](#check-the-exported-fields), then [import into Home Assistant](#import-into-home-assistant). You do not need to run the macOS extraction wizard.

### irestore on macOS

[irestore v0.4.0](https://github.com/dnicolson/irestore/releases/tag/v0.4.0) is a free, open-source command-line alternative that reads an encrypted local iPhone/iPad backup.

> **Experimental:** the downloads and key export format have been checked against the tool's source. Native JSON import has passed automated synthetic tests; real-backup extraction, end-to-end macOS/Windows use and HomePod authentication have not been verified. Some backup formats and device-bound records cannot be read by this version.

**You need:** your iPhone/iPad and cable, an encrypted local backup and its password, and irestore **v0.4.0**. No paid tools or Python installation are required.

#### 1. Download irestore for macOS

From the [v0.4.0 release](https://github.com/dnicolson/irestore/releases/tag/v0.4.0), download the archive matching your Mac and `checksums.txt`:

| Mac | Archive |
|---|---|
| Apple silicon | `irestore_0.4.0_darwin_arm64.tar.gz` |
| Intel | `irestore_0.4.0_darwin_amd64.tar.gz` |

Compare `shasum -a 256 "path/to/archive.tar.gz"` with the matching entry in `checksums.txt`. Stop if they differ. Extract the archive to a local folder. Keep normal macOS security checks enabled; stop if the executable is blocked rather than disabling protections.

#### 2. Create and locate the backup on your Mac

Follow [Create an encrypted local backup](#1-create-an-encrypted-local-backup) above. Then use **Finder → your device → General → Manage Backups**, right-click the completed backup and choose **Show in Finder**.

Choose the individual device-backup folder containing **`Manifest.plist`**, **`Manifest.db`**, **`Info.plist`** and the numbered subfolders. Supply that folder to irestore, not its parent `Backup` folder. This procedure needs a local encrypted backup, not an iCloud backup. [Locate local backups](https://support.apple.com/en-us/108809).

#### 3. Export in macOS Terminal

The raw dump can contain passwords and keys unrelated to HomeKit. Use a new local folder outside iCloud Drive, shared folders and repositories. The commands suppress standard output because stock irestore prints sensitive derived backup keys there. Keep the terminal private and do not record or share its output. If parsing fails, irestore can also create a sensitive **`failed.bin`** in the working folder.

Create the private working folder. If it already exists, choose a new folder name for this run:

```sh
mkdir -m 700 "$HOME/HomePodSensorLink-irestore" && cd "$HOME/HomePodSensorLink-irestore"
```

Confirm that you are in the new folder. Replace both example paths with the extracted executable and the individual backup folder:

```sh
umask 077
"/absolute/path/to/irestore" "/absolute/path/to/device-backup-folder" dumpkeys "$PWD/keychain.json" > /dev/null
```

Enter the **backup encryption password** at the hidden prompt. Do not put it in the command or use your Apple Account password. Wait for completion, then immediately run `echo $?`: it must be `0`. If extraction reports an error, stops unexpectedly or does not create a non-empty `keychain.json`, stop here. Keep failures private; do not upload the dump or `failed.bin`.

These commands are for **v0.4.0**, which takes the backup folder as its first argument. Do not substitute a device name or add a `-path` option. [Reviewed command implementation](https://github.com/dnicolson/irestore/blob/7ae67e2e6e43e477c445d4a942c3c6a84f5f8032/cmd/irestore/irestore.go#L768).

<a id="macos-irestore-export-format"></a>

#### 4. Import the macOS export directly

Open **`keychain.json`** in a local text editor, select all and copy it. From your local HA administrator session over HTTPS, choose **Paste a CSV or JSON export** in HomePod Sensor Link and paste the entire file unchanged. No converter, Python script or manual Base64 decoding is needed. See [native irestore import, availability and limits](#4-import-keychainjson-directly), then the shared [Home Assistant import steps](#import-into-home-assistant).

After successful setup, delete **`keychain.json`**, any **`failed.bin`**, unnecessary copies and the working folder, or retain them only in secure encrypted storage. Clear the clipboard and keep the original backup encrypted.

If records are missing or irestore rejects the backup, stop. Missing export records do not prove the pairing is absent. Report only the operating-system/tool versions and a reviewed error description; do not include terminal recordings or credential files.

<a id="macos-guided-extraction-wizard"></a>
<a id="option-3-use-the-macos-extraction-wizard"></a>
<a id="option-2-use-the-macos-extraction-wizard"></a>

### Direct extraction wizard (advanced)

**Advanced, experimental alternative for direct extraction from an Apple silicon Mac.** Prefer [iPhone Backup Explorer](#macos-iphone-backup-explorer) for extraction with macOS protections enabled.

Run the wizard on the Mac signed into the Apple Account that manages your HomePods. The HomePods must be visible in **Home**. The helper source and signing entitlements are included in this repository; it builds against Apple's frameworks without downloading KeychainKit, CodeSignKit or other packages.

> **Security changes required:** this route temporarily requires you to disable **System Integrity Protection (SIP)** and **Apple Mobile File Integrity (AMFI)**, then restore them. The wizard prints the commands and checks the results; security changes and restarts remain manual.
>
> Compilation, synthetic key conversion/cleanup and the HA import format are tested. Real certificate signing, key extraction and HomePod access still require verification.

#### Before starting

- Use an **Apple silicon Mac** and a native Terminal session, without Rosetta or running the wizard with `sudo`.
- Install **Xcode or its Command Line Tools**, plus **Python 3.9 or newer**.
- Have a valid **Apple Development** signing certificate. To create one in Xcode, open **Settings → Accounts → Manage Certificates → + → Apple Development**. Keep normal certificate trust checks enabled.
- Start with SIP enabled and no AMFI overrides. Managed Macs and custom security configurations are outside the wizard's supported route; resolve those with the Mac's administrator before proceeding.
- Keep the export folder outside iCloud Drive, shared folders and Git repositories. Leave it in place on the same Mac until restoration is verified.

#### 1. Download and start

Review the [wizard](https://github.com/barneyonline/ha-homepod-sensor-link/blob/main/scripts/macos_homekit_wizard.sh), [Swift helper](https://github.com/barneyonline/ha-homepod-sensor-link/blob/main/scripts/macos_homekit/HomeKitExport.swift) and [security guidance](https://github.com/barneyonline/ha-homepod-sensor-link/blob/main/SECURITY.md). The wizard runs from a repository checkout on your Mac; installing the HA integration does not install it on the Mac.

In Terminal, from a local folder outside cloud-synchronised/shared storage:

```sh
git clone https://github.com/barneyonline/ha-homepod-sensor-link.git
cd ha-homepod-sensor-link
bash scripts/macos_homekit_wizard.sh
```

Use an existing reviewed checkout if you already have one. Keep the repository checkout in place across reboots. Run `bash scripts/macos_homekit_wizard.sh --help` to see the command summary without starting extraction.

#### 2. First run: build and save the original settings

The wizard confirms prerequisites, compiles the bundled helper with protections enabled and saves the original boot arguments, including whether the setting was absent. Its private working folder is `~/HomePodSensorLink-Export`, with directory permissions 0700 and credential/state file permissions 0600.

If compilation fails, stop with protections enabled. Otherwise, follow the displayed steps to enter **macOS Recovery → Utilities → Terminal**, temporarily disable SIP, return to normal macOS, apply the displayed AMFI boot argument and restart again. Use the wizard's commands for your saved settings.

After the instructed reboots, return to the same repository folder and rerun:

```sh
bash scripts/macos_homekit_wizard.sh
```

#### 3. Second run: sign and extract

The wizard verifies that the temporary settings are active in the running system. In **Keychain Access**, copy the complete name of your valid **Apple Development** certificate into the certificate-name prompt. Confirm signing and extraction when asked.

The helper reads only the HomeKit pairing access group and saves its output privately as `~/HomePodSensorLink-Export/homekit-keys.txt`. It does not change HomeKit keychain records or accessory pairings. Keys are not printed to the terminal.

Follow the displayed restoration instructions immediately, including if extraction fails or is cancelled: restore the original boot arguments in normal macOS, return to Recovery to enable SIP, then restart. Keep the private working folder and its saved settings until restoration is verified.

#### 4. Third run: create the JSON automatically

Rerun the same wizard command after restoration. It checks SIP, the original boot arguments and the running kernel before reading the private dump.

The wizard automatically parses the extracted keys. If multiple records exist, choose controller identities and paired accessories by **menu number**; only identifiers are displayed. A sole record is selected automatically. Select only the records for the intended HomePods, with up to three controller identities and 64 accessories. If a record cannot be identified, stop rather than guess. You do not copy or type individual keys.

It writes the selected records to a private `homepod-import-….json` file and leaves its exact path visible on the final screen. The JSON is synced and read back before the temporary key dump is deleted. Failed writes or verification keep the dump. If cleanup is interrupted, rerunning the wizard verifies and reuses the recorded JSON and retries cleanup; changed files or unsafe permissions stop cleanup.

Signing certificates and the original HomeKit keychain records are retained.

#### 5. Import and clean up

The generated JSON is ready for the shared [Home Assistant import steps](#import-into-home-assistant) below. Use the file path shown on the wizard's final screen. After setup succeeds, follow the cleanup instructions there.

#### Restoration and failures

To display the saved restoration instructions at any time after the original settings have been recorded, run from the same checkout:

```sh
bash scripts/macos_homekit_wizard.sh --restore
```

This prints the instructions; you perform the privileged commands and restarts yourself. Restore protections even if extraction fails. Do not delete the private working folder before restoration is verified, or overwrite unrelated boot arguments.

Missing, malformed or conflicting records stop automatic conversion. No JSON is created from an invalid dump. Retain any files needed for recovery privately and report only OS/application versions, record counts and controlled error messages.

## Windows

### irestore on Windows

Use [irestore v0.4.0](https://github.com/dnicolson/irestore/releases/tag/v0.4.0) to export readable keychain records from an encrypted local iPhone/iPad backup. It is free and open source.

> **Experimental:** the Windows downloads and key export format have been checked against the tool's source. Native JSON import has passed automated synthetic tests; real-backup extraction, end-to-end macOS/Windows use and HomePod authentication have not been verified. Some backup formats and device-bound records cannot be read by this version.

**You need:** an iPhone/iPad with access to the intended HomePods, its cable, Apple's **Apple Devices** app or **iTunes**, the encrypted backup password, and irestore **v0.4.0**. No Mac, paid tools or Python installation are required.

<a id="1-download-the-matching-irestore-build"></a>

#### 1. Download irestore for Windows

From the [v0.4.0 release](https://github.com/dnicolson/irestore/releases/tag/v0.4.0), download the archive matching your PC and `checksums.txt`:

| Windows computer | Archive |
|---|---|
| Intel/AMD 64-bit | `irestore_0.4.0_windows_amd64.tar.gz` |
| ARM64 | `irestore_0.4.0_windows_arm64.tar.gz` |
| 32-bit | `irestore_0.4.0_windows_386.tar.gz` |

In PowerShell, compare `Get-FileHash "C:\path\to\archive.tar.gz" -Algorithm SHA256` with the matching entry in `checksums.txt`. Stop if they differ.

Extract the archive to a local folder. Windows 11 can extract it in File Explorer; if your Windows version cannot, use `tar -xzf "C:\path\to\archive.tar.gz"` from a folder you choose. Keep normal Windows security checks enabled; stop if the executable is blocked rather than disabling protections.

<a id="2-create-and-locate-the-encrypted-backup"></a>

#### 2. Create and locate the backup on your PC

1. Open Apple's **Apple Devices** app, or **iTunes** if that is what you use for backups.
2. Open **Home** on your iPhone/iPad and confirm access to the intended HomePods. Connect and unlock it, then complete the normal **Trust** prompt if shown.
3. Select the device, then **General** in Apple Devices or **Summary** in iTunes. Choose to back up all device data to this computer.
4. Enable **Encrypt local backup**, retain the password, and choose **Back Up Now**. An existing encrypted backup requires its existing password.
5. Check the completed backup's timestamp. Open **Manage Backups** and use **Show in Explorer** if available. Otherwise, check `%USERPROFILE%\Apple\MobileSync\Backup` for Apple Devices/Microsoft Store iTunes, or `%APPDATA%\Apple Computer\MobileSync\Backup` for traditional iTunes.

Choose the individual device-backup folder containing **`Manifest.plist`**, **`Manifest.db`**, **`Info.plist`** and the numbered subfolders. Supply that folder to irestore, not its parent `Backup` folder. This procedure needs a local encrypted backup, not an iCloud backup.

[Apple's Windows backup instructions](https://support.apple.com/en-us/108967) · [Locate local backups](https://support.apple.com/en-us/108809).

<a id="3-export-into-a-private-working-folder"></a>

#### 3. Export in Windows PowerShell

The raw dump can contain passwords and keys unrelated to HomeKit. Use a new local folder outside OneDrive, shared folders and repositories. Check **Properties → Security** to ensure other ordinary users cannot read it; a file's Unix-style mode does not restrict Windows access.

The commands suppress standard output because stock irestore prints sensitive derived backup keys there. Keep the terminal private and do not record or share its output. If parsing fails, irestore can also create a sensitive **`failed.bin`** in the working folder.

Create a new working folder. Use a new folder name for a retry; do not reuse an old dump:

```powershell
$work = Join-Path $env:LOCALAPPDATA "HomePodSensorLink-irestore"
New-Item -ItemType Directory -Path $work -ErrorAction Stop
Set-Location -LiteralPath $work
```

Check the folder's access permissions. Replace both example paths with the extracted executable and the individual backup folder:

```powershell
& "C:\path\to\irestore.exe" "C:\path\to\device-backup-folder" dumpkeys "$work\keychain.json" > $null
if ($LASTEXITCODE -ne 0) { throw "Extraction failed. Keep the working folder private; do not import its output." }
```

Enter the **backup encryption password** at the hidden prompt. Do not put it in the command or use your Apple Account password. Wait for completion. If extraction reports an error, stops unexpectedly or does not create a non-empty `keychain.json`, stop here. Keep failures private; do not upload the dump or `failed.bin`.

These commands are for **v0.4.0**, which takes the backup folder as its first argument. Do not substitute a device name or add a `-path` option. [Reviewed command implementation](https://github.com/dnicolson/irestore/blob/7ae67e2e6e43e477c445d4a942c3c6a84f5f8032/cmd/irestore/irestore.go#L768).

<a id="windows-irestore-export-format"></a>

#### 4. Import the Windows export directly

Open **`keychain.json`** in a local text editor, select all and copy it. From your local HA administrator session over HTTPS, choose **Paste a CSV or JSON export** in HomePod Sensor Link and paste the entire file unchanged. No converter, Python script or manual Base64 decoding is needed. See [native irestore import, availability and limits](#4-import-keychainjson-directly), then the shared [Home Assistant import steps](#import-into-home-assistant).

After successful setup, delete **`keychain.json`**, any **`failed.bin`**, unnecessary copies and the working folder, or retain them only in secure encrypted storage. Clear the clipboard and keep the original backup encrypted.

If records are missing or irestore rejects the backup, stop. Missing export records do not prove the pairing is absent. Report only the operating-system/tool versions and a reviewed error description; do not include terminal recordings or credential files.

<a id="4-keep-the-export-private"></a>
<a id="4-import-keychainjson-directly"></a>

## Native irestore JSON import

**Availability:** direct import requires an integration build containing native irestore v0.4.0 JSON support. This addition is currently unreleased; earlier builds reject the raw dump. Documentation publication does not install or release the integration.

The parser was checked against [irestore v0.4.0's implementation](https://github.com/dnicolson/irestore/blob/7ae67e2e6e43e477c445d4a942c3c6a84f5f8032/cmd/irestore/irestore.go) and passed automated tests with synthetic fixtures for binary keys, both attribute encodings, malformed input, device selection and credential lifecycle. Real-backup extraction and HomePod access remain unverified.

The importer reads only non-deleted records in the top-level **`General`** array whose **`agrp`** is exactly **`com.apple.hap.pairing`**. It uses **`_fieldOrder`** and **`_fieldTypes`** to decode string and byte attributes, including **`acct`** and **`agrp`**, and preserves account identifiers exactly. Binary **`v_Data`** is Base64: a 64-byte controller value contains its 32-byte public key followed by its 32-byte private seed; a 32-byte accessory value contains its public key. Leave the exported values and metadata unchanged.

Other groups and keychain categories are discarded. The complete dump and unrelated credentials are never saved in configuration entries, protected credential storage, logs, diagnostics or retained flow state. Only normalized HAP credentials are staged in memory; after device selection, the existing identity, key-pair, administrator-permission and conflict checks decide which credentials can enter the selected devices' protected records. Cancelling the flow clears its staged credentials. Importing a dump does not select every accessory or bypass pairing verification.

The raw irestore JSON limit is **2 MiB of UTF-8 input**. Other supported CSV/JSON exports retain their **128 KiB** limit. Existing limits of at most **64 controller records and 64 accessory records** still apply before duplicate normalization; matching retains its existing limit of three controller candidates per device. Oversized input, malformed metadata/Base64, incomplete keys and conflicting duplicates are rejected, never truncated. If your export exceeds a limit, use a selected HAP export from another documented route; do not truncate the dump or guess an encoding.

The input allowance was checked against **Home Assistant 2026.11.0**: its [text selector](https://github.com/home-assistant/core/blob/2026.11.0/homeassistant/helpers/selector.py) adds no string length cap, and its [HTTP server](https://github.com/home-assistant/core/blob/2026.11.0/homeassistant/components/http/server.py) accepts requests up to 16 MiB. The 2 MiB input cap leaves room for JSON request escaping and the form envelope. A reverse proxy may impose a lower limit.

Keep the raw dump private even though unrelated credentials are discarded during import. Never upload it to an issue, paste it into a support chat or include it in screenshots. After successful setup, delete **`keychain.json`**, any **`failed.bin`**, unnecessary copies and the working folder, or retain them only in secure encrypted storage. Clear the clipboard and keep the original backup encrypted.

## Check the exported fields

**iPhone Backup Explorer:** check the selected CSV before importing. **macOS extraction wizard:** the generated JSON is ready to import. For irestore, paste `keychain.json` unchanged using the [macOS](#macos-irestore-export-format) or [Windows](#windows-irestore-export-format) instructions; do not convert its Base64 values to the CSV fields below. Raw helper text is not an HA import format.

CSV headers must include `Account`, `Password` and `App / Group`. Each row's group must be `com.apple.hap.pairing`.

| Record | Account | Password |
|---|---|---|
| Controller identity | `iOSPairingId` | 128 hexadecimal characters: public key followed by the 64-character private seed, without a separator |
| Paired accessory | `AccessoryPairingID` | 64-character public key (`AccessoryLTPK`) |

For typed JSON/manual entry, provide `iOSPairingId`, `iOSDeviceLTSK` (private seed), `AccessoryPairingID` and `AccessoryLTPK`. Optional `iOSDeviceLTPK` must match the derived public key. Keep identifiers exactly as exported. [Accepted JSON format](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Getting-Started#accepted-credential-formats), [field reference](https://github.com/pseudorandomuser/KeychainKit#extract-information-from-dump).

**Stop if selected CSV/manual fields are missing, blank or show `N bytes (binary)`.** These formats require the hexadecimal key values described above. Native irestore JSON instead contains Base64 binary values and its original type metadata; import that file unchanged.

## Import into Home Assistant

**All methods finish here.** Use your selected HAP CSV/JSON, the wizard's JSON output, or irestore's complete `keychain.json`. Use HTTPS to protect credentials in transit.

1. Add **HomePod Sensor Link**, or use **Reconfigure → Add or import devices** on the existing entry. Select your HomePods.
2. From a **local HA administrator session**, choose **Paste a CSV or JSON export** and paste the file’s contents unchanged (up to 2 MiB for irestore JSON, 128 KiB for other exports), or choose **Enter controller credentials** for the masked private-key form.
3. Submit the native form. HA checks identities, key pairs, pins and permissions. Confirm fresh temperature/humidity readings; follow [setup and retry guidance](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Getting-Started) if incomplete.

### Clean up after successful setup

After setup succeeds and fresh readings appear, **delete the JSON/export file or move it to secure encrypted storage**. Clear copied credentials from the clipboard, remove unnecessary export copies and keep backups protected. Never share keys, exports, backups, identifiers, the wizard's private working folder or unreviewed logs.

If blocked, report only application/OS versions, record counts and the integration's controlled error code.
