# Augur v0.3.4

HUD revamp and reliability release for Augur, a passive packet-capture HUD overlay for Aion 2 on Windows. This release is for Windows 10 and 11 x64.

## Downloads

- Installer: [Augur_0.3.4_x64-setup.exe](https://github.com/graynb25/augur-releases/releases/download/v0.3.4/Augur_0.3.4_x64-setup.exe) (23,336,271 bytes, SHA-256 `3797322b602300fedba9e6368c15c191ca6ebb3c8a4866e3ac3ab07ed35f87f2`)
- Portable zip: [Augur_0.3.4_portable_x64.zip](https://github.com/graynb25/augur-releases/releases/download/v0.3.4/Augur_0.3.4_portable_x64.zip) (30,042,503 bytes, SHA-256 `1f129b4b55534b0ac5be30d92d5bf7e520682e24a2bc55ee572c977654c6633e`)
- Checksums: [SHA256SUMS.txt](https://github.com/graynb25/augur-releases/releases/download/v0.3.4/SHA256SUMS.txt) (365 bytes, SHA-256 `698a4d8541d59d02a1c03e57a0c0f9e0babd3dfeae026890ad20b0f8e385b25c`)
- Signed update manifest: [latest.json](https://github.com/graynb25/augur-releases/releases/download/v0.3.4/latest.json) (2,840 bytes, SHA-256 `3e25ec5a71b8a58c54f3f3d69bb7720d7be9532cee4ca730d5ba129c0a0c1f7c`)
- Signature file: [Augur_0.3.4_x64-setup.exe.minisig](https://github.com/graynb25/augur-releases/releases/download/v0.3.4/Augur_0.3.4_x64-setup.exe.minisig) (279 bytes, SHA-256 `30d64f6c4d2c3470fa71f162655bed7963848a480ceb20eeba64127461667e8f`)

## What changed in v0.3.4

- **Meter visuals refreshed.** The combat HUD was revamped for clearer reading in fights: the boss HP bar now uses a tone-glass look with health-based color, proved HP notch markers only where proved (Eternal Ludra 50/25/15), and blood-red low-HP/wipe/dead treatment. Stagger states are clearer and show honest "no data" instead of fake recovery. Target, party, idle and footer typography/layout were polished, including a ring-dot idle mark with version text, party leader row styling, a target connector/entrance polish, and latency bars/ms that keep their own band colors (unknown latency shows bars only, no Ping/n/a label).
- **Warnings and resource cards clearer.** Boss warning cards were redesigned with clearer stage timing/countdown presentation and "boss hp 50%" / "boss hp 25%" threshold badges where applicable. The hidden cube card is now a gold resource card with elapsed age; key count appears only when proved by live data.
- **Layout editor and settings improvements.** The editor drag no longer sticks to guides, Boss header and Party DPS can be placed independently, and default overlay positions were adjusted (target centered under the boss bar, warnings below target, other overlays arranged to keep the center clear). The editor dock is regrouped into Placement, Look and Behavior with live value chips and drag/snap visuals. Settings got a visual polish and a new "State edges" toggle (default on) for calm/caution/critical edge accents on key HUD surfaces.
- **Menu hiding coverage expanded.** Overlay hiding now covers additional menu/panel cases seen after v0.3.3, including the Expedition side panel, Kromede post-clear/reward/commend/dialog cases, the Select Server planet screen, and Reda/Kromede clear-panel alignment cases, with a short post-clear transition hold to cover exit wings/loading flashes.
- **Capture and install reliability.** The capture helper now prefers physical/usable network adapters and avoids Hyper-V/virtual/VPN/loopback-style adapters, fixing cases where a virtual adapter was selected and no game traffic was captured. Release packages now bundle the required x64 VC runtime DLLs, fixing clean-machine launches that failed when the VC runtime was missing.
- **Stability and data fixes.** Bridge memory growth was reduced in a measured long replay, and long-session/capture handling stability was improved. Selected non-Ludra boss warning rows were added for Submerged Life Temple stages 2-3 (Gauss/Kalgolem) and Siliator casts with honest "Incoming attack" placeholders where names are not verified; generic fallback still covers other catalog bosses. Ludra named mechanics are unchanged.

## Requirements

- Windows 10 or 11 x64 and the installed Aion 2 client.
- Npcap installed with the WinPcap API compatible option. Augur uses Npcap for passive local capture only; it does not inject packets, modify the game client or automate gameplay.
- The installer is not code signed yet, so Windows SmartScreen or antivirus software may show a warning. Verify the SHA-256 and signature before running.
- No Python installation is needed. The installer and portable zip bundle the pinned Python 3.12.10 embeddable runtime for the passive capture helper.

## Install and first run

- Run `Augur_0.3.4_x64-setup.exe`. The installer is per-user and needs no administrator rights. It installs to `%LOCALAPPDATA%\Programs\Augur` with a Start Menu shortcut and an optional desktop shortcut, plus an uninstaller.
- Portable: extract `Augur_0.3.4_portable_x64.zip` and run `Augur\augur.exe`. The zip contains a single `Augur\` folder with the same files as the installed layout.
- Upgrading keeps settings and per-character counters. You can update in the app with Update alerts enabled (Settings > Update alerts > Check now > Download update > Install and restart), or run the v0.3.4 installer over the existing install.
- A normal launch starts live, starts a fresh passive capture helper when no live writer lease exists, and attaches to an existing capture only when its writer is provably alive.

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
minisign -V -P RWRiIo/udHgJ5FEIOvimRF5tc8naCeX/kxWrIAFuEnLZpl5bImmq7Cwr -m Augur_0.3.4_x64-setup.exe
```

The trusted comment must read `version:0.3.4`. The public key id is `E4097874EE8F2262`.

## Disclaimer

See [DISCLAIMER.md](https://github.com/graynb25/augur-releases/blob/main/DISCLAIMER.md). Augur is an independent fan-made project. It is not affiliated with, sponsored by or endorsed by NCSOFT or the publishers of Aion 2. Use it at your own risk and follow the rules of whatever you play.