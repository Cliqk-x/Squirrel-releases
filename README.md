# Squirrel Releases

Official release binaries and in-app update channel for **Squirrel** by **Lost Soul Production** — a Hi-Res music player for Android and Windows featuring an Obsidian Glass UI, custom C++ DSP, and synced playback.

> **Source Code & Issue Tracker:** [github.com/Cliqk-x/Squirrel](https://github.com/Cliqk-x/Squirrel)

---

## Downloads

Grab the latest builds from the **[Releases](https://github.com/Cliqk-x/Squirrel-releases/releases)** page:

| Platform | Package | Requirements |
| :--- | :--- | :--- |
| **Android** | `Squirrel-v*-release.apk` | Android 10+ (API 29+), `arm64-v8a` |
| **Windows** | `Squirrel-v*-windows-x64.zip` | Windows 10 / 11 (64-bit, portable ZIP) |

### Quick Install
- **Android:** Download the `.apk`, allow installs from your browser/files app if prompted, and open to install. All official APKs are signed with the same release key so future updates install cleanly over older versions.
- **Windows:** Extract the `.zip` anywhere and run `squirrel.exe`. *(If Windows SmartScreen appears on unsigned builds, click **More info → Run anyway**.)*

---

## Verify Checksums

Each release includes `SHA256SUMS.txt` so you can verify your download hasn't been tampered with:

- **Windows (PowerShell):**
  ```powershell
  Get-FileHash .\Squirrel-v*-release.apk -Algorithm SHA256