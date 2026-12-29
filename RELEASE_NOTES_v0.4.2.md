# Augur v0.4.2

Small update on top of v0.4.1.

## What changed in v0.4.2

- **History is always saved.** Augur now saves every fight in History on this PC, stored in `%LOCALAPPDATA%\Augur\history`. Fights you already saved keep their replay after updating.
- **Save run capture is optional.** Save run capture keeps the full record needed for replay. It is a separate Settings option: it starts on if Record combat history was on before, otherwise off. Run captures keep up to 500 fights per character and 2 GB in total. Changes apply when you close Settings.
- **Overlay on relaunch with the game in the background.** When you start augur while AION 2 is already open in the background, the overlay now shows instead of staying hidden.

History uses a few MB of extra memory while augur runs.

Requirements: Windows 10 or 11 x64, Aion 2, and Npcap for passive local capture. The installer is unsigned, so SmartScreen may warn; verify the SHA-256 before running.
