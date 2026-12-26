# Augur v0.3.9

Fix release for Augur, a passive packet-capture HUD overlay for Aion 2 on Windows. This release fixes two boss tracking bugs found in real raid runs: a corrupt boss HP reading that skipped the Eternal Ludra bingo gates, and a boss that stayed idle when it reused the id of an earlier summon. This release is for Windows 10 and 11 x64.

## Downloads

- Installer: [Augur_0.3.9_x64-setup.exe](https://github.com/graynb25/augur-releases/releases/download/v0.3.9/Augur_0.3.9_x64-setup.exe) (23,364,833 bytes, SHA-256 `a2753e89ea26d09cc6f28337f0f5b84056ffaac0c4572a4953d99c132fdeb807`)
- Portable zip: [Augur_0.3.9_portable_x64.zip](https://github.com/graynb25/augur-releases/releases/download/v0.3.9/Augur_0.3.9_portable_x64.zip) (30,081,186 bytes, SHA-256 `3f8ecd3f0e0821e818e00d14478ebd94804138fd76669549e6a741ec5a0217d8`)
- Checksums: [SHA256SUMS.txt](https://github.com/graynb25/augur-releases/releases/download/v0.3.9/SHA256SUMS.txt) (365 bytes, SHA-256 `b8a384ee24f9d3672b18cf215844975cb7d80edf2aecfdbec30759439fa887d4`)
- Signed update manifest: [latest.json](https://github.com/graynb25/augur-releases/releases/download/v0.3.9/latest.json) (1,868 bytes, SHA-256 `fb3552507d6671fd7c1289936a87008acf2448e7df33f411c0a8a8692c46ee12`)
- Signature file: [Augur_0.3.9_x64-setup.exe.minisig](https://github.com/graynb25/augur-releases/releases/download/v0.3.9/Augur_0.3.9_x64-setup.exe.minisig) (279 bytes, SHA-256 `ea0a9dd56b35d2c0f9df81d2b8e67a3ed90e69eb2528c4d828f494ab79f19291`)

## What changed in v0.3.9

- **Eternal Ludra bingo gates no longer skip.** One corrupt HP reading (a damaged duplicate packet carrying about 193 billion HP) could become the boss's max HP for that pull. The boss plate then showed almost 0 percent from the start and the bingo panel jumped straight to the close phase, so the 50 and 25 percent gates never fired. Readings far above the boss's known max HP are now discarded; real stage scaling (a few percent above the spawn value) is unaffected.
- **Bosses that reuse an old id are tracked.** The game reuses entity ids. When a boss spawned with the id of a player summon seen earlier in the session, Augur still treated it as that player's summon and the boss plate stayed idle for the whole fight (seen on a Dramata rerun). An id that comes back as a different creature now starts fresh, while summons that briefly re-appear keep crediting damage to their owner.
- **Force groups confirmed.** A real 10-player Eternal Ludra raid shows force group 1 and group 2 rows on every boss.
- **Tests.** All 559 `dps-core`, 82 `augur-bridge`, 72 `augur-updater` and 535 Flutter tests pass (`flutter analyze lib test`: 0 errors, 0 warnings), and the targeted mutations for each fix are killed. Both fixes were replayed against the captured raid runs with the shipped build.

## Requirements

- Windows 10 or 11 x64 and the installed Aion 2 client.
- Npcap installed with the WinPcap API compatible option. Augur uses Npcap for passive local capture only; it does not inject packets, modify the game client or automate gameplay.
- The installer is not code signed yet, so Windows SmartScreen or antivirus software may show a warning. Verify the SHA-256 and signature before running.
- No Python installation is needed. The installer and portable zip bundle the pinned Python 3.12.10 embeddable runtime for the passive capture helper.

## Install and first run

- Run `Augur_0.3.9_x64-setup.exe`. The installer is per-user and needs no administrator rights. It installs to `%LOCALAPPDATA%\Programs\Augur` with a Start Menu shortcut and an optional desktop shortcut, plus an uninstaller.
- Portable: extract `Augur_0.3.9_portable_x64.zip` and run `Augur\augur.exe`. The zip contains a single `Augur\` folder with the same files as the installed layout.
- Upgrading keeps settings and per-character counters. You can update in the app with Update alerts enabled (Settings > Update alerts > Check now > Download update > Install and restart), or run the v0.3.9 installer over the existing install.

## Known limits

- The installer is unsigned. Future builds may add code signing.
- Npcap is required for capture. Without it the HUD still opens and the capture helper logs an Npcap status.
- Ping_RS latency updates at the game's normal cadence, about every 10 seconds.
- Select Character camera animation seconds with no game UI anchor remain known misses; some rare menu/loading transitions can still be briefly visible and rely on the fail-safe visible behavior.
- On very long fights the Boss DPS top 10 ranks only the damage still inside the live record window.
- Force groups 3 and 4 of a 20-player force are not yet verified on a real capture.
- Manager Nasium in Dramata shows no attack callouts yet.
- A mid-session launch older than six hours with no fresh wire self announcement hides the saved identity as unknown instead of showing a potentially stale previous character; a fresh profile update or wire announcement restores it.
- Update alerts are off by default. Enable them in Settings to check this release channel; manual Check now works while enabled.

## Updates

- Enable `Update alerts` in Settings. Augur then reads the signed manifest feed at `https://github.com/graynb25/augur-releases/releases/latest/download/latest.json` (no token, no account), shows a dismissible live notice when a newer version exists, downloads the installer only when you click `Download update`, verifies it, and launches the installer when you choose `Install and restart`.
- Verify the release signature manually:

```
minisign -V -P RWRiIo/udHgJ5FEIOvimRF5tc8naCeX/kxWrIAFuEnLZpl5bImmq7Cwr -m Augur_0.3.9_x64-setup.exe
```

The trusted comment must read `version:0.3.9`. The public key id is `E4097874EE8F2262`.

## Disclaimer

See [DISCLAIMER.md](https://github.com/graynb25/augur-releases/blob/main/DISCLAIMER.md). Augur is an independent fan project. It is not affiliated with, sponsored by or endorsed by NCSOFT or the publishers of Aion 2. Use it at your own judgment and follow the rules of whatever you play.
