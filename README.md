# Augur

Augur is a passive packet-capture DPS meter and boss attack warning overlay for Aion 2 on Windows.

## What this repository is

This repository is the distribution and update channel only. It holds release artifacts and release metadata for Augur:

- installer and portable packages
- release notes
- SHA256SUMS.txt
- static latest.json update metadata and its minisign signature

The source repository stays private. No source code, captures, videos or personal data are published here.

## Current status

v0.4.1 was published on 2026-12-28 and is the current build; it fixes v0.4.0 staying on Waiting for AION 2 and shows the waiting card at the meter position. v0.4.0 added combat history. v0.3.10 made Augur show the character you are actually playing after a restart or an in-app update; v0.3.9 fixed the Eternal Ludra bingo gates and bosses that reuse an old id; v0.3.8 showed the party when opened mid-run, added Boss DPS, the Abyss Air Raid bosses and Task Manager RAM; v0.3.7 fixed the meter stopping mid-fight on long fights such as Eternal Ludra; v0.3.6 fixed the CubeCard halo squares, compacted Target/Alert/Combat overlays, fixed leader DPS `/s` clipping, and removed the synchronous `tasklist.exe` bridge stall; v0.3.5 fixed the mid-fight boss-drop regression and BossPlate stagger break state; v0.3.4 refreshed the HUD visuals, layout editor and reliability; v0.3.3 added Select Character/world map menu hiding, hover panel autohide, relay flow rediscovery, newest-profile identity and Shugo/Odyle login updates; v0.3.2 fixed Settings clicks, the compact footer, mid-session ping and live capture leases; v0.3.1 added the tray icon, real app icon and plain-language UI; and v0.3.0 was the first public build.

- Release page and notes: https://github.com/graynb25/augur-releases/releases/tag/v0.4.1
- Installer: https://github.com/graynb25/augur-releases/releases/download/v0.4.1/Augur_0.4.1_x64-setup.exe (24,775,798 bytes, SHA-256 `2625b1c11eec710c66b3ee07d7be715cc53a6d72c6708ed2ad3f56cee8839381`)
- Portable zip: https://github.com/graynb25/augur-releases/releases/download/v0.4.1/Augur_0.4.1_portable_x64.zip (31,636,702 bytes, SHA-256 `c1ae7c8129f9bf7088d0be3233ac9da65c5e021bae391bcfc3970fe5d6049973`)
- Checksums: [SHA256SUMS.txt](SHA256SUMS.txt)
- Update manifest: [latest.json](latest.json)
- Release notes: [RELEASE_NOTES_v0.4.1.md](RELEASE_NOTES_v0.4.1.md)
- Previous release: https://github.com/graynb25/augur-releases/releases/tag/v0.4.0

v0.4.0 adds combat history: a History window that keeps your fights per character on this PC, with a fight list, dungeon runs, encounter detail, an animated replay, a compare view, and personal bests and statistics. Recording is off by default; turn on Record combat history in Settings. The meter also starts the fight clock when the boss first loses health, stops a fight like NotMeter and shows Paused, shows the game's instance clock as Dungeon time, and measures shares against the boss's max HP. See the release notes for details.

Requirements: Windows 10 or 11 x64, Aion 2, and Npcap installed for passive local capture. No Python install is needed; the package bundles the Python 3.12.10 embeddable runtime for the capture helper. The installer is currently unsigned, so Windows SmartScreen may warn; verify the SHA-256 before running.

## Updates

The installed app can check for updates on its own. `Update alerts` is off by default in Settings; when enabled, the app reads the static latest.json manifest at https://github.com/graynb25/augur-releases/releases/latest/download/latest.json without any token or account. On a user click it downloads the installer, verifies the minisign signature, signed trusted version, size and SHA-256, and launches the installer when the user confirms Install and restart. The installer backs up the existing install before copying and restores it if a mid-copy update fails.

Public minisign key (key id E4097874EE8F2262):

```
untrusted comment: minisign public key E4097874EE8F2262
RWRiIo/udHgJ5FEIOvimRF5tc8naCeX/kxWrIAFuEnLZpl5bImmq7Cwr
```

Verify an installer manually:

```
minisign -V -P RWRiIo/udHgJ5FEIOvimRF5tc8naCeX/kxWrIAFuEnLZpl5bImmq7Cwr -m Augur_0.3.8_x64-setup.exe
```

The trusted comment must match the manifest version, for example `version:0.3.8`.

## Disclaimer

See DISCLAIMER.md for the full disclaimer.
