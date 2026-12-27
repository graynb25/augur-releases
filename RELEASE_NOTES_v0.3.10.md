# Augur v0.3.10

Fix release for Augur, a passive packet-capture HUD overlay for Aion 2 on Windows. This release makes Augur show the character you are actually playing after a restart or an in-app update, instead of a character another tool saw last. This release is for Windows 10 and 11 x64.

## Downloads

- Installer: [Augur_0.3.10_x64-setup.exe](https://github.com/graynb25/augur-releases/releases/download/v0.3.10/Augur_0.3.10_x64-setup.exe) (23,355,725 bytes, SHA-256 `d467a75c4f4481a88214f558fc2589bcf90f310d2d94bb93105917323083ab3b`)
- Portable zip: [Augur_0.3.10_portable_x64.zip](https://github.com/graynb25/augur-releases/releases/download/v0.3.10/Augur_0.3.10_portable_x64.zip) (30,083,852 bytes, SHA-256 `9a40a33022361afc6789ccdbf0ddcca9c4c1bf30347a5aa8b8e111707fe92113`)
- Checksums: [SHA256SUMS.txt](https://github.com/graynb25/augur-releases/releases/download/v0.3.10/SHA256SUMS.txt) (368 bytes, SHA-256 `32c85d72dad055dcfa2a4f070dbd9bff6ec38400006412b3b2e66de9eb1541eb`)
- Signed update manifest: [latest.json](https://github.com/graynb25/augur-releases/releases/download/v0.3.10/latest.json) (1,842 bytes, SHA-256 `89f106bcd6bb035eac6ef4655c7109425fe40177d8224b45750f1c737c7dc24c`)
- Signature file: [Augur_0.3.10_x64-setup.exe.minisig](https://github.com/graynb25/augur-releases/releases/download/v0.3.10/Augur_0.3.10_x64-setup.exe.minisig) (280 bytes, SHA-256 `90a13791aebaf8536be3d204a626c87d685e706b59ea76ffe27c4d0ee5093b14`)

## What changed in v0.3.10

- **The active character is shown after a restart or update.** When Augur started mid-session before the game announced your character again (for example right after installing an update from inside the app), it took the character from QuestLog or NotMeter files. If those tools were closed while you switched characters, the boss plate header and the per-character Odyle and Shugo counters belonged to the wrong character. Augur now remembers the last character it saw in the game itself (in `last-self.json` in its local data folder) and uses whichever record is newest, so a character switched later with QuestLog open still wins.
- **Tests.** All 559 `dps-core`, 85 `augur-bridge`, 72 `augur-updater` and 535 Flutter tests pass (`flutter analyze lib test`: 0 errors, 0 warnings), and the five targeted mutations for this fix are killed. The shipped bridge was checked end to end in an isolated profile: v0.3.9 picked the stale QuestLog character, v0.3.10 picks the character proven in the game.

## Requirements

- Windows 10 or 11 x64 and the installed Aion 2 client.
- Npcap installed with the WinPcap API compatible option. Augur uses Npcap for passive local capture only; it does not inject packets, modify the game client or automate gameplay.
- The installer is not code signed yet, so Windows SmartScreen or antivirus software may show a warning. Verify the SHA-256 and signature before running.
- No Python installation is needed. The installer and portable zip bundle the pinned Python 3.12.10 embeddable runtime for the passive capture helper.

## Install and first run

- Run `Augur_0.3.10_x64-setup.exe`. The installer is per-user and needs no administrator rights. It installs to `%LOCALAPPDATA%\Programs\Augur` with a Start Menu shortcut and an optional desktop shortcut, plus an uninstaller.
- Portable: extract `Augur_0.3.10_portable_x64.zip` and run `Augur\augur.exe`. The zip contains a single `Augur\` folder with the same files as the installed layout.
- Upgrading keeps settings and per-character counters. You can update in the app with Update alerts enabled (Settings > Update alerts > Check now > Download update > Install and restart), or run the v0.3.10 installer over the existing install.

## Known limits

- The installer is unsigned. Future builds may add code signing.
- Npcap is required for capture. Without it the HUD still opens and the capture helper logs an Npcap status.
- Ping_RS latency updates at the game's normal cadence, about every 10 seconds.
- Select Character camera animation seconds with no game UI anchor remain known misses; some rare menu/loading transitions can still be briefly visible and rely on the fail-safe visible behavior.
- On very long fights the Boss DPS top 10 ranks only the damage still inside the live record window.
- Force groups 3 and 4 of a 20-player force are not yet verified on a real capture.
- Manager Nasium in Dramata shows no attack callouts yet.
- The first start after installing v0.3.10 has no remembered character yet; it is saved the first time the game announces your character (login, character select or any zone change).
- A mid-session launch older than six hours with no fresh wire self announcement hides the saved identity as unknown instead of showing a potentially stale previous character; a fresh profile update or wire announcement restores it.
- Update alerts are off by default. Enable them in Settings to check this release channel; manual Check now works while enabled.

## Updates

- Enable `Update alerts` in Settings. Augur then reads the signed manifest feed at `https://github.com/graynb25/augur-releases/releases/latest/download/latest.json` (no token, no account), shows a dismissible live notice when a newer version exists, downloads the installer only when you click `Download update`, verifies it, and launches the installer when you choose `Install and restart`.
- Verify the release signature manually:

```
minisign -V -P RWRiIo/udHgJ5FEIOvimRF5tc8naCeX/kxWrIAFuEnLZpl5bImmq7Cwr -m Augur_0.3.10_x64-setup.exe
```

The trusted comment must read `version:0.3.10`. The public key id is `E4097874EE8F2262`.

## Disclaimer

See [DISCLAIMER.md](https://github.com/graynb25/augur-releases/blob/main/DISCLAIMER.md). Augur is an independent fan project. It is not affiliated with, sponsored by or endorsed by NCSOFT or the publishers of Aion 2. Use it at your own judgment and follow the rules of whatever you play.
