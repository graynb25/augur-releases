# Augur v0.3.6

Polish and performance release for Augur, a passive packet-capture HUD overlay for Aion 2 on Windows. This release fixes the floating gold squares beside Hidden cube cards, compacts the Target, Alert, and Combat meter overlays while keeping the revamp styling and features, fixes leader DPS `/s` clipping, and eliminates a periodic synchronous `tasklist.exe` stall in the live bridge. This release is for Windows 10 and 11 x64.

## Downloads

- Installer: [Augur_0.3.6_x64-setup.exe](https://github.com/graynb25/augur-releases/releases/download/v0.3.6/Augur_0.3.6_x64-setup.exe) (23,336,841 bytes, SHA-256 `b24a570ff9915ee2c17b6fcd6eeb874b98284f07eee13e4d2a9102594602f803`)
- Portable zip: [Augur_0.3.6_portable_x64.zip](https://github.com/graynb25/augur-releases/releases/download/v0.3.6/Augur_0.3.6_portable_x64.zip) (30,051,100 bytes, SHA-256 `bc78b3c61c0ab7f6df922ce8a7ef47019a1c1fa075bb7e237b4f26d6e41bce1f`)
- Checksums: [SHA256SUMS.txt](https://github.com/graynb25/augur-releases/releases/download/v0.3.6/SHA256SUMS.txt) (365 bytes, SHA-256 `c3bed9536f16f09c26d729407af6362204bb48f0408852ef1f5a123115066232`)
- Signed update manifest: [latest.json](https://github.com/graynb25/augur-releases/releases/download/v0.3.6/latest.json) (2,337 bytes, SHA-256 `7fa2dc2647323bcbfaf0001f91dfef058a9c0a951ef73eed45c14d81370512f2`)
- Signature file: [Augur_0.3.6_x64-setup.exe.minisig](https://github.com/graynb25/augur-releases/releases/download/v0.3.6/Augur_0.3.6_x64-setup.exe.minisig) (279 bytes, SHA-256 `57aef53be3f38afda302236f430a4edb8e7e9eb1dcbfd86893a34f9a59236e13`)

## What changed in v0.3.6

- **Fixed floating gold squares beside Hidden cube cards (`CubeCard`).** The pulsing halo `Stack` lacked `fit: StackFit.expand`, collapsing its two `OuterBandPainter` children to `0x0` and drawing inverted 60x60 gold squares next to each card. Both layers now expand to fill the card + outer inset, and `OuterBandPainter.paint` guards against undersized canvases.
- **Compacted Target overlay (`TargetFloater`).** Non-eye target cards now size snugly to their content instead of stretching to 340px, staying centered inside the target slot with tighter horizontal padding and keeping the mechanic-blue rail/icon/HP bar look. Fixed eye card player name layout so it uses full remaining width instead of splitting 50/50 with a spacer.
- **Compacted Alert cards (`AlertCardView`) into horizontal revamp pills.** Keeps the stage rail, sigil tile, kind border, scrim, threshold badge, countdown, and flush bottom progress bar in one compact horizontal row (~37px tall instead of ~64px) without stretching short cards to full width (`maxWidth: 480` lets `"Incoming attack Move out of the circle"` fit cleanly while short cards stay narrow).
- **Tightened Combat meter and fixed leader DPS `/s` clipping.** `BossPlate` and `PartyPlate` tighten from 452px to 420px wide (28px HP bar height, keeping the 16px notch ruler intact). Numeric columns in `PartyPlate` now use `FittedBox(fit: BoxFit.scaleDown)` with `TextOverflow.visible` on the leader DPS column so `/s` never clips next to share percentage.
- **Eliminated periodic synchronous stall in the live bridge.** Replaced `tasklist.exe` subprocess spawning (~427ms stall every 10s inside `aion_process_running`) with a direct Win32 Toolhelp32 process scan (`dps_core::metrics::process_name_running`), and replaced per-record JSON `.to_string()` allocations in `record_fingerprint_hash` with a direct structural `hash_json_value` walk.
- **Tests and mutations.** All 531 Flutter tests pass (`flutter analyze lib test --no-fatal-infos`: 0 errors, 0 warnings), Rust `dps-core` and `augur-bridge` tests pass, and 4/4 new targeted mutations (`cube-halo-stack-unexpanded`, `compact-target-row-expanded`, `leader-dps-clips-overflow`, `alert-card-minheight-tall`) are killed by regression assertions.

## Requirements

- Windows 10 or 11 x64 and the installed Aion 2 client.
- Npcap installed with the WinPcap API compatible option. Augur uses Npcap for passive local capture only; it does not inject packets, modify the game client or automate gameplay.
- The installer is not code signed yet, so Windows SmartScreen or antivirus software may show a warning. Verify the SHA-256 and signature before running.
- No Python installation is needed. The installer and portable zip bundle the pinned Python 3.12.10 embeddable runtime for the passive capture helper.

## Install and first run

- Run `Augur_0.3.6_x64-setup.exe`. The installer is per-user and needs no administrator rights. It installs to `%LOCALAPPDATA%\Programs\Augur` with a Start Menu shortcut and an optional desktop shortcut, plus an uninstaller.
- Portable: extract `Augur_0.3.6_portable_x64.zip` and run `Augur\augur.exe`. The zip contains a single `Augur\` folder with the same files as the installed layout.
- Upgrading keeps settings and per-character counters. You can update in the app with Update alerts enabled (Settings > Update alerts > Check now > Download update > Install and restart), or run the v0.3.6 installer over the existing install.

## Known limits

- The installer is unsigned. Future builds may add code signing.
- Npcap is required for capture. Without it the HUD still opens and the capture helper logs an Npcap status.
- Ping_RS latency updates at the game's normal cadence, about every 10 seconds.
- Select Character camera animation seconds with no game UI anchor remain known misses; some rare menu/loading transitions can still be briefly visible and rely on the fail-safe visible behavior.
- A mid-session launch older than six hours with no fresh wire self announcement hides the saved identity as unknown instead of showing a potentially stale previous character; a fresh profile update or wire announcement restores it.
- Update alerts are off by default. Enable them in Settings to check this release channel; manual Check now works while enabled.

## Updates

- Enable `Update alerts` in Settings. Augur then reads the signed manifest feed at `https://github.com/graynb25/augur-releases/releases/latest/download/latest.json` (no token, no account), shows a dismissible live notice when a newer version exists, downloads the installer only when you click `Download update`, verifies it, and launches the installer when you choose `Install and restart`.
- Verify the release signature manually:

```
minisign -V -P RWRiIo/udHgJ5FEIOvimRF5tc8naCeX/kxWrIAFuEnLZpl5bImmq7Cwr -m Augur_0.3.6_x64-setup.exe
```

The trusted comment must read `version:0.3.6`. The public key id is `E4097874EE8F2262`.

## Disclaimer

See [DISCLAIMER.md](https://github.com/graynb25/augur-releases/blob/main/DISCLAIMER.md). Augur is an independent fan project. It is not affiliated with, sponsored by or endorsed by NCSOFT or the publishers of Aion 2. Use it at your own judgment and follow the rules of whatever you play.
