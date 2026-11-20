# The Console

![The ScorePlus control panel calling Portland 24, Seattle 17, 3rd & 7 with 04:12 left in the fourth.](https://raw.githubusercontent.com/wiki/lhultimate/ScorePlus/assets/console.png)

The main window is the operator console: both teams, every clock, the sport controls, the program preview and the buttons that put a layout on air. This is the full tour.


The main window is one page, top to bottom.

### Top Row

| Control | What it does |
| --- | --- |
| **⧉ New panel** | Opens a second, synced control panel in its own window |
| **⌨ Keybinds** | Assign key combinations to controls |
| **⚙ Preferences** | Theme, accents, hints, remote, updates, value switch delay |
| **▶ Audience output** | Choose a display and open its on-air window (F11 fills the screen) |
| **☰ Event log** | The game's event history in its own movable window |
| **▦ Game report** | Export a printable HTML summary of the game |
| **▤ Ad log** | What the show has played: impressions per clip and how long each one runs |
| **🕹 Hardware** | Connect a scoreboard controller and watch the data it sends |
| **☁ League Cloud** | Upload this game and fetch the league's scores |
| **⇄ Ticker rotation** | Choose league games, news headlines, timing and score alerts |
| **Multiview** | Watch program, audience, cameras, replay and blank sources together |
| **Save Game** / **Open Game** | `.spg` save and load |
| **Display Studio** | Design the on-air graphic |
| **Sport Profiles** | Edit how the sport behaves |
| **New Game** | Start a blank slate |

### The Console Body

- **Visitors** on the left, **Home** on the right, each with a **…** team box (name, abbreviation, mascot name, logo, primary/secondary colors), a score stepper, and timeouts.
- **Game clock** — typed as `MM:SS` or a plain number of seconds, with ±1s and ±1m buttons and Start/Stop.
- **Play clock** and **shot clock** — presets (40/25, 24/14), ±1, start/stop. Clocks count the whole way down and show `0` rather than stopping a second early.
- **Down & distance**, the **ball spot** with its own side (`Home 37`, `Visitors 25` — independent of possession, capped at 50) and possession (`HOME ▶` / `◀ AWAY`). **Last down** puts back the down, distance and spot that were on air *before* the current one; it only lights up once a newer down has been published, and it stages the change instead of publishing it, so you can look before pressing **Update Output**.
- **Penalty box** — on the console itself rather than behind a dialog: a flag toggle, what the flag was given for and which team it is against. It stages like every other value, so **Update Output** is what puts a flag on air.
- **Timeout clock** — one-minute clock with a reset and ±1s/±10s.
- **Sport controls** — that sport's own values as compact `− value +` strips, typed over by clicking the number.
- **Custom stats** — any number *or* any text: `3rd`, `N/A`, `TBD`. **＋ Add** creates one, and each can be shown on the graphic with `{{STAT:Name}}` and in the report.
- **Program preview** with the display dropdown, the **◀ ▶** layout arrows, the **sound level meter** and the on-air/layout readout, and the smaller **audience view** below it.
- **Live: ON / OFF** and **Update Output** at the bottom of the preview column.

Every value reads the same way: add buttons above, subtract below, and click the number to type an exact value. `Enter` commits a typed value and leaves the field without closing the window it's in.

### Tabs

**CONTROL PANEL**, **MEDIA**, **ROSTERS** and **MACROS**, each filling the pane at console-sized buttons. The active tab carries the accent-colored outline (also on first launch, before you've clicked anything).

Every notice and confirmation in ScorePlus is the app's own themed window — closing a game with unsaved changes brings up **Keep editing / Exit without saving / Save & exit**, and deleting a roster or clearing autosaves asks in the same style. There are no Windows message boxes anywhere in the app.

---

[← Home](Home) · [Getting Started](Getting-Started) · [Troubleshooting](Troubleshooting) · [Report an issue](https://github.com/lhultimate/ScorePlus/issues)
