<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Credential-Extraction-dark.jpg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Credential-Extraction-light.jpg">
  <img alt="HomePod Sensor Link — Credential Extraction" src="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Credential-Extraction-light.jpg" width="1800">
</picture>

# Controller-key extraction

Start with an encrypted local backup of an iPhone or iPad that an administrator uses for the intended Apple Home. Export the keychain with irestore, reduce it on your computer, then paste the smaller file into Home Assistant.

Already have `keychain.json`? [Prepare your import](#prepare-your-import). If you have a selected HAP export, [skip to import](#import-into-home-assistant).

<a id="choose-your-route"></a>
<a id="choose-an-option"></a>
<a id="choose-your-platform"></a>
<a id="option-1-export-from-an-encrypted-iphoneipad-backup"></a>
<a id="option-2-export-from-an-encrypted-iphoneipad-backup"></a>
<a id="macos-and-windows-irestore"></a>

## Choose an option

Choose your computer below. Both backup methods leave your Mac or PC security settings unchanged.

| Option | Platform | Method |
|---|---|---|
| [1](#option-1-irestore-macos) | macOS | irestore |
| [2](#option-2-irestore-windows) | Windows | irestore |


<a id="macos"></a>
<a id="irestore-on-macos"></a>
<a id="macos-iphone-backup-explorer"></a>
<a id="iphone-backup-explorer-recommended"></a>
<a id="option-1-iphone-backup-explorer-macos"></a>

## Option 1: irestore (macOS)

> [!NOTE]
> **Recommended starting point for macOS.**

### Before starting on macOS

- [ ] An iPhone or iPad with administrator access to the intended Apple Home
- [ ] A cable to connect it to your Mac
- [ ] The encryption password for the local backup
- [ ] [irestore](https://github.com/dnicolson/irestore/releases) (the commands below use v0.4.0)

### 1. Download irestore for macOS

Open **Terminal** from **Applications → Utilities** or search for it in Spotlight. Paste the entire block below and press Return. It downloads the matching v0.4.0 files from [irestore releases](https://github.com/dnicolson/irestore/releases), checks the archive's SHA-256, and extracts the `irestore` executable into a new folder in Downloads.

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
5. When Terminal prints `Export saved to`, Finder opens the private folder with `keychain.json`. [Prepare your import](#prepare-your-import).

The original export, partial files and any `failed.bin` can contain sensitive data. Keep them in the private folder. [irestore command source](https://github.com/dnicolson/irestore/blob/7ae67e2e6e43e477c445d4a942c3c6a84f5f8032/cmd/irestore/irestore.go#L768)

<a id="windows"></a>
<a id="irestore-on-windows"></a>
<a id="option-3-irestore-windows"></a>

## Option 2: irestore (Windows)

> [!NOTE]
> **Recommended for Windows.**

### Before starting on Windows

- [ ] An iPhone or iPad with administrator access to the intended Apple Home
- [ ] A cable to connect it to your PC
- [ ] Apple’s **Apple Devices** app or **iTunes**
- [ ] The password, if you’re using an existing encrypted local backup
- [ ] irestore **v0.4.0**

<a id="1-download-the-matching-irestore-build"></a>

### 1. Download irestore for Windows

On the [irestore releases page](https://github.com/dnicolson/irestore/releases), find v0.4.0 and download the archive matching your PC.

Extract the archive to a local folder. Use File Explorer if it supports the archive, or run `tar -xzf "C:\path\to\archive.tar.gz"` from a folder you choose.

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

Once you’ve saved `keychain.json`, [prepare your import](#prepare-your-import).

## Prepare your import

1. Keep the original `keychain.json` in a private local folder. It can contain passwords and other unrelated data.
2. [Reduce the export locally](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Troubleshooting-and-Support#reduce-an-irestore-export). Use the new `homepod-irestore-….json` file named by the tool. If the tool stops, [check the message](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Troubleshooting-and-Support#check-the-result) before trying another backup.
3. [Continue to Home Assistant import](#import-into-home-assistant).

## Missing controller credentials

HomePod Sensor Link requires a HomeKit controller identity and the accessory public key for each HomePod.

If your export contains only paired accessory records, you can [recover using another encrypted backup](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Troubleshooting-and-Support#recover-using-another-encrypted-backup).

<a id="windows-irestore-export-format"></a>
<a id="macos-irestore-export-format"></a>
<a id="4-keep-the-export-private"></a>
<a id="4-import-keychainjson-directly"></a>
<a id="native-irestore-json-import"></a>

## Import into Home Assistant

Before you start, check that you have

- [ ] A reduced irestore file or selected HAP records with a controller identity and an accessory key for each new HomePod
- [ ] A local Home Assistant administrator session over HTTPS
- [ ] HomePods that are powered on and reachable from Home Assistant

Follow the [guided setup in Home Assistant](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Getting-Started#guided-flow) and choose **Paste a CSV or JSON export**. Open the prepared file in a local text editor, paste its entire contents into **CSV or JSON export** and submit. The text is visible while you edit it.

### Import selected records from irestore

Use the [smaller file you prepared](#prepare-your-import). Home Assistant checks which HomePods match the records and verifies access. If only some succeed, keep those devices and retry the others with an updated export.
