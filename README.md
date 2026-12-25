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

v0.3.6 was published on 2026-12-25 and is the current build. v0.3.5 fixed the mid-fight boss-drop regression and BossPlate stagger break state, v0.3.4 refreshed the HUD visuals, layout editor and reliability, v0.3.3 added Select Character/world map menu hiding, hover panel autohide, relay flow rediscovery, newest-profile identity and Shugo/Odyle login updates, v0.3.2 fixed Settings clicks, the compact footer, mid-session ping and live capture leases, v0.3.1 added the tray icon, real app icon and plain-language UI, and v0.3.0 was the first public build.

- Release page and notes: https://github.com/graynb25/augur-releases/releases/tag/v0.3.6
- Installer: https://github.com/graynb25/augur-releases/releases/download/v0.3.6/Augur_0.3.6_x64-setup.exe (23,336,841 bytes, SHA-256 `b24a570ff9915ee2c17b6fcd6eeb874b98284f07eee13e4d2a9102594602f803`)
- Portable zip: https://github.com/graynb25/augur-releases/releases/download/v0.3.6/Augur_0.3.6_portable_x64.zip (30,051,100 bytes, SHA-256 `bc78b3c61c0ab7f6df922ce8a7ef47019a1c1fa075bb7e237b4f26d6e41bce1f`)
- Checksums: [SHA256SUMS.txt](SHA256SUMS.txt)
- Update manifest: [latest.json](latest.json)
- Release notes: [RELEASE_NOTES_v0.3.6.md](RELEASE_NOTES_v0.3.6.md)
- Previous release: https://github.com/graynb25/augur-releases/releases/tag/v0.3.5

v0.3.6 fixes the floating gold squares beside Hidden cube cards, compacts Target and Alert overlays into snug horizontal revamp pills while preserving revamp styling, tightens BossPlate/PartyPlate from 452px to 420px and prevents leader DPS `/s` clipping, and replaces synchronous `tasklist.exe` spawning in the live bridge with a fast Win32 Toolhelp32 check plus direct JSON field hashing on overlapping drains. See the release notes for details.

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
minisign -V -P RWRiIo/udHgJ5FEIOvimRF5tc8naCeX/kxWrIAFuEnLZpl5bImmq7Cwr -m Augur_0.3.6_x64-setup.exe
```

The trusted comment must match the manifest version, for example `version:0.3.6`.

## Disclaimer

See DISCLAIMER.md for the full disclaimer.
