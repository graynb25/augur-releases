# Augur v0.5.0

A new look for the whole app, a better History and replay, and fixes for the known issues of v0.4.3.

## New

- **New design.** The meter, the cards, History, Settings and the layout editor share one new look. The boss plate shows a portrait of the boss.
- **Your own Ludra aura.** In Eternal Ludra a card tells you which aura you have: "RED aura (be careful)" or "BLUE aura (be careful)". It stays until your aura ends. The warning for everyone stays as it was.
- **Alert icons.** Ludra attacks have their own icons.
- **Replay.** Lanes show boss attacks, buffs and debuffs on you, debuffs on the boss, stagger and deaths.
- **History list.** One row per raid run and per repeated boss, with boss portraits and the dungeon category and mode. Skills show their real icons and a damage share bar.

## Fixed

- augur now works without ExitLag. Before, it stayed on "Waiting for AION 2" when the game connected directly.
- Boss alerts keep working after a teleport inside a dungeon, such as into the last boss room of Fire Temple.
- Your own row stays marked as yours when the connection changes or drops for a moment.
- A world boss kill is saved in History with its boss, its players and its early alerts.
- Alerts shown live are also in the fight detail in History.
- A wipe no longer cuts a fight short in History, and combat no longer stops during a short pause in damage.
- Side bosses get their own time and DPS, and Hide names also works in the replay.
- With a bigger overlay size the party plate no longer covers the boss plate.

Some fights saved by older versions keep their old numbers.

## Known issues

- With overlay size 2 the target card and the alert cards can cover part of the boss plate at their default places. Move them in the layout editor.
- Changing the overlay size or opacity may not take effect.
- The aura card shows in live play only, not in the replay.

Augur downloads class, boss and skill images from NCSOFT's public image server and keeps them on your PC.

Requirements: Windows 10 or 11 x64, Aion 2, and Npcap for passive local capture. The installer is unsigned, so SmartScreen may warn; verify the SHA-256 before running.
