<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Credential-Extraction-dark.jpg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Credential-Extraction-light.jpg">
  <img alt="HomePod Sensor Link — Credential Extraction" src="https://raw.githubusercontent.com/wiki/barneyonline/ha-homepod-sensor-link/images/Credential-Extraction-light.jpg" width="1800">
</picture>

# Controller-key extraction

Prepare controller credentials on your own device, then import the selected records into Home Assistant.

## Choose your route

| Starting point | Route |
|---|---|
| iPhone/iPad | Create an encrypted backup, then export selected records on a Mac running macOS 14+. |
| Existing authorised macOS export | Check its fields below, then import into HA. |
| Mac only | Extract the selected HomeKit keys with KeychainKit, then enter them in HA. |

You need a trusted administrator controller identity. A HomeKit QR/setup code cannot replace it; HA verifies administrator permission.

## iOS: create an encrypted backup

1. Open **Home** on your iPhone/iPad and confirm access to the intended HomePods.
2. Connect it to your Mac by cable. Unlock it and complete the normal **Trust** prompt if shown.
3. In **Finder**, select the device → **General**. Choose to back up all device data to this Mac.
4. Enable **Encrypt local backup**, retain its password, and select **Back Up Now**. An existing encrypted backup needs its existing password.
5. After completion, open **Manage Backups** and check the timestamp and lock icon.

