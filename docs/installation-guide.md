# Installation Guide

This guide covers every application in this repository. Steps specific to one application are in that application's README.

## 1. Choose the right file

Every release offers its files under **Assets** on the release page:

| File name pattern | Use it when |
| --- | --- |
| `…-Setup-<version>.exe` | You want a normal installation with Start menu and desktop shortcuts and an uninstaller (recommended) |
| `…-Portable-<version>.exe` | You can't or don't want to install, for example when running from a USB drive |

GitHub also lists *Source code (zip)* and *Source code (tar.gz)* on every release. GitHub adds these automatically. They contain only this repository's documentation, not the application, so you don't need them.

## 2. Download

1. Open the repository's **Releases** page.
2. Find the release named after the application. The newest one is marked **Latest**, or listed first for that application.
3. Download the file you chose.

## 3. Verify the download (optional, recommended)

Every release lists SHA-256 checksums, and each application folder has a `SHA256SUMS.txt`. In PowerShell:

```powershell
Get-FileHash .\MockupStudioPro-Setup-1.1.0.exe -Algorithm SHA256
```

The `Hash` value must match the published checksum exactly (letter case doesn't matter). If it doesn't match, delete the file and download it again.

## 4. Run the installer

1. Double-click the `…-Setup-….exe` file.
2. The applications are **not code-signed**, so Windows SmartScreen may say *"Windows protected your PC"*. Select **More info**, then **Run anyway**.
3. If User Account Control asks for permission, select **Yes**.
4. Choose the installation folder and complete the wizard.

## 5. Portable use

1. Copy the `…-Portable-….exe` to a folder you can write to.
2. Double-click it. The first start can take longer while the program unpacks.
3. Settings are kept in a data folder beside the executable. Keep that folder when you move or update the portable build.

## Updating

The applications don't update themselves.

- **Installed:** download the newer installer and run it. It replaces the program files and keeps your projects and settings.
- **Portable:** replace the old `.exe` with the new one and keep the data folder.

## Uninstalling

**Settings → Apps → Installed apps →** select the application → **Uninstall**. Portable builds: delete the `.exe`, and its data folder if you no longer need your settings.
