# Platforms and Downloads

Binaries are published on the [Releases page](https://github.com/Rexyto/yfitops/releases/latest). Logged-in users can also open the Downloads page in the web panel.

| Platform | Version | Package |
|---|---|---|
| Android | 1.6.7 | APK |
| Windows | 1.5.7 | Installer (.exe) |
| Linux | 1.5.7 | AppImage with `.zsync` for incremental updates, and a `.deb` package |
| Samsung Smart TV | 1.4.1 | Updated in code only |

An account is required on every platform. If you do not have one, contact the repository owner.

## Android

1. Download the APK from the latest release.
2. Allow installation from your browser or file manager when Android asks.
3. Open the app and sign in.

Before asking Android to confirm an update, the app validates the package name, version, signature and SHA-256 of the file. The expected hashes are published in `README.md` and `servidor/data/updates.json`.

## Windows

1. Download the installer from the latest release.
2. Run it and follow the steps. Windows may ask for permission the first time a shared playlist link opens YFitops PC.
3. Sign in with your account, or scan the QR code from the Android app.

## Linux

* **AppImage:** includes its desktop entry and icon and supports incremental updates. Keep the `.zsync` file next to it.
* **.deb:** install it with your package manager.

## Samsung Smart TV

Sign in by scanning the QR code with the Android app. The request expires after two minutes and the phone shows the device name so you can approve or reject it.

## Updates

* **Patch** updates are optional on Android and PC. If you cancel, the app keeps working and will not interrupt you again for the same notice. Settings keeps an indicator so you can update manually.
* **Minor** and **major** updates are mandatory.
* Maintenance notices appear when maintenance is active or a future notice is scheduled.

## Verifying a download

Compare the SHA-256 of your file with the value listed in `README.md` for that version.

```powershell
Get-FileHash .\yfitops-android.apk -Algorithm SHA256
```

```bash
sha256sum yfitops-android.apk
```
