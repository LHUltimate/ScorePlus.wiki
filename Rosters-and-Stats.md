# Rosters and Player Stats

![The ROSTERS tab with the Portland Varsity roster and the selected player stat sheet.](https://raw.githubusercontent.com/wiki/lhultimate/ScorePlus/assets/stats.png)


The ROSTERS tab is a player desk: build rosters, track stat columns, put a selected player on the graphic, and import or export teams and players.


The **ROSTERS** tab is a player desk, not another console.

### Build a Roster

1. Switch to **ROSTERS**. Use the visitors/home switch at the top to pick the side you're editing.
2. Pick or create a roster for that side. A roster is a team's list of players and the stat columns it tracks.
3. Add a player and fill in number, name, position and any stat values. Each sport ships with **20+ stat columns** already present (27 for American football; 22 for basketball, baseball, soccer and the rest), so you never have to name a stat before typing a value. Columns are the roster's, not the player's — every player in the roster gets the same ones.
4. **Select player** makes someone the *selected player* for that side. **No player** takes them off the graphic entirely, leaving player elements blank until somebody is selected again. That choice survives a roster edit and a save.

### Group a Roster

Give a player a **Group** — `Defence`, `Forwards`, `Special teams` — and the roster list folds into sections: click a heading to collapse it, and the search box matches a group name as well as a player. A long roster then reads as a depth chart instead of one scroll. The group travels with the roster, with the `.spr` export and with the game.

### Put a Player on the Graphic

In the studio, add a text element and press **PLAYER DATA +** (or use the PLAYER DATA section in the property panel). Pick the team and the value — `Name`, `Number`, `Position`, `Yards`, whatever the roster tracks — and the element binds to

```
{{PLAYER:HOME:Name}}
{{PLAYER:HOME:Number}}
{{PLAYER:AWAY:Yards}}
```

One element now shows **whoever is selected** for that side. Switch players in the roster tab and every player element reprints at once — on the preview, every monitor and the audience output, without an Update Output.

If you'd rather an element keep printing one specific player — a "player of the game" strip, say — open its properties and **pin** that player from the roster list. It stops following the selection and holds that player while somebody else is on the graphic.

### Import and Export

**Import…** and **Export…** in the ROSTERS header exchange:

- a whole roster as a **ScorePlus Roster (`.spr`)**,
- a single player as a **ScorePlus Player (`.spp`)**.

Both carry the team — numbers, names, positions and which stat columns it tracks — and neither carries a stat value. A shared or imported roster starts with blank numbers, so nobody's totals travel with it and a season starts clean. Imported entries always get fresh ids, so nothing collides with an existing roster.

Rosters live with the app and survive a new game. Which roster each side uses, who is selected and their stat values travel in the `.spg`.

---

[← Home](Home) · [Getting Started](Getting-Started) · [Troubleshooting](Troubleshooting) · [Report an issue](https://github.com/lhultimate/ScorePlus/issues)
