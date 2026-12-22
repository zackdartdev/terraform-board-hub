# Install

The website needs no installation. The apps add what a browser can't do: a tray icon and quick note on Windows, offline Mind and the share sheet on Android.

## Check the download first

Each release has a `SHA256SUMS.txt`. Until the builds are properly signed, the hash is your way to confirm that the file is the one we published.

Windows, in PowerShell:

```powershell
Get-FileHash .\Terraform-Hub-Setup-0.3.1.exe -Algorithm SHA256
```

Linux or Git Bash:

```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
```

If the value differs, delete the file and download it again from [Releases](https://github.com/zackdartdev/terraform-board-hub/releases).

## Windows

Requires 64-bit Windows 10 or 11.

1. Run `Terraform-Hub-Setup-0.3.1.exe`.
2. SmartScreen shows "Windows protected your PC", because the installer has no code-signing certificate yet. If the hash matched, choose **More info**, then **Run anyway**.
3. Pick the folder and shortcuts. It installs for your user and doesn't ask for an administrator.

What the app adds to the website:

- `Ctrl+Alt+N` opens a quick note from any program.
- The icon stays next to the clock.
- LM Studio and Ollama work without changing their CORS settings.

**Remove it** in *Settings > Apps*. The uninstaller asks whether to delete the data on this computer too. Your account stays untouched either way.

## Android

Requires Android 8 or newer on an arm64 phone.

1. Download `Terraform-Hub-0.3.1.apk` on the phone and open it.
2. Android asks for permission to install from that browser or file manager. Allow it, install, then turn the permission off again.

The app opens on Mind, your notes. Writing, search, links and the map work offline. Everything else opens the hub and needs a connection.

> **About updates:** this preview has a test signature. Android refuses to update an app when the signature changes, so the final version will need an uninstall first, and that deletes local notes. Before you do it, open the hub, sign in and check on the website that your notes arrived. You can also save a `.zip` copy from Mind.

## Signing in

The apps open your browser to sign in, because Google blocks its login inside embedded windows. When you finish, the browser hands control back to the app. The code it carries works once, for three minutes, and only on the device that asked for it.

If the browser doesn't return to the app, close the tab and start again from the app.
