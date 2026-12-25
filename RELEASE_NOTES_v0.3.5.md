# Augur v0.3.5

Hotfix release for Augur, a passive packet-capture HUD overlay for Aion 2 on Windows. This release fixes the mid-fight boss-drop regression introduced in v0.3.4 and aligns BossPlate stagger break display with observed wire states. This release is for Windows 10 and 11 x64.

## Downloads

- Installer: [Augur_0.3.5_x64-setup.exe](https://github.com/graynb25/augur-releases/releases/download/v0.3.5/Augur_0.3.5_x64-setup.exe) (23,332,622 bytes, SHA-256 `e2cc47de047339ac2d7462c57ae683c33bbe01a8d6b4a21236df7865e5bc27c2`)
- Portable zip: [Augur_0.3.5_portable_x64.zip](https://github.com/graynb25/augur-releases/releases/download/v0.3.5/Augur_0.3.5_portable_x64.zip) (30,045,260 bytes, SHA-256 `cd71758fdda2578dd3174929533ccb72dcbbe0f48676476bc36e54fcce2dbcfa`)
- Checksums: [SHA256SUMS.txt](https://github.com/graynb25/augur-releases/releases/download/v0.3.5/SHA256SUMS.txt) (365 bytes, SHA-256 `49447afa7dd53c435fc126e34e24abf15364367a49962bad2c01125bc8f46889`)
- Signed update manifest: [latest.json](https://github.com/graynb25/augur-releases/releases/download/v0.3.5/latest.json) (2,147 bytes, SHA-256 `b53dfcb9c2753d2301f06ba023eff27c609c5bd8d5c8a626068247e6eff5dae7`)
- Signature file: [Augur_0.3.5_x64-setup.exe.minisig](https://github.com/graynb25/augur-releases/releases/download/v0.3.5/Augur_0.3.5_x64-setup.exe.minisig) (279 bytes, SHA-256 `8933e05e5747bbf3cdcad3babd707ecf1d66ff6d355625045c1acb7532d98aea`)

## What changed in v0.3.5

- **Fixed mid-fight combat meter drop across bosses.** v0.3.4 lowered the live raw record buffer drain trigger from 58,192 to 16,384 records (`LIVE_RECORD_BOUND = 8,192`). During active fights (observed on Gelcos, Nazmun and Atiel in Deus Research Base), draining the boss's one-time `npc_appear` record off the front caused `LiveHudFold::build` to reset encounter state and drop back to the idle meter permanently until the next boss or zone change. `LiveHudFold` now verifies overlapping front-drains with exact suffix hashes and preserves active boss spawn, damage, HP, stagger, enrage, death, target and roster state across trims, while `augur-bridge` now trims after folding each polled batch. Non-overlapping window replacements still reset safely.
- **Fixed stagger break display (`BossPlate`).** Observed wire packets across Gelcos, Nazmun and Atiel emit `stagger.activated: true` while the gauge is still building (`state: 1`), transitioning to `state: 3` only during the actual ~5s stagger break. The violet `Staggered` state now gates on `state == 3` when `state` is present, falling back to `activated` only when `state` is absent.
- **Regression tests and mutations.** Added untrimmed single-spawn front-drain tests across Gelcos, Nazmun and Atiel in `core/tests/bridge_memory_bound_20261220.rs` and `backend/tests/live_memory_bound_20261222.rs`, plus `BossPlate` state-3 stagger tests in `test/revamp_slice1_20261222_test.dart` and matching mutations in `scripts/mutation_check.py` (8/8 targeted mutations killed).

## Requirements

- Windows 10 or 11 x64 and the installed Aion 2 client.
- Npcap installed with the WinPcap API compatible option. Augur uses Npcap for passive local capture only; it does not inject packets, modify the game client or automate gameplay.
- The installer is not code signed yet, so Windows SmartScreen or antivirus software may show a warning. Verify the SHA-256 and signature before running.
- No Python installation is needed. The installer and portable zip bundle the pinned Python 3.12.10 embeddable runtime for the passive capture helper.

## Install and first run

- Run `Augur_0.3.5_x64-setup.exe`. The installer is per-user and needs no administrator rights. It installs to `%LOCALAPPDATA%\Programs\Augur` with a Start Menu shortcut and an optional desktop shortcut, plus an uninstaller.
- Portable: extract `Augur_0.3.5_portable_x64.zip` and run `Augur\augur.exe`. The zip contains a single `Augur\` folder with the same files as the installed layout.
- Upgrading keeps settings and per-character counters. You can update in the app with Update alerts enabled (Settings > Update alerts > Check now > Download update > Install and restart), or run the v0.3.5 installer over the existing install.
- Note on split overlays: starting in v0.3.4, Boss header and Party DPS are independent overlays (default enabled). Disabling both falls back to the combined meter at the `meter` position.

## Known limits

- The installer is unsigned. Future builds may add code signing.
- Npcap is required for capture. Without it the HUD still opens and the capture helper logs an Npcap status.
- Ping_RS latency updates at the game's normal cadence, about every 10 seconds.
- Select Character camera animation seconds with no game UI anchor remain known misses; some rare menu/loading transitions can still be briefly visible and rely on the fail-safe visible behavior.
- A mid-session launch older than six hours with no fresh wire self announcement hides the saved identity as unknown instead of showing a potentially stale previous character; a fresh profile update or wire announcement restores it.
- Update alerts are off by default. Enable them in Settings to check this release channel; manual Check now works while enabled.

## Updates

- Enable `Update alerts` in Settings. Augur then reads the signed manifest feed at `https://github.com/graynb25/augur-releases/releases/latest/download/latest.json` (no token, no account), shows a dismissible live notice when a newer version exists, downloads the installer only when you click `Download update`, verifies it, and launches the installer when you click `Install and restart`.
- Verify the release signature manually:

```
minisign -V -P RWRiIo/udHgJ5FEIOvimRF5tc8naCeX/kxWrIAFuEnLZpl5bImmq7Cwr -m Augur_0.3.5_x64-setup.exe
```

The trusted comment must read `version:0.3.5`. The public key id is `E4097874EE8F2262`.

## Disclaimer

See [DISCLAIMER.md](https://github.com/graynb25/augur-releases/blob/main/DISCLAIMER.md). Augur is an independent fan project. It is not affiliated with, sponsored by or endorsed by NCSOFT or the publishers of Aion 2. Use it at your own judgment and follow the rules of whatever you play.
