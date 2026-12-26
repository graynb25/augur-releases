# Augur v0.3.8

Feature and fix release for Augur, a passive packet-capture HUD overlay for Aion 2 on Windows. This release shows your party when the meter is opened mid-run, adds Boss DPS for world bosses and raids with players outside your group, adds the Abyss Air Raid bosses, refreshes status names for client 2.0.17, and makes the footer RAM figure match Task Manager. This release is for Windows 10 and 11 x64.

## Downloads

- Installer: [Augur_0.3.8_x64-setup.exe](https://github.com/graynb25/augur-releases/releases/download/v0.3.8/Augur_0.3.8_x64-setup.exe) (23,355,596 bytes, SHA-256 `5b33169e8f675e54f2529f9dfd60483a6f3646d6f8a5d07541d20c859bcb8f1e`)
- Portable zip: [Augur_0.3.8_portable_x64.zip](https://github.com/graynb25/augur-releases/releases/download/v0.3.8/Augur_0.3.8_portable_x64.zip) (30,076,370 bytes, SHA-256 `b4012ed00128d2ab027daeda26f9ce90e5159a1864cee84a10b207c791616eb8`)
- Checksums: [SHA256SUMS.txt](https://github.com/graynb25/augur-releases/releases/download/v0.3.8/SHA256SUMS.txt) (365 bytes, SHA-256 `742360a750b3ef0fca624ea112690e258c4fb07ad905df3173f23655997fc76a`)
- Signed update manifest: [latest.json](https://github.com/graynb25/augur-releases/releases/download/v0.3.8/latest.json) (1,912 bytes, SHA-256 `8eb0e4a195cf4798151dac7f0f42cf61375a8f78b309edaa39f0c211106070ef`)
- Signature file: [Augur_0.3.8_x64-setup.exe.minisig](https://github.com/graynb25/augur-releases/releases/download/v0.3.8/Augur_0.3.8_x64-setup.exe.minisig) (279 bytes, SHA-256 `a89fe0eb37e973568112fc90cf6bfcda3f6cde82a49e0c4e4545c56535f35e16`)

## What changed in v0.3.8

- **Party shows when the meter is opened mid-run.** Previously, starting Augur after the party had formed showed only you until a fresh roster arrived. Party and force HP updates now count members as provisional party rows until the full roster is seen, so party DPS appears right away.
- **Boss DPS for world bosses and raids.** On a recognised boss, the plate now shows you, your party or force, and the top 10 other players by damage on that boss, titled Boss DPS. Inside your own group it stays Party DPS. A player who joins your force mid-fight moves from the top 10 into your force rows.
- **Abyss Air Raid bosses.** Beritra Air Raiders Captain, Division Commander Radbima, High Commander Nahid and Beritra Strike Force Captain are now in the boss catalog, so these fights lock the boss plate and timings.
- **Client 2.0.17 refresh.** Status names regenerated from the 2.0.17 client data (Cursed Cloud now names its [Player] and [NPC] variants, plus two new statuses). Boss enrage timers were re-checked against the client and are unchanged.
- **Footer RAM matches Task Manager.** The RAM readout now shows the private working set of Augur and its helper processes, the same figure as the Memory column in Task Manager. It previously showed private commit (memory reserved but mostly not in use), which read several times higher. CPU is unchanged.
- **Tests.** All 555 `dps-core`, 82 `augur-bridge`, 72 `augur-updater` and 535 Flutter tests pass (`flutter analyze lib test`: 0 errors, 0 warnings), and the targeted mutations for each change are killed.

## Requirements

- Windows 10 or 11 x64 and the installed Aion 2 client.
- Npcap installed with the WinPcap API compatible option. Augur uses Npcap for passive local capture only; it does not inject packets, modify the game client or automate gameplay.
- The installer is not code signed yet, so Windows SmartScreen or antivirus software may show a warning. Verify the SHA-256 and signature before running.
- No Python installation is needed. The installer and portable zip bundle the pinned Python 3.12.10 embeddable runtime for the passive capture helper.

## Install and first run

- Run `Augur_0.3.8_x64-setup.exe`. The installer is per-user and needs no administrator rights. It installs to `%LOCALAPPDATA%\Programs\Augur` with a Start Menu shortcut and an optional desktop shortcut, plus an uninstaller.
- Portable: extract `Augur_0.3.8_portable_x64.zip` and run `Augur\augur.exe`. The zip contains a single `Augur\` folder with the same files as the installed layout.
- Upgrading keeps settings and per-character counters. You can update in the app with Update alerts enabled (Settings > Update alerts > Check now > Download update > Install and restart), or run the v0.3.8 installer over the existing install.

## Known limits

- The installer is unsigned. Future builds may add code signing.
- Npcap is required for capture. Without it the HUD still opens and the capture helper logs an Npcap status.
- Ping_RS latency updates at the game's normal cadence, about every 10 seconds.
- Select Character camera animation seconds with no game UI anchor remain known misses; some rare menu/loading transitions can still be briefly visible and rely on the fail-safe visible behavior.
- On very long fights the Boss DPS top 10 ranks only the damage still inside the live record window.
- Force groups beyond the first are not yet verified on a real full-force capture.
- A mid-session launch older than six hours with no fresh wire self announcement hides the saved identity as unknown instead of showing a potentially stale previous character; a fresh profile update or wire announcement restores it.
- Update alerts are off by default. Enable them in Settings to check this release channel; manual Check now works while enabled.

## Updates

- Enable `Update alerts` in Settings. Augur then reads the signed manifest feed at `https://github.com/graynb25/augur-releases/releases/latest/download/latest.json` (no token, no account), shows a dismissible live notice when a newer version exists, downloads the installer only when you click `Download update`, verifies it, and launches the installer when you choose `Install and restart`.
- Verify the release signature manually:

```
minisign -V -P RWRiIo/udHgJ5FEIOvimRF5tc8naCeX/kxWrIAFuEnLZpl5bImmq7Cwr -m Augur_0.3.8_x64-setup.exe
```

The trusted comment must read `version:0.3.8`. The public key id is `E4097874EE8F2262`.

## Disclaimer

See [DISCLAIMER.md](https://github.com/graynb25/augur-releases/blob/main/DISCLAIMER.md). Augur is an independent fan project. It is not affiliated with, sponsored by or endorsed by NCSOFT or the publishers of Aion 2. Use it at your own judgment and follow the rules of whatever you play.
