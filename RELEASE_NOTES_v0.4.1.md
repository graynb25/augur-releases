# Augur v0.4.1

Hotfix for v0.4.0. If you installed v0.4.0, the meter stayed on Waiting for AION 2: the v0.4.0 package contained an older capture bridge that the new app could not start. v0.4.1 ships the correct bridge, and the release build now refuses to package a bridge or updater whose version does not match.

## Downloads

- Installer: [Augur_0.4.1_x64-setup.exe](https://github.com/graynb25/augur-releases/releases/download/v0.4.1/Augur_0.4.1_x64-setup.exe) (24,775,798 bytes, SHA-256 `2625b1c11eec710c66b3ee07d7be715cc53a6d72c6708ed2ad3f56cee8839381`)
- Portable zip: [Augur_0.4.1_portable_x64.zip](https://github.com/graynb25/augur-releases/releases/download/v0.4.1/Augur_0.4.1_portable_x64.zip) (31,636,702 bytes, SHA-256 `c1ae7c8129f9bf7088d0be3233ac9da65c5e021bae391bcfc3970fe5d6049973`)
- Checksums: [SHA256SUMS.txt](https://github.com/graynb25/augur-releases/releases/download/v0.4.1/SHA256SUMS.txt) (365 bytes, SHA-256 `e873d263fd1b699e19f9c8f8d4c66534a8a528d6fb50ba23a331041fe3a0ff38`)
- Signed update manifest: [latest.json](https://github.com/graynb25/augur-releases/releases/download/v0.4.1/latest.json) (1,166 bytes, SHA-256 `529c397109e7a75b6f5ec86a64925edb1b0b77738f44bec8dd0c31f28a681dc4`)
- Signature file: [Augur_0.4.1_x64-setup.exe.minisig](https://github.com/graynb25/augur-releases/releases/download/v0.4.1/Augur_0.4.1_x64-setup.exe.minisig) (279 bytes, SHA-256 `55c2bf18d4a101da1d5d6cf31a500fd423bfc87b2d3369ebef74cc005752035e`)

## What changed in v0.4.1

- The meter detects the game again after updating. The bridge and updater in the package are the v0.4.1 builds.
- The Waiting for AION 2 card now appears at your saved meter position instead of the top-left corner.

Everything from v0.4.0 is included: combat history (off by default; turn on Record combat history in Settings) and the meter changes. See the [v0.4.0 notes](RELEASE_NOTES_v0.4.0.md).

Requirements: Windows 10 or 11 x64, Aion 2, and Npcap for passive local capture. The installer is unsigned, so SmartScreen may warn; verify the SHA-256 before running.