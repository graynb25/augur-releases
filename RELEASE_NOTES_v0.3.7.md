# Augur v0.3.7

Hotfix release for Augur, a passive packet-capture HUD overlay for Aion 2 on Windows. This release fixes a live bridge bug where the DPS meter stopped reading after a few minutes of combat (including long 10+ minute fights such as Eternal Ludra). This release is for Windows 10 and 11 x64.

## Downloads

- Installer: [Augur_0.3.7_x64-setup.exe](https://github.com/graynb25/augur-releases/releases/download/v0.3.7/Augur_0.3.7_x64-setup.exe) (23,336,153 bytes, SHA-256 `88c70b5ef02d01f22b4f43a09fb13dc601843abb44c2f2866227348a17c1d7b6`)
- Portable zip: [Augur_0.3.7_portable_x64.zip](https://github.com/graynb25/augur-releases/releases/download/v0.3.7/Augur_0.3.7_portable_x64.zip) (30,055,779 bytes, SHA-256 `ebfb684fc4c8cfc51aff5fe361237a173cfb6ce9a1bbb2c2131875e3ff1fe280`)
- Checksums: [SHA256SUMS.txt](https://github.com/graynb25/augur-releases/releases/download/v0.3.7/SHA256SUMS.txt) (365 bytes, SHA-256 `9b07b83b58b3d76f8918a84bb4710dd6f1c14563bfd1e7dbf68abef9864f282d`)
- Signed update manifest: [latest.json](https://github.com/graynb25/augur-releases/releases/download/v0.3.7/latest.json) (2,133 bytes, SHA-256 `3069a266e9d380a16502454735894b3b6929769a5d750aa35d6398675e7223fa`)
- Signature file: [Augur_0.3.7_x64-setup.exe.minisig](https://github.com/graynb25/augur-releases/releases/download/v0.3.7/Augur_0.3.7_x64-setup.exe.minisig) (279 bytes, SHA-256 `10a499ba6a6b5503e0ee15e99f0edd157f08c57c98703c147988b85445670494`)

## What changed in v0.3.7

- **Preserved live wire self identity across sliding-window record drains (`WireSelfIdentityCache::sync`).** After the live record bound triggers at 16,384 records and drains to 8,192, the zone-entry `my_char_appear` record scrolls off the front of the window. Previously, `WireSelfIdentityCache::sync` cleared `self.current` on any window shrink and reverted to the stale saved profile entity (or `unknown`), filtering out live damage and dropping solo fights straight to `idle` (or flipping party/force self identity). It now tracks `window_markers` suffix hashes (matching `LiveHudFold`) and preserves `wire-self`, pending selection, roster, and known servers on overlapping front-drains, including bursts larger than the drained count. Non-overlapping replacements and tail truncations retain their existing reset behavior.
- **Prevented ExitLag mirror relay churn from resetting wire identity (`LiveMeter::flow_signature`).** `flow_signature` now tracks capture path, local IP, and sorted canonical game endpoints while excluding mirror relay endpoints so mirror relay switches mid-session do not reset `WireSelfState`.
- **Tests and mutations.** All 361 `dps-core --lib`, 82 `augur-bridge`, 72 `augur-updater`, and 531 Flutter tests pass (`flutter analyze lib test --no-fatal-infos`: 0 errors, 0 warnings); 4/4 targeted mutations (`identity-front-drain-drops-wire-self`, `flow-signature-includes-mirrors`, `identity-drain-rebuild-skipped`, `identity-drain-parity-roster-dropped`) are killed by regression assertions. Replaying a 3.5-hour frozen passive capture confirmed zero trim-triggered profile fallbacks and continuous combat tracking through the drain (`14.7% -> 0.0%`).

## Requirements

- Windows 10 or 11 x64 and the installed Aion 2 client.
- Npcap installed with the WinPcap API compatible option. Augur uses Npcap for passive local capture only; it does not inject packets, modify the game client or automate gameplay.
- The installer is not code signed yet, so Windows SmartScreen or antivirus software may show a warning. Verify the SHA-256 and signature before running.
- No Python installation is needed. The installer and portable zip bundle the pinned Python 3.12.10 embeddable runtime for the passive capture helper.

## Install and first run

- Run `Augur_0.3.7_x64-setup.exe`. The installer is per-user and needs no administrator rights. It installs to `%LOCALAPPDATA%\Programs\Augur` with a Start Menu shortcut and an optional desktop shortcut, plus an uninstaller.
- Portable: extract `Augur_0.3.7_portable_x64.zip` and run `Augur\augur.exe`. The zip contains a single `Augur\` folder with the same files as the installed layout.
- Upgrading keeps settings and per-character counters. You can update in the app with Update alerts enabled (Settings > Update alerts > Check now > Download update > Install and restart), or run the v0.3.7 installer over the existing install.

## Known limits

- The installer is unsigned. Future builds may add code signing.
- Npcap is required for capture. Without it the HUD still opens and the capture helper logs an Npcap status.
- Ping_RS latency updates at the game's normal cadence, about every 10 seconds.
- Select Character camera animation seconds with no game UI anchor remain known misses; some rare menu/loading transitions can still be briefly visible and rely on the fail-safe visible behavior.
- A mid-session launch older than six hours with no fresh wire self announcement hides the saved identity as unknown instead of showing a potentially stale previous character; a fresh profile update or wire announcement restores it.
- Update alerts are off by default. Enable them in Settings to check this release channel; manual Check now works while enabled.

## Updates

- Enable `Update alerts` in Settings. Augur then reads the signed manifest feed at `https://github.com/graynb25/augur-releases/releases/latest/download/latest.json` (no token, no account), shows a dismissible live notice when a newer version exists, downloads the installer only when you click `Download update`, verifies it, and launches the installer when you choose `Install and restart`.
- Verify the release signature manually:

```
minisign -V -P RWRiIo/udHgJ5FEIOvimRF5tc8naCeX/kxWrIAFuEnLZpl5bImmq7Cwr -m Augur_0.3.7_x64-setup.exe
```

The trusted comment must read `version:0.3.7`. The public key id is `E4097874EE8F2262`.

## Disclaimer

See [DISCLAIMER.md](https://github.com/graynb25/augur-releases/blob/main/DISCLAIMER.md). Augur is an independent fan project. It is not affiliated with, sponsored by or endorsed by NCSOFT or the publishers of Aion 2. Use it at your own judgment and follow the rules of whatever you play.
