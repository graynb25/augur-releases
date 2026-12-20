# Augur v0.3.2

Correctness and shell-polish release for Augur, a passive packet-capture HUD overlay for Aion 2 on Windows. This release is for Windows 10 and 11 x64.

## Downloads

- Installer: [Augur_0.3.2_x64-setup.exe](https://github.com/graynb25/augur-releases/releases/download/v0.3.2/Augur_0.3.2_x64-setup.exe) (22,625,130 bytes, SHA-256 `4c936707e4e66cb90d79b4e74ff70647f7fffdc5dd5d2eab34395928b9a08390`)
- Portable zip: [Augur_0.3.2_portable_x64.zip](https://github.com/graynb25/augur-releases/releases/download/v0.3.2/Augur_0.3.2_portable_x64.zip) (28,930,941 bytes, SHA-256 `f43870ad47089793c18033bbf49366082b7680f25828826acd92ba589d3d040f`)
- Checksums: [SHA256SUMS.txt](https://github.com/graynb25/augur-releases/releases/download/v0.3.2/SHA256SUMS.txt)
- Signed update manifest: [latest.json](https://github.com/graynb25/augur-releases/releases/download/v0.3.2/latest.json)
- Signature file: [Augur_0.3.2_x64-setup.exe.minisig](https://github.com/graynb25/augur-releases/releases/download/v0.3.2/Augur_0.3.2_x64-setup.exe.minisig)

## What changed in v0.3.2

- **Settings and update controls now respond to clicks.** Entering Settings cleared the play-mode hover islands only in Dart, while the native runner still held the old live-meter rectangles and returned click-through outside them. Entering Settings (and the editor) now clears the native hover rectangles before making the window interactive. Live proof: the update alerts switch toggled, persisted, and the update check reported up to date.
- **Compact meter footer matches v0.2.6.** The latency element is only the phone-style signal bars plus the ms value (for example `87ms`). The invented `ping n/a` label and `Ping unavailable.` copy are removed everywhere; when latency is missing only the bars show, with no text or separator. FPS, CPU and RAM sit on one aligned line with a fixed 12 px gap and no overlap.
- **Ping restored when launching with the game open.** Mid-session attach now primes the real Ping_RS (13827) and clock-sync (822) trackers from a bounded recent capture tail inside the 30-second lifetime, with no fabricated value. The frozen owner capture decoded 18 valid Ping_RS responses at 65 to 68 ms and zero valid 822 frames.
- **Dead captures are never attached.** The capture helper and bridge now require `augur-capture-lease-v1` writer leases (matching path, live PID, advancing sequence across a short probe) before attaching to an existing capture. A fresh pcap whose writer died is rejected and a new helper starts a fresh pcap without deleting the old one. This also fixes the stale character name after logging in from the main menu, which was caused by the app being stuck on a dead capture and never receiving the new login or character-select packets.
- **Regression tests and mutation checks added to CI.** Seven mutations that reintroduce the fixed bugs are applied by `scripts/mutation_check.py`; the targeted regression tests must fail with real test failures, and the working tree is restored byte-for-byte. CI runs the mutation checks after Flutter tests and before packaging checks.
- Version anchors, update tests and disposable-AppId test isolation are updated for 0.3.2.

## Requirements

- Windows 10 or 11 x64 and the installed Aion 2 client.
- Npcap installed with the WinPcap API compatible option. Augur uses Npcap for passive local capture only; it does not inject packets, modify the game client or automate gameplay.
- The installer is not code signed yet, so Windows SmartScreen or antivirus software may show a warning. Verify the SHA-256 before running.
- No Python installation is needed. The installer and portable zip bundle the pinned Python 3.12.10 embeddable runtime for the passive capture helper.

## Install and first run

- Run `Augur_0.3.2_x64-setup.exe`. The installer is per-user and needs no administrator rights. It installs to `%LOCALAPPDATA%\Programs\Augur` with a Start Menu shortcut and an optional desktop shortcut, plus an uninstaller.
- Portable: extract `Augur_0.3.2_portable_x64.zip` and run `Augur\augur.exe`. The zip contains a single `Augur\` folder with the same files as the installed layout.
- Upgrading keeps settings and per-character counters. You can update in the app with Update alerts enabled (Settings > Update alerts > Check now > Download update > Install and restart), or run the v0.3.2 installer over the existing install.
- A normal launch starts live, starts a fresh passive capture helper when no live writer lease exists, and attaches to an existing capture only when its writer is provably alive.

## Known limits

- The installer is unsigned. Future builds may add code signing.
- Npcap is required for capture. Without it the HUD still opens and the capture helper logs an Npcap status.
- A fresh capture started after login receives the next Ping_RS response at the game's normal cadence (about 10 seconds in the frozen capture) before the numeric ping appears.
- Menu hiding was verified offline and in a fake-game harness. Select Character camera animation seconds and the 03:44 world map transition remain known misses; some rare menu states rely on the fail-safe visible behavior.
- Update alerts are off by default. Enable them in Settings to check this release channel; manual Check now works while enabled.

## Updates

- Enable `Update alerts` in Settings. Augur then reads the signed manifest feed at `https://github.com/graynb25/augur-releases/releases/latest/download/latest.json` (no token, no account), shows a dismissible live notice when a newer version exists, downloads the installer only when you click `Download update`, verifies it, and launches the installer when you click `Install and restart`.
- Verify the release signature manually:

```
minisign -V -P RWRiIo/udHgJ5FEIOvimRF5tc8naCeX/kxWrIAFuEnLZpl5bImmq7Cwr -m Augur_0.3.2_x64-setup.exe
```

The trusted comment must read `version:0.3.2`. The public key id is `E4097874EE8F2262`.

## Disclaimer

See [DISCLAIMER.md](https://github.com/graynb25/augur-releases/blob/main/DISCLAIMER.md). Augur is an independent fan-made project. It is not affiliated with, sponsored by or endorsed by NCSOFT or the publishers of Aion 2. Use it at your own risk and follow the rules of whatever you play.
