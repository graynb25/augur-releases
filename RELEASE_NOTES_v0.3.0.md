# Augur v0.3.0

First public build of Augur, a passive packet-capture HUD overlay for Aion 2 on Windows. This release is for Windows 10 and 11 x64.

## Downloads

- Installer: [Augur_0.3.0_x64-setup.exe](https://github.com/graynb25/augur-releases/releases/download/v0.3.0/Augur_0.3.0_x64-setup.exe) (22,448,876 bytes, SHA-256 `ce4835eb96eced234942e38c89799b57bfff168deb858a1fe2491e6f2d2ed596`)
- Portable zip: [Augur_0.3.0_portable_x64.zip](https://github.com/graynb25/augur-releases/releases/download/v0.3.0/Augur_0.3.0_portable_x64.zip) (28,870,925 bytes, SHA-256 `b541da2c55c9c9680422b0290b59b5c93bc0973d1bcac0110baf4f95e1b23a86`)
- Checksums: [SHA256SUMS.txt](https://github.com/graynb25/augur-releases/releases/download/v0.3.0/SHA256SUMS.txt)
- Signed update manifest: [latest.json](https://github.com/graynb25/augur-releases/releases/download/v0.3.0/latest.json)
- Signature file: [Augur_0.3.0_x64-setup.exe.minisig](https://github.com/graynb25/augur-releases/releases/download/v0.3.0/Augur_0.3.0_x64-setup.exe.minisig)

## Requirements

- Windows 10 or 11 x64 and the installed Aion 2 client.
- Npcap installed with the WinPcap API compatible option. Augur uses Npcap for passive local capture only; it does not inject packets, modify the game client or automate gameplay.
- The installer is not code signed yet, so Windows SmartScreen or antivirus software may show a warning. Verify the SHA-256 before running.
- No Python installation is needed. The installer and portable zip bundle the pinned Python 3.12.10 embeddable runtime for the passive capture helper.

## Install and first run

- Run `Augur_0.3.0_x64-setup.exe`. The installer is per-user and needs no administrator rights. It installs to `%LOCALAPPDATA%\Programs\Augur` with a Start Menu shortcut and an optional desktop shortcut, plus an uninstaller.
- Portable: extract `Augur_0.3.0_portable_x64.zip` and run `Augur\augur.exe`. The zip contains a single `Augur\` folder with the same files as the installed layout.
- On a normal launch Augur starts live, spawns the passive capture helper into `%LOCALAPPDATA%\Augur\live-captures`, and the bridge attaches to the capture.
- User data lives in `%LOCALAPPDATA%\Augur`: `settings.json`, `resource-cache.json`, `live-captures`, `nc-icons` and `capture-helper.log`. Uninstalling keeps this folder.
- Hover the idle meter and choose `Settings` (or press `8`) to open Settings. `Edit layout` opens the overlay editor. Both close back to click-through live play with Esc, the close control or key `7`.
- Existing prototype `augur_proto_settings.json` next to the executable, if present, is imported read-only on first run when the new settings file does not exist yet.

## What is in v0.3.0

- Compact transparent Flutter Windows HUD: idle and combat meters, party rows with damage, DPS, share and class icons, boss health and stagger, boss target card published immediately, hidden cube timer, boss attack warnings and party assist panel.
- Passive capture helper with bundled Python runtime, automatic start and stop, parent process watchdog and Npcap status in the lifecycle log.
- Overlay menu hiding with fixed chrome and menu anchors plus a smooth fade, keeping gameplay and NPC dialogue visible.
- Odyle and Shugo resource counters with official CDN icons, per-character persisted cache, login and character switch identity decoding from the captured stream.
- Settings window with update alerts off by default, release notes, download progress, Later and Install and restart.
- Signed in-app updates: manifest and installer verified with minisign, trusted version, SHA-256 and size before the installer launches; installer backup and rollback restore the previous files if a mid-copy update fails.
- Per-user paths under `%LOCALAPPDATA%\Augur`, bridge and updater next to `augur.exe`, and legacy settings import.

## Known limits

- The installer is unsigned. Future builds may add code signing.
- Npcap is required for capture. Without it the HUD still opens and the capture helper logs an Npcap status.
- Menu hiding was verified offline and in a fake-game harness. Select Character camera animation seconds and the 03:44 world map transition remain known misses; some rare menu states rely on the fail-safe visible behavior.
- Counter cache: the first run for each character needs one login or character switch to seed that character's Odyle and Shugo values for future mid-session starts.
- Update alerts are off by default. Enable them in Settings to check this release channel; manual Check now works while enabled.
- Live game telemetry such as RTT display and PresentMon FPS depend on the local environment and third-party tools.

## Updates

- Enable `Update alerts` in Settings. Augur then reads the signed manifest feed at `https://github.com/graynb25/augur-releases/releases/latest/download/latest.json` (no token, no account), shows a dismissible live notice when a newer version exists, downloads the installer only when you click `Download update`, verifies it, and launches the installer when you click `Install and restart`.
- Verify the release signature manually:

```
minisign -V -P RWRiIo/udHgJ5FEIOvimRF5tc8naCeX/kxWrIAFuEnLZpl5bImmq7Cwr -m Augur_0.3.0_x64-setup.exe
```

The trusted comment must read `version:0.3.0`. The public key id is `E4097874EE8F2262`.

## Disclaimer

See [DISCLAIMER.md](https://github.com/graynb25/augur-releases/blob/main/DISCLAIMER.md). Augur is an independent fan-made project. It is not affiliated with, sponsored by or endorsed by NCSOFT or the publishers of Aion 2. Use it at your own risk and follow the rules of whatever you play.
