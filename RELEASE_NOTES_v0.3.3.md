# Augur v0.3.3

Correctness release for Augur, a passive packet-capture HUD overlay for Aion 2 on Windows. This release is for Windows 10 and 11 x64.

## Downloads

- Installer: [Augur_0.3.3_x64-setup.exe](https://github.com/graynb25/augur-releases/releases/download/v0.3.3/Augur_0.3.3_x64-setup.exe) (22,632,886 bytes, SHA-256 `39f4e1f89145f2bbac78192b4f9f68965f77931d8af3b5decd403d6010b2c1b0`)
- Portable zip: [Augur_0.3.3_portable_x64.zip](https://github.com/graynb25/augur-releases/releases/download/v0.3.3/Augur_0.3.3_portable_x64.zip) (28,937,142 bytes, SHA-256 `2e97ffcf262bede7c430c501eb2e585763df0b5dfc425d91fb0e79805b0e3694`)
- Checksums: [SHA256SUMS.txt](https://github.com/graynb25/augur-releases/releases/download/v0.3.3/SHA256SUMS.txt)
- Signed update manifest: [latest.json](https://github.com/graynb25/augur-releases/releases/download/v0.3.3/latest.json)
- Signature file: [Augur_0.3.3_x64-setup.exe.minisig](https://github.com/graynb25/augur-releases/releases/download/v0.3.3/Augur_0.3.3_x64-setup.exe.minisig)

## What changed in v0.3.3

- **Menu hiding for Select Character and world map transitions.** Native menu hiding now covers the edge-only Start Game button marker on Select Character and the bright parchment world map transition marker, with the chrome grid search restricted to the fixed screen-space chrome anchors. Existing menus keep their coverage.
- **Footer slot and ping band colors.** When latency is missing, the footer now shows the signal bars only, then the separator, then FPS, so FPS never sits in the ping slot. With latency present the footer remains bars plus ms, separator, FPS. Band colors are unchanged: below 80 ms green with four bars, 80 to 149 ms yellow with three bars, 150 to 199 ms orange with two bars, 200 ms and above red with one bar; bars and ms share the band color. No Ping wording or n/a labels appear anywhere in the meter or hover panel.
- **Hover options panel hides reliably.** Clicking a panel button or returning from Edit layout no longer pins the options panel open through latched focus. Native and region leave clear focus, focus alone no longer shows the panel, and returning from Settings or Edit layout clears transient hover, focus and drag state.
- **Live flow discovery and identity.** Launching Augur before login now follows the new ExitLag relay pair when the game opens its world connection while the sparse login connection is still present, so login roster, selection, appear records and ping responses decode live. Mid-session identity selects the newest observation across the QuestLog characters profile, combat-log self event and NotMeter outbox instead of an older combat log, and a six hour launch-reference freshness gate keeps a stale previous character hidden before login until a fresh profile update or wire self announcement arrives.
- **Shugo keys and Odyle energy at login and on switch.** The login ticket list is decoded as soon as the relay flow is followed; fresh single-ticket updates change only their counter; character switches use fresh burst values and per-character cache entries; a mid-session launch hydrates only the resolved current character and never reuses another character's values.
- Carries the v0.3.2 fixes: Settings and update buttons respond to clicks, the compact meter shows only signal bars plus ms with no overlap, ping appears after mid-session attach, and identity refreshes after login.
- Regression tests and mutation checks expanded to 22 mutations, including footer separators, ping band color, hover focus paths, relay flow rediscovery, newest-profile identity and per-character resource cache updates.

## Requirements

- Windows 10 or 11 x64 and the installed Aion 2 client.
- Npcap installed with the WinPcap API compatible option. Augur uses Npcap for passive local capture only; it does not inject packets, modify the game client or automate gameplay.
- The installer is not code signed yet, so Windows SmartScreen or antivirus software may show a warning. Verify the SHA-256 before running.
- No Python installation is needed. The installer and portable zip bundle the pinned Python 3.12.10 embeddable runtime for the passive capture helper.

## Install and first run

- Run `Augur_0.3.3_x64-setup.exe`. The installer is per-user and needs no administrator rights. It installs to `%LOCALAPPDATA%\Programs\Augur` with a Start Menu shortcut and an optional desktop shortcut, plus an uninstaller.
- Portable: extract `Augur_0.3.3_portable_x64.zip` and run `Augur\augur.exe`. The zip contains a single `Augur\` folder with the same files as the installed layout.
- Upgrading keeps settings and per-character counters. You can update in the app with Update alerts enabled (Settings > Update alerts > Check now > Download update > Install and restart), or run the v0.3.3 installer over the existing install.
- A normal launch starts live, starts a fresh passive capture helper when no live writer lease exists, and attaches to an existing capture only when its writer is provably alive.

## Known limits

- The installer is unsigned. Future builds may add code signing.
- Npcap is required for capture. Without it the HUD still opens and the capture helper logs an Npcap status.
- Ping_RS latency updates at the game's normal cadence, about every 10 seconds.
- Select Character camera animation seconds with no game UI anchor remain known misses; some rare menu states rely on the fail-safe visible behavior.
- A mid-session launch older than six hours with no fresh wire self announcement hides the saved identity as unknown instead of showing a potentially stale previous character; a fresh profile update or wire announcement restores it.
- Update alerts are off by default. Enable them in Settings to check this release channel; manual Check now works while enabled.

## Updates

- Enable `Update alerts` in Settings. Augur then reads the signed manifest feed at `https://github.com/graynb25/augur-releases/releases/latest/download/latest.json` (no token, no account), shows a dismissible live notice when a newer version exists, downloads the installer only when you click `Download update`, verifies it, and launches the installer when you click `Install and restart`.
- Verify the release signature manually:

```
minisign -V -P RWRiIo/udHgJ5FEIOvimRF5tc8naCeX/kxWrIAFuEnLZpl5bImmq7Cwr -m Augur_0.3.3_x64-setup.exe
```

The trusted comment must read `version:0.3.3`. The public key id is `E4097874EE8F2262`.

## Disclaimer

See [DISCLAIMER.md](https://github.com/graynb25/augur-releases/blob/main/DISCLAIMER.md). Augur is an independent fan-made project. It is not affiliated with, sponsored by or endorsed by NCSOFT or the publishers of Aion 2. Use it at your own risk and follow the rules of whatever you play.
