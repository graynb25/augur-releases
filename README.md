# Augur

Augur is a passive packet-capture DPS meter and boss attack warning overlay for Aion 2 on Windows.

## What this repository is

This repository is the distribution and update channel only. It holds release artifacts
and release metadata for Augur:

- installer or portable packages
- release notes
- SHA256SUMS.txt
- static latest.json update metadata

The source repository stays private. No source code, captures, videos, or personal data
are published here.

## Current status

The first planned public build is v0.3.0. No public build has been published yet.
This repository is being prepared while the installer and updater are finalized.

## Updates

The installed app can check for updates on its own. It reads the static latest.json
manifest without any token or account, downloads an update to a temp folder, verifies
its size and SHA-256, and applies the verified update on restart. No specific
installer filename is promised yet.

## Release notes

Release notes accompany each published build.

## Disclaimer

See DISCLAIMER.md for the full disclaimer.
