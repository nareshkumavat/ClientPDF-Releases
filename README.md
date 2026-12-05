# ClientPDF — Downloads

ClientPDF is a local, client-side PDF reader for **Windows** and **Android**.
Documents are read on your device: there is no account, no server and no
telemetry, and your PDF files are never uploaded.

This repository holds **release binaries only**. It contains no source code.

## Download

**[Latest release →](https://github.com/nareshkumavat/ClientPDF-Releases/releases/latest)**

The latest release always holds the current version, so there is no need to
pick a version yourself:

- **Windows** — one `setup.exe` installer for Windows 10/11 (per-user, no
  admin rights).
- **Android** — the `arm64-v8a` APK for modern 64-bit phones, and the
  `armeabi-v7a` APK for older 32-bit devices.
- **`SHA256SUMS.txt`** — SHA-256 checksums for the files above.

## Install on Windows

1. Download the Windows `setup.exe` from the latest release.
2. Run it. It installs for your user account only, so there is **no UAC / admin
   prompt**, and it lands in `%LOCALAPPDATA%\Programs\ClientPDF`.
3. If Windows SmartScreen appears ("Windows protected your PC"), click
   **More info → Run anyway**. The installer is not code-signed.
4. Accept the licence and data policy, choose a folder if you want, and finish.
   Start-menu and desktop shortcuts are created.
5. To update later, run a newer installer over the top — it upgrades in place.
   Your bookmarks, reading progress and AI key are kept, even after uninstall
   (they live in `%APPDATA%\ClientPDF`).

Uninstall any time from **Settings → Apps → Installed apps → ClientPDF**.

## Install on Android

1. Download the APK that matches your device: `arm64-v8a` for almost every phone
   made since ~2016, `armeabi-v7a` for older 32-bit devices.
2. Open the downloaded file. Android will ask you to allow **"Install unknown
   apps"** for your browser or file manager — allow it for that app only.
3. If Google Play Protect shows a warning ("Unsafe app blocked" or "app was not
   scanned"), tap **Install anyway** / **More details → Install anyway**. This is
   expected for any app installed outside the Play Store, not a sign of malware.
4. Open ClientPDF and pick a PDF with the folder button.

> The Play Store version is not published yet, so sideloading is the only option
> on Android for now.

## Verify your download

```powershell
Get-ChildItem *-setup.exe | Get-FileHash -Algorithm SHA256
```

Compare the hash with the matching line in `SHA256SUMS.txt`.

## Privacy

- No account, no sign-in, no telemetry, no analytics, no ads.
- Documents are never uploaded to the developer.
- The only optional network feature is the AI assistant, which is
  bring-your-own-key: your excerpt and question go straight from your device to
  the provider you configure. ClientPDF is not involved.
- Policy: https://clientpdf.tech/privacy · https://clientpdf.tech/terms

## Requirements

- **Windows** 10 or 11, 64-bit (x64).
- **Android** 8.0 (API 26) or newer.

## Questions and bugs

Open an issue in this repository. Please do not attach confidential documents.
