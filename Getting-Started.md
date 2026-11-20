# Getting Started

![Starting a new game: choose the sport, name the game and pick a starting design.](https://raw.githubusercontent.com/wiki/lhultimate/ScorePlus/assets/new-game.png)


New to ScorePlus? This page takes you from downloading the app to a live scorebug on a second screen.

## Install and Run

There are two ways to get ScorePlus running, and they behave differently on purpose.

### The Installer (Recommended)

Download **`ScorePlusSetup.exe`** from the releases page and run it. You do not need administrator rights: it installs for the current user into

```
%LOCALAPPDATA%\Programs\ScorePlus
```

and adds a Start Menu shortcut, an optional desktop shortcut and an entry in Windows' installed-apps list. `Uninstall.exe` in that folder removes it cleanly.

An installed copy is the only kind that **checks for updates** and can replace itself.

The setup also accepts `/SILENT`, `/DIR=<path>`, `/NOICONS` and `/NOREG` for scripted or unattended installs.

### The Portable Build

Download **`ScorePlusPortable.exe`** and run it from anywhere — a USB stick, a desktop folder, a network share. It needs nothing else: one file, no loose DLLs, no runtime install.

A portable copy never checks for updates and never touches the registry, so it is the safe choice for testing a new beta beside the version that runs your show.

### First Launch

Two windows open together: the compact **launch box** with the ScorePlus mark and version, and the **main window** behind it, dimmed and locked. The console is visible so you know where the game will land, but nothing on it can be changed until you create or open a game.

The launch box offers:

- **New Game** — a truly blank slate. It asks for the sport and an optional game name, then gives you one factory scorebug on one display: clean teams, 0–0, the sport's own opening clock. Leave the name blank and the game saves as `Untitled.spg`.
- **Open Game** — a saved `.spg` file.
- **Autosaves** — the recovery points listed down the side, each shown with its game name and score below it. Click one to load it.
- **Delete all** — clears every autosave. It arms for a few seconds and needs a second click, so a stray click can never throw away a season. Saved `.spg` files are never touched.

> **What a new game keeps and what it clears.** A new game resets the teams, logo, score, clocks, sport values, custom stats, rosters-in-play, media folders and playlists, and any extra layouts or displays — it goes back to one scorebug. It keeps the things that describe *you*, not the game: imported media files, sport profiles, rosters and their stat columns, keybinds, fonts, preferences and your accent colors.

## Your First Game — A Seven-Step Tutorial

This walkthrough takes you from a cold launch to a scorebug on a second screen. Budget five minutes.

**Step 1 — Start a new game.** Launch ScorePlus and click **New Game**. Pick the sport from the list and, if you like, type a name for the game. The launch box dismisses and the console unlocks.

**Step 2 — Name the teams.** Click the **…** button beside **Visitors** and beside **Home**. The team box that pops up holds the name, the abbreviation (used in tight spots on the graphic), the logo, and the team's primary and secondary colors. Type the real names, pick their colors, and close it. The graphic already shows the changes — team names are live.

**Step 3 — Set the clocks.** In the **GAME CLOCK** card, click the value itself and type `12:00`, then press **Enter**. Typing always sets an exact value; the `−1:00`, `−0:01`, `+0:01` and `+1:00` buttons nudge it. **Start** runs the clock and turns into **Stop**; the play clock and shot clock work the same way.

**Step 4 — Put a picture on screen.** In the top-row icon bar, press **▶** (Audience Output). If the game has one display, the window opens immediately; when there are several, you are asked which display it is for. Press **F11** to fill the screen — exactly like the old *Broadcast Fullscreen* button, now on the window itself. True fullscreen hides the title bar and Windows taskbar; press **Escape** to restore the window.

**Step 5 — Score something.** Click `+6` on the home side. The scoreboard on the audience screen reads 6 before the button finishes clicking. `−` buttons step back down, and **Undo** takes back the last 100 changes.

**Step 6 — Publish the staged values.** Set the down, the distance, who has the ball and how many timeouts are left. Nothing appears until you press **Update Output** — then all of it lands at once. The **Live: ON** toggle pauses that live feed for scores, clocks and names (useful when you're correcting a typo and don't want it on air); click it again to resume.

**Step 7 — Save.** Press **Save Game** and choose a folder. The suggested file name is the game's own name (or `Untitled.spg` when it has none). You get a `.spg` file you can double-click next week, and it carries every display and layout with it — reopening the game returns to the same screens and the same layout on air. If you forget, autosaves run every fifteen seconds and the newest eight points are kept on the launch screen.

That's a working show. Everything from here is refinement.

---

[← Home](Home) · [Getting Started](Getting-Started) · [Troubleshooting](Troubleshooting) · [Report an issue](https://github.com/lhultimate/ScorePlus/issues)
