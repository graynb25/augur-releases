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

v0.3.2 was published on 2026-12-20 and is the current build. v0.3.0 was the first public build and v0.3.1 added the tray icon, real app icon and plain-language UI.

- Release page and notes: https://github.com/graynb25/augur-releases/releases/tag/v0.3.2
- Installer: https://github.com/graynb25/augur-releases/releases/download/v0.3.2/Augur_0.3.2_x64-setup.exe (22,625,130 bytes, SHA-256 `4c936707e4e66cb90d79b4e74ff70647f7fffdc5dd5d2eab34395928b9a08390`)
- Portable zip: https://github.com/graynb25/augur-releases/releases/download/v0.3.2/Augur_0.3.2_portable_x64.zip (28,930,941 bytes, SHA-256 `f43870ad47089793c18033bbf49366082b7680f25828826acd92ba589d3d040f`)
- Checksums: [SHA256SUMS.txt](SHA256SUMS.txt)
- Update manifest: [latest.json](latest.json)
- Release notes: [RELEASE_NOTES_v0.3.2.md](RELEASE_NOTES_v0.3.2.md)
- Previous release: https://github.com/graynb25/augur-releases/releases/tag/v0.3.1

v0.3.2 fixes Settings and update buttons not responding to clicks, restores the compact meter footer to the accepted v0.2.6 look with only the signal bars and ms number (no Ping text), restores real measured ping when launching while the game is already open, and rejects dead capture files through live writer leases so a fresh capture starts and identity/ping keep updating. See the release notes for details.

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
minisign -V -P RWRiIo/udHgJ5FEIOvimRF5tc8naCeX/kxWrIAFuEnLZpl5bImmq7Cwr -m Augur_0.3.2_x64-setup.exe
```

The trusted comment must match the manifest version, for example `version:0.3.2`.

## Disclaimer

See DISCLAIMER.md for the full disclaimer.
