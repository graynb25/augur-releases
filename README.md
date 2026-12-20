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

v0.3.1 was published on 2026-12-20 and is the current build. v0.3.0 was the first public build.

- Release page and notes: https://github.com/graynb25/augur-releases/releases/tag/v0.3.1
- Installer: https://github.com/graynb25/augur-releases/releases/download/v0.3.1/Augur_0.3.1_x64-setup.exe (22,604,835 bytes, SHA-256 `ba4c417021e8692569417a6bcc7597adb9783841120f073389b0375aa362d79b`)
- Portable zip: https://github.com/graynb25/augur-releases/releases/download/v0.3.1/Augur_0.3.1_portable_x64.zip (28,908,031 bytes, SHA-256 `d4e21a07b2becab908315d69ed83e58afa25c7169601a00399aeb0c8996e3f56`)
- Checksums: [SHA256SUMS.txt](SHA256SUMS.txt)
- Update manifest: [latest.json](latest.json)
- Release notes: [RELEASE_NOTES_v0.3.1.md](RELEASE_NOTES_v0.3.1.md)
- Previous release: https://github.com/graynb25/augur-releases/releases/tag/v0.3.0

v0.3.1 fixes the shell polish issues found in the first live test of v0.3.0: it removes the developer control strip from normal launches, replaces the stock Flutter icon with the Augur brand icon on the app, installer and shortcut, adds a native system tray icon with Settings, Edit layout, Reset meter position and Exit Augur, and replaces technical wording in user-facing screens with plain language. See the release notes for details.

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
minisign -V -P RWRiIo/udHgJ5FEIOvimRF5tc8naCeX/kxWrIAFuEnLZpl5bImmq7Cwr -m Augur_0.3.1_x64-setup.exe
```

The trusted comment must match the manifest version, for example `version:0.3.1`.

## Disclaimer

See DISCLAIMER.md for the full disclaimer.
