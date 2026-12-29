# Augur v0.4.0

Feature release for Augur, a passive packet-capture HUD overlay for Aion 2 on Windows. This release adds combat history, a window that keeps your fights per character on your PC, and changes how the meter times and shares a fight. This release is for Windows 10 and 11 x64.

## Downloads

- Installer: [Augur_0.4.0_x64-setup.exe](https://github.com/graynb25/augur-releases/releases/download/v0.4.0/Augur_0.4.0_x64-setup.exe) (24,550,628 bytes, SHA-256 `df83f4baa98b039054a0f4ba2dcd60712b870ba88680004f0f48385492343847`)
- Portable zip: [Augur_0.4.0_portable_x64.zip](https://github.com/graynb25/augur-releases/releases/download/v0.4.0/Augur_0.4.0_portable_x64.zip) (31,250,726 bytes, SHA-256 `c3dbfbf988637c6ca20f7c57663eea419ff59cb55a8f361e75a06e9bfad0a4e7`)
- Checksums: [SHA256SUMS.txt](https://github.com/graynb25/augur-releases/releases/download/v0.4.0/SHA256SUMS.txt) (365 bytes, SHA-256 `cb5d64beb68509cecad8e8331a6a338091b7719dd7a6b6436dee301b086906a9`)
- Signed update manifest: [latest.json](https://github.com/graynb25/augur-releases/releases/download/v0.4.0/latest.json) (2,808 bytes, SHA-256 `0d424e2048862195dba77a8b2d4645e761966c5b14d9d3a083b4840cb43dea95`)
- Signature file: [Augur_0.4.0_x64-setup.exe.minisig](https://github.com/graynb25/augur-releases/releases/download/v0.4.0/Augur_0.4.0_x64-setup.exe.minisig) (279 bytes, SHA-256 `9eb455ed2353f442a9b0fb1a9917909a46f842f1b1286b5d06eb3478ce7d6846`)

## What changed in v0.4.0

### Combat history

- **A History window.** Open it from the tray menu or from the History button in the meter's hover panel. It keeps fights per character, so fights from one character never mix with another's. Everything stays on this PC.
- **Recording is off by default.** Turn on Record combat history in Settings. It applies the next time Augur starts, and fights are only kept while it is on. While it is off, the History window says so instead of showing an empty list. Recording stays off by default until its memory use over long sessions is confirmed.
- **Fight list.** Every recorded fight for a character with its result (kill, wipe or reset), sort and search. Repeat attempts at the same boss in one session are marked as pulls.
- **Runs.** Fights are grouped into dungeon runs. The grouping is inferred from the fights, not read from the game, and runs are marked as inferred.
- **Encounter detail.** Result with clear time, combat time, party DPS, total damage, party size and deaths, with tabs for Damage, Healing, Buffs, Casts, Deaths and Damage taken.
- **Healing.** Heals per player and per skill. Amounts are raw, overheal included.
- **Buffs.** For each player and for the boss: applications, uptime and who applied each buff, with a timeline bar for each.
- **Replay.** Plays a recorded fight back at its own pace on a timeline you can scrub.
- **Compare.** Two fights against the same boss side by side: DPS over time, damage per skill with the change between them, your casts in sequence, and when the boss reached its 50, 25 and 15 percent gates.
- **Personal bests and statistics.** Your best kill per boss is kept even when older fights are pruned. The store keeps up to 500 fights per character; pinned fights and personal bests are never pruned.
- **Cheaper recording.** Recording writes only around fights, caps its memory and rewrites its files less often. The saved fights are unchanged.

### Meter

- **Fight clock.** When the boss loses health up to half a second before the first counted hit, the fight clock and the DPS divisor start at that drop, so the kill timer no longer starts late.
- **Fights stop like NotMeter.** When the game reports the boss out of combat, or the boss takes no damage for 30 seconds, the fight stops at its last hit. The stopped fight stays on screen with a quiet Paused after the timer until the next hit on the boss starts a new fight.
- **Dungeon time.** Inside an instance, Dungeon time shows the instance's elapsed time from the game. Outside instances it works as before.
- **Share column.** Shares are now measured against the boss's max HP, as NotMeter does, so they read lower than in 0.3.10 when the party has dealt only part of it. A solo kill shows 100 percent, and a row with no known boss max HP shows a dash.

### Fixes

- Heals one character gives another are no longer counted as the healer's damage in History.
- A summon's re-apply of a buff is no longer counted as an extra application in History.
- History no longer leaves its temporary recording file behind when Augur closes.

### Tests

All 743 `dps-core`, 262 `augur-bridge`, 72 `augur-updater` and 1,428 Flutter tests pass (`flutter analyze lib test`: 0 errors, 0 warnings). The installer and the signed update path were checked with the loopback update test, which installs, updates, rolls back and uninstalls in a temporary folder.

### Coming in 0.5.0

The character window is not part of this release. Its entries are hidden and starting it does nothing. Because it is off, Augur downloads no character icons or profile data in this release.

## Requirements

- Windows 10 or 11 x64 and the installed Aion 2 client.
- Npcap installed with the WinPcap API compatible option. Augur uses Npcap for passive local capture only; it does not inject packets, modify the game client or automate gameplay.
- The installer is not code signed yet, so Windows SmartScreen or antivirus software may show a warning. Verify the SHA-256 and signature before running.
- No Python installation is needed. The installer and portable zip bundle the pinned Python 3.12.10 embeddable runtime for the passive capture helper.

## Install and first run

- Run `Augur_0.4.0_x64-setup.exe`. The installer is per-user and needs no administrator rights. It installs to `%LOCALAPPDATA%\Programs\Augur` with a Start Menu shortcut and an optional desktop shortcut, plus an uninstaller.
- Portable: extract `Augur_0.4.0_portable_x64.zip` and run `Augur\augur.exe`. The zip contains a single `Augur\` folder with the same files as the installed layout.
- Upgrading keeps settings and per-character counters. You can update in the app with Update alerts enabled (Settings > Update alerts > Check now > Download update > Install and restart), or run the v0.4.0 installer over the existing install.

## Known limits

- The installer is unsigned. Future builds may add code signing.
- Npcap is required for capture. Without it the HUD still opens and the capture helper logs an Npcap status.
- Combat history recording is off by default, as above.
- Replay: some timeline lanes and the replay clock are still being finished.
- Runs are inferred from the fights, not read from the game.
- Healing shows raw amounts. Effective heal and heal crit are not shown.
- Importing existing QuestLog history is not included.
- Ping_RS latency updates at the game's normal cadence, about every 10 seconds.
- Select Character camera animation seconds with no game UI anchor remain known misses; some rare menu/loading transitions can still be briefly visible and rely on the fail-safe visible behavior.
- On very long fights the Boss DPS top 10 ranks only the damage still inside the live record window.
- Force groups 3 and 4 of a 20-player force are not yet verified on a real capture.
- Manager Nasium in Dramata shows no attack callouts yet.
- Update alerts are off by default. Enable them in Settings to check this release channel; manual Check now works while enabled.

## Updates

- Enable `Update alerts` in Settings. Augur then reads the signed manifest feed at `https://github.com/graynb25/augur-releases/releases/latest/download/latest.json` (no token, no account), shows a dismissible live notice when a newer version exists, downloads the installer only when you click `Download update`, verifies it, and launches the installer when you choose `Install and restart`.
- Verify the release signature manually:

```
minisign -V -P RWRiIo/udHgJ5FEIOvimRF5tc8naCeX/kxWrIAFuEnLZpl5bImmq7Cwr -m Augur_0.4.0_x64-setup.exe
```

The trusted comment must read `version:0.4.0`. The public key id is `E4097874EE8F2262`.

## Disclaimer

See [DISCLAIMER.md](https://github.com/graynb25/augur-releases/blob/main/DISCLAIMER.md). Augur is an independent fan project. It is not affiliated with, sponsored by or endorsed by NCSOFT or the publishers of Aion 2. Use it at your own judgment and follow the rules of whatever you play.
