# Files and Folders

![ScorePlus preferences, including the saved paths and workflow settings.](https://raw.githubusercontent.com/wiki/lhultimate/ScorePlus/assets/settings.png)

What each ScorePlus file type holds, and where the app keeps saves, autosaves, rosters, fonts, logos and logs.

## File Types

| Extension | Name | Holds |
| --- | --- | --- |
| `.spg` | **ScorePlus Game** | Everything: teams, score, clocks, sport values, custom stats, every display and layout with its transitions and animations, the motion library, what is on air, rosters in use, selected players and their stats |
| `.spl` | **ScorePlus Layout** | One layout, with all of its elements, artwork and transition |
| `.spd` | **ScorePlus Display** | One display and every layout on it, their order, and what is on air — with each layout's transition clip |
| `.spt` | **ScorePlus Transition** | One keyframed hand-over: its exit and enter legs, every property key and every color key |
| `.spa` | **ScorePlus Animation** | One keyframed animation: loop or value-change motion, with its own color keys |
| `.spr` | **ScorePlus Roster** | A team roster: numbers, names, positions and its stat columns — **no stat values** |
| `.spp` | **ScorePlus Player** | One player, same rules — no stat values |
| `.spf` | **ScorePlus Folder** | A folder, everything nested inside it, and its media |
| `.html` | Game report | A printable, self-contained summary of the finished game |

Exporting a layout or display keeps the artwork and settings, including the team palette slots (they re-read the game's colors, so the graphic still matches whoever is playing). A cross-display link is cleared on import, because a single file cannot contain the display it pointed at.

The game report is a complete record: every value the game holds, the sport's own figures, the event timeline, all custom stats, and a table for **every roster with every player and every stat column — zeros included**, so a report never hides the players who didn't touch the ball.

## Where Files Live

| What | Location |
| --- | --- |
| Game files | Anywhere you choose — portable `.spg` files |
| Autosaves | `%LOCALAPPDATA%\ScorePlus\autosaves` — the newest eight, listed on the launch screen |
| Preferences | `%LOCALAPPDATA%\ScorePlus\preferences.json` |
| Sport profiles | `%LOCALAPPDATA%\ScorePlus\sports.json` |
| Scorebug displays and layouts | `%LOCALAPPDATA%\ScorePlus\scorebug.json` |
| Rosters and stat columns | `%LOCALAPPDATA%\ScorePlus\rosters.json` |
| Advertisement log | `%LOCALAPPDATA%\ScorePlus\adverts.json` |
| Made icons | `%LOCALAPPDATA%\ScorePlus\icons.json` |
| Keybinds | `%LOCALAPPDATA%\ScorePlus\keybinds.json` |
| Imported fonts | `%LOCALAPPDATA%\ScorePlus\Fonts` |
| Team logos | `%LOCALAPPDATA%\ScorePlus\TeamLogos` |
| Diagnostics | `%LOCALAPPDATA%\ScorePlus\logs` |
| Program (installed) | `%LOCALAPPDATA%\Programs\ScorePlus` |

Autosaves roll: a new one is written every fifteen seconds, at most one per minute is kept as a recovery point, and anything past the newest eight is deleted automatically — including at startup. **Delete all** in the launch box or Preferences clears them on demand, behind a second click.

If you had an older installation, the files in `%LOCALAPPDATA%\Scoreboard` are copied into `%LOCALAPPDATA%\ScorePlus` on first run. Copied, not moved, so an older build still works.

---

[← Home](Home) · [Getting Started](Getting-Started) · [Troubleshooting](Troubleshooting) · [Report an issue](https://github.com/lhultimate/ScorePlus/issues)
