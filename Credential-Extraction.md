<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Credential-Extraction-dark.jpg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Credential-Extraction-light.jpg">
  <img alt="HomePod Sensor Link — Credential Extraction" src="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Credential-Extraction-light.jpg" width="1800">
</picture>

# Controller-key extraction

Prepare controller credentials on your own device, then import selected HAP records or a native irestore keychain JSON export into Home Assistant.

<a id="choose-your-route"></a>
<a id="choose-an-option"></a>
<a id="choose-your-platform"></a>
<a id="option-1-export-from-an-encrypted-iphoneipad-backup"></a>
<a id="option-2-export-from-an-encrypted-iphoneipad-backup"></a>
<a id="macos-and-windows-irestore"></a>

## Choose an option

Choose the method for your computer. Each option has its own complete section below. All tools listed here are free.

| Option | Platform | Method |
|---|---|---|
| 1 | macOS | [irestore](#option-1-irestore-macos) |
| 2 | Windows | [irestore](#option-2-irestore-windows) |
| 3 | macOS | [Direct extraction wizard](#option-3-direct-extraction-wizard-macos) |

<a id="macos"></a>
<a id="irestore-on-macos"></a>
<a id="macos-iphone-backup-explorer"></a>
<a id="iphone-backup-explorer-recommended"></a>
<a id="option-1-iphone-backup-explorer-macos"></a>

## Option 1: irestore (macOS)

> [!NOTE]
> **Recommended starting point for macOS.** This method is experimental and uses an encrypted local iPhone or iPad backup.

iPhone Backup Explorer v1.4.4 can export binary HomeKit keys as text such as `64 bytes (binary)` or `32 bytes (binary)` in the CSV's `Password` column. Those rows contain only byte counts. If you already made an encrypted local backup, use that backup with irestore to generate a fresh export. [Issue #30](https://github.com/barneyonline/ha-homepod-sensor-link/issues/30)

### Before starting on macOS

- [ ] An iPhone or iPad with access to the intended HomePods
- [ ] A cable to connect it to your Mac
- [ ] The encryption password for the local backup
- [ ] [irestore v0.4.0](https://github.com/dnicolson/irestore/releases/tag/v0.4.0)

### 1. Download irestore for macOS

Open **Terminal** from **Applications → Utilities** or search for it in Spotlight. Paste the entire block below and press Return. It downloads the matching [irestore v0.4.0 release files](https://github.com/dnicolson/irestore/releases/tag/v0.4.0), checks the archive's SHA-256, and extracts the `irestore` executable into a new folder in Downloads.

```sh
(
  set -e
  case "$(uname -m)" in
    arm64) mac_arch=arm64 ;;
    x86_64) mac_arch=amd64 ;;
    *) printf 'This Mac architecture is unsupported.\n' >&2; exit 1 ;;
  esac
  umask 077
  install_dir=$(mktemp -d "$HOME/Downloads/irestore-0.4.0.XXXXXX")
  cd "$install_dir"
  irestore_release=https://github.com/dnicolson/irestore/releases/download/v0.4.0
  irestore_archive="irestore_0.4.0_darwin_${mac_arch}.tar.gz"
  curl -fsSL --proto '=https' --proto-redir '=https' -o checksums.txt "$irestore_release/checksums.txt"
  curl -fsSL --proto '=https' --proto-redir '=https' -o "$irestore_archive" "$irestore_release/$irestore_archive"
  awk -v name="$irestore_archive" '$2 == name { print }' checksums.txt | shasum -a 256 -c
  tar -xzf "$irestore_archive" irestore
  ./irestore
  open "$install_dir"
)
```

Look for `OK` after the archive name and `Usage:` from irestore. Finder opens the folder containing the executable. Keep it handy for step 3. If the checksum fails, download a fresh copy from the release page.

<a id="ios-create-an-encrypted-backup"></a>
<a id="1-create-an-encrypted-local-backup"></a>

### 2. Create and locate the backup on your Mac

If you already have an encrypted local backup of this iPhone or iPad, locate it with **Manage Backups** or Finder's **Go to Folder** at `~/Library/Application Support/MobileSync/Backup/`. To create a backup, follow these steps.

1. Open **Home** on your iPhone or iPad and confirm access to the intended HomePods.
2. Connect it to your Mac by cable. Unlock it and complete the **Trust** prompt if shown.
3. In **Finder**, select the device → **General**. Choose to back up all device data to this Mac.
4. Enable **Encrypt local backup**, retain its password, and select **Back Up Now**. An existing encrypted backup needs its existing password.
5. Open **Manage Backups**, check the timestamp and lock icon, then right-click the backup and choose **Show in Finder**.

Use the individual backup folder containing `Manifest.plist`, `Manifest.db`, `Info.plist` and the numbered subfolders. If Terminal cannot read the backup folder, use Finder to copy it to a private local folder outside iCloud Drive and use the copy. [Apple's Mac backup instructions](https://support.apple.com/en-us/108796) · [Locate local backups](https://support.apple.com/en-us/108809)

<a id="macos-export-from-the-ios-backup"></a>
<a id="2-export-the-selected-homekit-records-on-the-mac"></a>

### 3. Export in macOS Terminal

Have both Finder locations handy. Use the extracted `irestore` file from step 1 and the individual backup folder from **Show in Finder** in step 2.

1. In Terminal, type `irestore_bin=` with no space after `=`. Drag the extracted `irestore` file onto that Terminal line, then press Return.
2. In the same Terminal window, type `backup_dir=` with no space after `=`. Drag the individual backup folder onto the line, then press Return. Terminal inserts the paths with spaces escaped. [Drag items into Terminal](https://support.apple.com/guide/terminal/drag-items-into-a-terminal-window-trml106/mac)
3. Paste this entire block and press Return.

   ```sh
   (
     if [ ! -x "${irestore_bin:-}" ]; then
       printf 'Choose the extracted irestore executable in step 1 above.\n' >&2
       exit 1
     fi
     if [ -z "${backup_dir:-}" ] || [ ! -f "$backup_dir/Manifest.plist" ] ||
        [ ! -f "$backup_dir/Manifest.db" ]; then
       printf 'Choose the individual backup folder from Show in Finder.\n' >&2
       exit 1
     fi
     if [ "$(plutil -extract IsEncrypted raw -o - "$backup_dir/Manifest.plist")" != true ]; then
       printf 'Choose a readable encrypted local backup.\n' >&2
       exit 1
     fi
     umask 077
     export_dir=$(mktemp -d "$HOME/HomePodSensorLink-irestore.XXXXXX") || exit 1
     cd "$export_dir" || exit 1
     if "$irestore_bin" "$backup_dir" dumpkeys keychain.json > /dev/null &&
        [ -s keychain.json ]; then
       printf '\nExport saved to %s/keychain.json\n' "$export_dir"
       open "$export_dir"
     else
       printf '\nExtraction failed. Keep %s private.\n' "$export_dir" >&2
       exit 1
     fi
   )
   ```

4. When Terminal shows `Backup Password:`, type the **backup encryption password** and press Return. Terminal keeps your typing hidden. If the password is rejected, rerun the export block with the password used for that backup.
5. When Terminal prints `Export saved to`, Finder opens the private folder with `keychain.json`. [Make a reduced copy for Home Assistant](#import-selected-records-from-irestore).

The original export, partial files and any `failed.bin` can contain sensitive data. Keep them in the private folder. [irestore v0.4.0 command source](https://github.com/dnicolson/irestore/blob/7ae67e2e6e43e477c445d4a942c3c6a84f5f8032/cmd/irestore/irestore.go#L768)

<a id="windows"></a>
<a id="irestore-on-windows"></a>
<a id="option-3-irestore-windows"></a>

## Option 2: irestore (Windows)

> [!NOTE]
> **Recommended for Windows.** This method is experimental.

Use [irestore v0.4.0](https://github.com/dnicolson/irestore/releases/tag/v0.4.0) to export readable keychain records from an encrypted local iPhone/iPad backup. It is free and open source.

### Before starting on Windows

- [ ] An iPhone or iPad with access to the intended HomePods
- [ ] A cable to connect it to your PC
- [ ] Apple’s **Apple Devices** app or **iTunes**
- [ ] The password, if you’re using an existing encrypted local backup
- [ ] irestore **v0.4.0**

<a id="1-download-the-matching-irestore-build"></a>

### 1. Download irestore for Windows

From the [v0.4.0 release](https://github.com/dnicolson/irestore/releases/tag/v0.4.0), download the archive matching your PC.

Extract the archive to a local folder. Windows 11 can extract it in File Explorer; if your Windows version cannot, use `tar -xzf "C:\path\to\archive.tar.gz"` from a folder you choose.

<a id="2-create-and-locate-the-encrypted-backup"></a>

### 2. Create and locate the backup on your PC

1. Open Apple's **Apple Devices** app, or **iTunes** if that is what you use for backups.
2. Open **Home** on your iPhone/iPad and confirm access to the intended HomePods. Connect and unlock it, then complete the normal **Trust** prompt if shown.
3. Select the device, then **General** in Apple Devices or **Summary** in iTunes. Choose to back up all device data to this computer.
4. Enable **Encrypt local backup**, retain the password, and choose **Back Up Now**. An existing encrypted backup requires its existing password.
5. Check the completed backup's timestamp. Open **Manage Backups** and use **Show in Explorer** if available. Otherwise, check `%USERPROFILE%\Apple\MobileSync\Backup` for Apple Devices/Microsoft Store iTunes, or `%APPDATA%\Apple Computer\MobileSync\Backup` for traditional iTunes.

Choose the individual device-backup folder containing **`Manifest.plist`**, **`Manifest.db`**, **`Info.plist`** and the numbered subfolders. Supply that folder to irestore, not its parent `Backup` folder.

[Apple's Windows backup instructions](https://support.apple.com/en-us/108967) · [Locate local backups](https://support.apple.com/en-us/108809).

<a id="3-export-into-a-private-working-folder"></a>

### 3. Export in Windows PowerShell

The raw dump can contain passwords and keys unrelated to HomeKit. Use a new local folder outside OneDrive, shared folders and repositories.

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

Enter the **backup encryption password** at the hidden prompt. Wait for completion. If extraction reports an error, stops unexpectedly or does not create a non-empty `keychain.json`, stop here. Keep failures private; do not upload the dump or `failed.bin`.

These commands are for **v0.4.0**, which takes the backup folder as its first argument. Do not substitute a device name or add a `-path` option. [Reviewed command implementation](https://github.com/dnicolson/irestore/blob/7ae67e2e6e43e477c445d4a942c3c6a84f5f8032/cmd/irestore/irestore.go#L768).

Once you’ve saved `keychain.json`, [continue to Home Assistant import](#import-into-home-assistant).

<a id="macos-guided-extraction-wizard"></a>
<a id="option-3-use-the-macos-extraction-wizard"></a>
<a id="option-2-use-the-macos-extraction-wizard"></a>
<a id="direct-extraction-wizard-advanced"></a>
<a id="option-2-direct-extraction-wizard-macos"></a>

## Option 3: direct extraction wizard (macOS)

**Advanced, experimental alternative for direct extraction from an Apple silicon Mac.**

Run the wizard on the Mac signed into the Apple Account that manages your HomePods. The HomePods must be visible in **Home**.

> **Security changes required:** this route temporarily requires you to disable **System Integrity Protection (SIP)** and **Apple Mobile File Integrity (AMFI)**. The wizard prints the commands and checks the results; security changes and restarts remain manual.

### Before starting

- [ ] Use an **Apple silicon Mac** and a native Terminal session, without Rosetta or running the wizard with `sudo`.
- [ ] Install **[Xcode](https://developer.apple.com/xcode/resources/) or its [Command Line Tools](https://developer.apple.com/documentation/xcode/installing-the-command-line-tools)**, plus **[Python 3.9 or newer](https://docs.python.org/3/using/mac.html#installation-steps)**.
- [ ] Have a valid **Apple Development** signing certificate. To create one in Xcode, open **Settings → Accounts → Manage Certificates → + → Apple Development**. Keep normal certificate trust checks enabled.
- [ ] Keep the export folder outside iCloud Drive, shared folders and Git repositories. Leave it in place on the same Mac until restoration is verified.

### 1. Download and start

In Terminal, from a local folder outside cloud-synchronised/shared storage:

```sh
git clone https://github.com/barneyonline/ha-homepod-sensor-link.git
cd ha-homepod-sensor-link
bash scripts/macos_homekit_wizard.sh
```

Run `bash scripts/macos_homekit_wizard.sh --help` to see the command summary without starting extraction.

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

### Restoration and failures

To display the saved restoration instructions at any time after the original settings have been recorded, run from the same checkout:

```sh
bash scripts/macos_homekit_wizard.sh --restore
```

This prints the instructions; you perform the privileged commands and restarts yourself. Restore protections even if extraction fails. Do not delete the private working folder before restoration is verified, or overwrite unrelated boot arguments.

Once the wizard has verified restoration and created the JSON file, [continue to Home Assistant import](#import-into-home-assistant).

<a id="windows-irestore-export-format"></a>
<a id="macos-irestore-export-format"></a>
<a id="4-keep-the-export-private"></a>
<a id="4-import-keychainjson-directly"></a>
<a id="native-irestore-json-import"></a>

## Import into Home Assistant

**All methods finish here.** Use irestore's `keychain.json` or a [selected-record copy](#import-selected-records-from-irestore), the wizard's JSON output, or a selected HAP CSV/JSON export containing the actual key values.

1. Add **HomePod Sensor Link**, or use **Reconfigure → Add or import devices** on the existing entry. Select your HomePods.
2. From a **local HA administrator session**, choose **Paste a CSV or JSON export** and paste the file’s contents unchanged within the limit shown on the form, or choose **Enter controller credentials** for the masked private-key form.
3. Submit the form. The integration matches accessory records to the HomePods you selected and checks the controller's permissions. Confirm fresh temperature and humidity readings, and follow [setup and retry guidance](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Getting-Started) if incomplete.

### Import selected records from irestore

The limit for irestore JSON is **2 MiB in HomePod Sensor Link v1.3.0**. HomePod Sensor Link **v1.3.1** raises it to **6 MiB**. Other CSV and JSON formats have a 128 KiB limit. All limits measure UTF-8 bytes.

If the full `keychain.json` exceeds the limit or fails to import, make a smaller local copy and use the same **Paste a CSV or JSON export** form.

### Reduce the export with the local tool

Run this command with Python 3 from a HomePod Sensor Link v1.3.1 or newer source checkout. Replace the example path with the path to your **original** irestore export.

```sh
python3 scripts/reduce_irestore_export.py "/path/to/keychain.json"
```

On Windows, run the same command with `py -3` in place of `python3` and use your Windows path. Keep the source file in the private local folder used for irestore. The tool writes a new `homepod-irestore-….json` file beside it. Open the new file locally and paste its contents into Home Assistant.

### Reduce the export in a text editor

1. In a local text editor, create a new private file starting with `{"General":[]}`. Copy entire objects from the original file's `General` array into the new array. Put commas between objects and close the array and object with `]}` after the final record.
2. Keep records whose `agrp` is `com.apple.hap.pairing`, or `Y29tLmFwcGxlLmhhcC5wYWlyaW5n` when the declared type for `agrp` is `[]uint8`. Keep the live **HomeKit Pairing Identity** or **HomeKit Pairing Identity Backup** records and the **Paired HomeKit Accessory** records for your HomePods. A controller record can carry the description **Backup of identity used to pair with HomeKit accessories**. The integration uses the record's declared fields and validates the key pair. Leave out deleted records (`tomb` set to `1`) and **BTLE HomeKit Accessory Identifier** rows. If you are unsure which paired accessory row matches a selected HomePod, keep the candidates so the integration can match them.
3. Preserve every field of each copied object, including `_fieldOrder` and `_fieldTypes`. Paste the entire smaller JSON file into the form and submit it. If the form says **The export could not be read**, check the `General` wrapper and commas, or run the local reducer on the original export to create a fresh copy.

If you already have the individual values, **Enter controller credentials** accepts the controller identifier and its 64-character hexadecimal private key. For a new HomePod, also supply its accessory identifier and 64-character hexadecimal public key.

### Clean up after successful setup

After setup succeeds and fresh readings appear, **delete the JSON/export file or move it to secure encrypted storage**. Clear copied credentials from the clipboard, remove unnecessary export copies and keep backups protected. Never share keys, exports, backups, identifiers, the wizard's private working folder or unreviewed logs.

If blocked, report only application/OS versions, record counts and the integration's controlled error code.
