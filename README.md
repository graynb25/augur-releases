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

v0.3.4 was published on 2026-12-24 and is the current build. v0.3.0 was the first public build, v0.3.1 added the tray icon, real app icon and plain-language UI, v0.3.2 fixed Settings clicks, the compact footer, mid-session ping and live capture leases, and v0.3.3 added Select Character/world map menu hiding, hover panel autohide, relay flow rediscovery, newest-profile identity and Shugo/Odyle login updates.

- Release page and notes: https://github.com/graynb25/augur-releases/releases/tag/v0.3.4
- Installer: https://github.com/graynb25/augur-releases/releases/download/v0.3.4/Augur_0.3.4_x64-setup.exe (23,336,271 bytes, SHA-256 `3797322b602300fedba9e6368c15c191ca6ebb3c8a4866e3ac3ab07ed35f87f2`)
- Portable zip: https://github.com/graynb25/augur-releases/releases/download/v0.3.4/Augur_0.3.4_portable_x64.zip (30,042,503 bytes, SHA-256 `1f129b4b55534b0ac5be30d92d5bf7e520682e24a2bc55ee572c977654c6633e`)
- Checksums: [SHA256SUMS.txt](SHA256SUMS.txt)
- Update manifest: [latest.json](latest.json)
- Release notes: [RELEASE_NOTES_v0.3.4.md](RELEASE_NOTES_v0.3.4.md)
- Previous release: https://github.com/graynb25/augur-releases/releases/tag/v0.3.3

v0.3.4 refreshes the combat meter with a tone-glass boss HP bar, clearer stagger and alert cards, a gold hidden-cube card, signal-state edge accents, latency band colors and footer heartbeat, refreshed idle/party typography, target connector and entrance polish, and a regrouped editor dock with live value chips plus a Settings visual polish pass. It also fixes layout editor drag sticking and independent Boss/Party overlay placement, expands menu hiding for Expedition, Kromede post-clear and Select Server cases, improves capture adapter selection and clean-machine VC runtime bundling, and reduces bridge memory growth in a measured long replay. See the release notes for details.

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
minisign -V -P RWRiIo/udHgJ5FEIOvimRF5tc8naCeX/kxWrIAFuEnLZpl5bImmq7Cwr -m Augur_0.3.4_x64-setup.exe
```

The trusted comment must match the manifest version, for example `version:0.3.4`.

## Disclaimer

See DISCLAIMER.md for the full disclaimer.
