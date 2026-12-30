# Augur v0.4.3

Fixes for the meter and History.

## What changed in v0.4.3

- **Unknown rows after entering a dungeon.** When the game switched connection, Augur could miss the first data and show unknown players and an empty boss name. It now keeps that data.
- **Party list.** A stale second copy of your own row no longer stays in the list, and a party shows at most five players.
- **Two bosses at once.** The meter stays on the current boss until another boss takes most of the party's damage, instead of jumping between them.
- **History entries.** A fight is saved once per boss instead of being split or duplicated, and its totals belong to that boss.
- **Pull numbers.** They start again in a new dungeon run.
- **History window.** It now opens in front of the game when it was minimized or covered.

Fights saved by older versions stay as they were recorded.

## Known issues

- The Dungeon time can be missing for part of a run.
- Some alerts shown live can be missing from the fight detail in History.
- Your own row is sometimes not marked as yours for part of a run.
- In rare cases a boss kill is not saved, or a History entry has no boss.

Requirements: Windows 10 or 11 x64, Aion 2, and Npcap for passive local capture. The installer is unsigned, so SmartScreen may warn; verify the SHA-256 before running.