Continue on the Mac. This procedure needs a local encrypted backup, not an iCloud backup. [Apple backup steps](https://support.apple.com/en-us/108796), [encryption guidance](https://support.apple.com/en-ie/108353).

## macOS: export from the iOS backup

Use [iPhone Backup Explorer V1.4.4](https://github.com/dripster82/IphoneBackupExplorer/releases/tag/V1.4.4), requiring macOS 14+. It reads the backup, not the Mac's own keychain.

1. Obtain the linked author release. Keep normal macOS security checks enabled; stop if opening it requires a bypass.
2. Use **Open Backup Folder…** or **Choose Backups Folder…** to select the backup. Use the folder picker instead of broad Full Disk Access.
3. Select the encrypted backup and enter its password in the application, never in HA.
4. Open **Passwords → Options → Show system items**. Search for `com.apple.hap.pairing` and expand **System Items** if needed.
5. Select only the matching **HomeKit Pairing Identity** and **Paired HomeKit Accessory** rows for your selected HomePods.
6. Choose **Export → Export Selected** and save the CSV locally. Do not export unrelated passwords or whole sections.

[Folder-picker instructions](https://github.com/dripster82/IphoneBackupExplorer/blob/V1.4.4/README.md#full-disk-access) · [Selection/export controls](https://github.com/dripster82/IphoneBackupExplorer/blob/V1.4.4/Sources/Views/KeychainListView.swift).

## macOS: extract directly with KeychainKit

Use an Apple silicon Mac signed into the Apple Account that manages the HomePods, with the devices visible in **Home**. This route temporarily disables **System Integrity Protection (SIP)** and **Apple Mobile File Integrity (AMFI)**. Restore both immediately after extraction, even if extraction fails. Keep the export folder outside iCloud Drive, shared folders and Git repositories.

### 1. Prepare and build with protections enabled

1. Install the full **Xcode** application and open it to finish its initial setup.
2. In **Xcode → Settings → Accounts**, add your Apple Account. Open **Manage Certificates → + → Apple Development**. Use a certificate with normal valid trust; do not override certificate checks.
3. In Terminal, create a new private folder and fetch the pinned KeychainKit source:

   ```sh
   umask 077
   mkdir -m 700 "$HOME/HomePodSensorLink-Export"
   cd "$HOME/HomePodSensorLink-Export"
   git clone https://github.com/pseudorandomuser/KeychainKit.git
   cd KeychainKit
   git checkout --detach a2e668c2b7ec5fbaeea431dc47e7e0b6c73da605
   ```

4. Switch the downloaded package's dependency URLs to HTTPS, then build. This changes only that local checkout:

   ```sh
   sed -i '' 's|git@github.com:pvieito/|https://github.com/pvieito/|g' Package.swift
   DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer swift build
   ```

   The build needs access to the author's **FoundationKit**, **LoggerKit** and **CodeSignKit** repositories. If Swift reports **repository not found**, missing dependencies or a build error, stop here with protections enabled. Obtain the required dependencies from the tool's maintainer before continuing; disabling SIP/AMFI cannot fix a download or compile failure.

5. Save the existing boot arguments and check that SIP is enabled:

   ```sh
   cd "$HOME/HomePodSensorLink-Export"
   nvram -x boot-args > boot-args-before.plist
   csrutil status
   ```

   If `boot-args` does not exist, note **originally absent**; the empty output file is not a usable backup. Stop on any other read error. If boot arguments already disable AMFI, or the Mac has a managed/custom security policy, resolve that configuration before using this procedure.

### 2. Temporarily allow key access

1. Shut down and start **macOS Recovery**. On Apple silicon, hold the power button until startup options appear, then choose **Options → Continue** and authenticate.
2. Open **Utilities → Terminal** in Recovery, run the following, and follow any confirmation prompts:

   ```sh
   csrutil disable
   reboot
   ```

3. Back in normal macOS, use **one** command below. If `boot-args` existed, append the temporary argument while preserving its existing contents:

   ```sh
   sudo nvram 'boot-args+= amfi_get_out_of_my_way=0x1'
   ```

   If `boot-args` was **originally absent**, create it instead:

   ```sh
   sudo nvram 'boot-args=amfi_get_out_of_my_way=0x1'
   ```

4. Restart the Mac before extracting.

### 3. Extract only the HomeKit group

1. In **Keychain Access**, find the **Apple Development** certificate created earlier. Copy its complete certificate name into the placeholder below.
2. Open Terminal and run the already-built tool. Verbose mode is needed to include the key values; all output goes into the private file:

   ```sh
   umask 077
   cd "$HOME/HomePodSensorLink-Export/KeychainKit"
   export CODESIGNKIT_DEFAULT_IDENTITY='YOUR APPLE DEVELOPMENT CERTIFICATE NAME'
   .build/debug/KeychainTool --verbose -g com.apple.hap.pairing > ../homekit-keys.txt 2>&1
   ```

3. Open `homekit-keys.txt` in a local text editor. Look for **HomeKit Pairing Identity** and **Paired HomeKit Accessory** records with actual `Key` values. A successful process exit alone does not confirm that the records were exported.

### 4. Restore protections before importing

1. Open Terminal in the export folder:

   ```sh
   cd "$HOME/HomePodSensorLink-Export"
   ```

2. If `boot-args` existed before extraction, restore its saved value:

   ```sh
   sudo nvram -x -f boot-args-before.plist
   ```

   If it was **originally absent**, remove only the variable created for this procedure:

   ```sh
   sudo nvram -d boot-args
   ```

   Do not clear all NVRAM or replace unrelated boot arguments with an empty string.
3. Shut down, return to **macOS Recovery → Utilities → Terminal**, and run:

   ```sh
   csrutil enable
   reboot
   ```

4. In normal macOS, check `csrutil status` reports **enabled** and `nvram boot-args` matches the original value, or reports the variable absent. The temporary AMFI argument must be removed and the Mac restarted before continuing.

[KeychainKit procedure](https://github.com/pseudorandomuser/KeychainKit#extract-your-keys) · [Key output implementation](https://github.com/pseudorandomuser/KeychainKit/blob/a2e668c2b7ec5fbaeea431dc47e7e0b6c73da605/KeychainKit/KeychainItem%2BLoggerKit.swift) · [Apple Recovery instructions](https://support.apple.com/en-au/guide/mac-help/mchl82829c17/mac) · [Apple NVRAM reference](https://github.com/apple-oss-distributions/system_cmds/blob/main/nvram/nvram.8).

### 5. Copy the fields into HomePod Sensor Link

Open the integration's local import link and expand **Or enter controller credentials**. Use these values from the dump:

| Import field | Value to copy |
|---|---|
| Controller identifier | `Account` from the matching **HomeKit Pairing Identity** record (`iOSPairingId`) |
| Controller private key | The private 64-hex-character half of that identity's `Key` (`iOSDeviceLTSK`) |
| Accessory identifier | `Account` from the selected HomePod's **Paired HomeKit Accessory** record (`AccessoryPairingID`) |
| Pinned accessory public key | Its 64-hex-character `Key` (`AccessoryLTPK`) |

The controller record contains the public key first and private seed second: either two 64-character halves separated by `+`, or 128 hexadecimal characters joined together. Remove display quotes and a leading `0x` if present; copy only the private half into **Controller private key**. Keep identifier spelling unchanged. If the format differs or a key is missing, do not guess.

For multiple HomePods, put only the selected identities and accessories into the [accepted JSON format](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Getting-Started#accepted-credential-formats) and upload that file. The raw KeychainTool text dump is not an accepted import format. After completing setup, remove unnecessary dump/export copies and clear any copied keys from the clipboard. Do not follow the upstream instructions for editing HA's `.storage/core.config_entries`.

## Check the exported fields

CSV headers must include `Account`, `Password` and `App / Group`. Each row's group must be `com.apple.hap.pairing`.

| Record | Account | Password |
|---|---|---|
| Controller identity | `iOSPairingId` | 128 hexadecimal characters: public key followed by the 64-character private seed, without a separator |
| Paired accessory | `AccessoryPairingID` | 64-character public key (`AccessoryLTPK`) |

For JSON/manual entry, provide `iOSPairingId`, `iOSDeviceLTSK` (private seed), `AccessoryPairingID` and `AccessoryLTPK`. Optional `iOSDeviceLTPK` must match the derived public key. These protocol field names also apply to macOS exports. Keep identifiers exactly as exported. [Accepted JSON format](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Getting-Started#accepted-credential-formats), [field reference](https://github.com/pseudorandomuser/KeychainKit#extract-information-from-dump).

**Stop if records are missing, blank or show `N bytes (binary)`.** The [reader](https://github.com/dripster82/IphoneBackupExplorer/blob/V1.4.4/Sources/Services/KeychainStore.swift) substitutes that placeholder for non-text secrets; it is not a key. Do not guess identities or substitute public keys for private seeds.

## Import into Home Assistant

1. Add **HomePod Sensor Link**, or use **Reconfigure → Add/import**. Select your HomePods.
2. From a **local HA administrator session**, open the supplied import link. Upload the selected CSV/accepted JSON, or expand **Or enter controller credentials**.
3. Return to setup and continue. HA checks identities, key pairs, pins and permissions. Confirm fresh temperature/humidity readings; follow [setup and retry guidance](https://github.com/barneyonline/ha-homepod-sensor-link/wiki/Getting-Started) if incomplete.
4. Remove unnecessary export copies after successful setup. Keep backups protected. Never share keys, exports, backups, identifiers or unreviewed logs.

If blocked, report only application/OS versions, record counts and the integration's controlled error code.
