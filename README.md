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

v0.3.9 was published on 2026-12-26 and is the current build. v0.3.8 showed the party when opened mid-run, added Boss DPS, the Abyss Air Raid bosses and Task Manager RAM; v0.3.7 fixed the meter stopping mid-fight on long fights such as Eternal Ludra; v0.3.6 fixed the CubeCard halo squares, compacted Target/Alert/Combat overlays, fixed leader DPS `/s` clipping, and removed the synchronous `tasklist.exe` bridge stall; v0.3.5 fixed the mid-fight boss-drop regression and BossPlate stagger break state; v0.3.4 refreshed the HUD visuals, layout editor and reliability; v0.3.3 added Select Character/world map menu hiding, hover panel autohide, relay flow rediscovery, newest-profile identity and Shugo/Odyle login updates; v0.3.2 fixed Settings clicks, the compact footer, mid-session ping and live capture leases; v0.3.1 added the tray icon, real app icon and plain-language UI; and v0.3.0 was the first public build.

- Release page and notes: https://github.com/graynb25/augur-releases/releases/tag/v0.3.9
- Installer: https://github.com/graynb25/augur-releases/releases/download/v0.3.9/Augur_0.3.9_x64-setup.exe (23,364,833 bytes, SHA-256 `a2753e89ea26d09cc6f28337f0f5b84056ffaac0c4572a4953d99c132fdeb807`)
- Portable zip: https://github.com/graynb25/augur-releases/releases/download/v0.3.9/Augur_0.3.9_portable_x64.zip (30,081,186 bytes, SHA-256 `3f8ecd3f0e0821e818e00d14478ebd94804138fd76669549e6a741ec5a0217d8`)
- Checksums: [SHA256SUMS.txt](SHA256SUMS.txt)
- Update manifest: [latest.json](latest.json)
- Release notes: [RELEASE_NOTES_v0.3.9.md](RELEASE_NOTES_v0.3.9.md)
- Previous release: https://github.com/graynb25/augur-releases/releases/tag/v0.3.8

v0.3.9 fixes the Eternal Ludra bingo gates being skipped by a corrupt boss HP reading, and fixes bosses staying idle when they reuse the id of an earlier summon. See the release notes for details.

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
