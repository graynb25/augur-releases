# Augur v0.3.1

Shell polish release for Augur, a passive packet-capture HUD overlay for Aion 2 on Windows. This release is for Windows 10 and 11 x64.

## Downloads

- Installer: [Augur_0.3.1_x64-setup.exe](https://github.com/graynb25/augur-releases/releases/download/v0.3.1/Augur_0.3.1_x64-setup.exe) (22,604,835 bytes, SHA-256 `ba4c417021e8692569417a6bcc7597adb9783841120f073389b0375aa362d79b`)
- Portable zip: [Augur_0.3.1_portable_x64.zip](https://github.com/graynb25/augur-releases/releases/download/v0.3.1/Augur_0.3.1_portable_x64.zip) (28,908,031 bytes, SHA-256 `d4e21a07b2becab908315d69ed83e58afa25c7169601a00399aeb0c8996e3f56`)
- Checksums: [SHA256SUMS.txt](https://github.com/graynb25/augur-releases/releases/download/v0.3.1/SHA256SUMS.txt)
- Signed update manifest: [latest.json](https://github.com/graynb25/augur-releases/releases/download/v0.3.1/latest.json)
- Signature file: [Augur_0.3.1_x64-setup.exe.minisig](https://github.com/graynb25/augur-releases/releases/download/v0.3.1/Augur_0.3.1_x64-setup.exe.minisig)

## What changed in v0.3.1

- Removed the developer control strip from normal launches. The bottom bar with scene buttons and preview hotkeys is now hidden by default and only appears on an explicit developer opt-in.
- Replaced the stock Flutter icon with the Augur brand mark on the app, installer, uninstall entry, Start Menu and desktop shortcut.
- Added a native Windows system tray icon: tooltip "Augur is running", left click opens Settings, and the right-click menu offers Settings, Edit layout, Reset meter position and Exit Augur.
- Rewrote technical wording in user-facing screens into plain language: the waiting card now says "Waiting for AION 2" with plain guidance, Settings says updates are off instead of mentioning an update feed and no longer shows raw error codes, update errors are plain sentences, and the layout editor says "Edit layout", "Search cards", "Layout saved." and "Changes discarded." instead of file names and draft or settings jargon.
- Added a Windows CI workflow to the private source repository: version anchors, Rust tests, Flutter analyze and tests, Windows release build, and icon and tray resource checks. The release is published only after CI passes on the release commit.
- Update verification now uses a disposable AppId when an existing Augur install is present, so update, rollback and uninstall tests never touch a real install or its uninstall entry.
- The v0.3.0 base features are unchanged: compact transparent Flutter HUD, passive capture helper with bundled Python runtime, menu hiding with fade, Odyle and Shugo counters with per-character cache, Settings window and signed in-app updates.

## Requirements

- Windows 10 or 11 x64 and the installed Aion 2 client.
- Npcap installed with the WinPcap API compatible option. Augur uses Npcap for passive local capture only; it does not inject packets, modify the game client or automate gameplay.
- The installer is not code signed yet, so Windows SmartScreen or antivirus software may show a warning. Verify the SHA-256 before running.
- No Python installation is needed. The installer and portable zip bundle the pinned Python 3.12.10 embeddable runtime for the passive capture helper.

## Install and first run

- Run `Augur_0.3.1_x64-setup.exe`. The installer is per-user and needs no administrator rights. It installs to `%LOCALAPPDATA%\Programs\Augur` with a Start Menu shortcut and an optional desktop shortcut, plus an uninstaller.
- Portable: extract `Augur_0.3.1_portable_x64.zip` and run `Augur\augur.exe`. The zip contains a single `Augur\` folder with the same files as the installed layout.
- Upgrading from v0.3.0 keeps your settings and per-character counters. You can update in the app with Update alerts enabled (Settings > Update alerts > Check now > Download update > Install and restart), or run the v0.3.1 installer over the existing install.
- On a normal launch Augur starts live, spawns the passive capture helper into `%LOCALAPPDATA%\Augur\live-captures`, and the bridge attaches to the capture.
- User data lives in `%LOCALAPPDATA%\Augur`: `settings.json`, `resource-cache.json`, `live-captures`, `nc-icons` and `capture-helper.log`. Uninstalling keeps this folder.

## Known limits

- The installer is unsigned. Future builds may add code signing.
- Npcap is required for capture. Without it the HUD still opens and the capture helper logs an Npcap status.
- Live mouse selection of every tray menu item is left for the owner's interactive check; tray open, left click to Settings and the popup menu with all labels were verified on the built release, and the tray actions (Settings, Edit layout, Reset meter position, Exit Augur) are covered by widget tests.
- Menu hiding was verified offline and in a fake-game harness. Select Character camera animation seconds and the 03:44 world map transition remain known misses; some rare menu states rely on the fail-safe visible behavior.
- Update alerts are off by default. Enable them in Settings to check this release channel; manual Check now works while enabled.

## Updates

- Enable `Update alerts` in Settings. Augur then reads the signed manifest feed at `https://github.com/graynb25/augur-releases/releases/latest/download/latest.json` (no token, no account), shows a dismissible live notice when a newer version exists, downloads the installer only when you click `Download update`, verifies it, and launches the installer when you click `Install and restart`.
- Verify the release signature manually:

```
minisign -V -P RWRiIo/udHgJ5FEIOvimRF5tc8naCeX/kxWrIAFuEnLZpl5bImmq7Cwr -m Augur_0.3.1_x64-setup.exe
```

The trusted comment must read `version:0.3.1`. The public key id is `E4097874EE8F2262`.

## Disclaimer

See [DISCLAIMER.md](https://github.com/graynb25/augur-releases/blob/main/DISCLAIMER.md). Augur is an independent fan-made project. It is not affiliated with, sponsored by or endorsed by NCSOFT or the publishers of Aion 2. Use it at your own risk and follow the rules of whatever you play.
