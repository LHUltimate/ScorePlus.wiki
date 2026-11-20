# Full Signal Path

![The real audience output window showing Portland 24, Seattle 17 and 3rd & 7.](https://raw.githubusercontent.com/wiki/lhultimate/ScorePlus/assets/output.png)


Follow one complete path — controller to ScorePlus to league server to audience display — and save the working setup for the next fixture.

This walkthrough follows one complete signal path: a scoreboard controller feeds ScorePlus, ScorePlus publishes to a league server and reads the rest of the league back, and the result is what the audience display shows. Do it once in the venue before the doors open, then save the game so the wiring, layouts and ticker are ready for the next fixture.

### 1. Connect the hardware controller

1. Connect the controller to the PC with the cable its manual specifies. For a **Daktronics All Sport 5000**, use a USB-serial adapter and a null-modem cable into the console's 25-pin RTD output. Set the adapter to **19200, 8 data bits, no parity, 1 stop bit, no flow control**.
2. Press **Hardware** in the top row, choose the controller and its COM port, then press **Connect**. The link is read-only: the console remains the scorekeeper and ScorePlus follows it.
3. Press **STOP** once on the console after connecting. The All Sport sends changes rather than dumping its full state on connection, and the stop gives ScorePlus a clean starting frame.
4. Turn on **Connect automatically** so the same controller reconnects when ScorePlus opens.
5. No controller on the bench? Choose **Simulator — no hardware**, press **Connect**, and watch the console and preview update. That proves the rest of the path before the real console arrives.

### 2. Point ScorePlus at the league server

ScorePlus does not host a league service; it talks to an HTTPS service you or your league run. The service needs two addresses:

- **Upload endpoint (POST)** — receives the current game after a change. The body uses camelCase fields such as `league`, `gameId`, `homeTeam`, `awayTeam`, `homeScore`, `awayScore`, `period`, `clock` and `status`.
- **League feed endpoint (GET)** — returns an array of games, or an object with a `games` array. Each game needs at least `gameId` or `homeTeam` plus the score, period, clock and status fields; unknown fields are ignored.

In ScorePlus, press **☁** in the top row, fill in **Upload endpoint**, **League feed endpoint**, **League id** and a **poll interval**, then turn the feed on. Add a bearer token if the server requires one; the token stays in your local preferences. Press **Upload now** and **Fetch now** while you set it up and read the status line. A successful upload says **uploaded**; a good feed reports the number of games. If the server returns 401 or 404, fix the URL or token before touching the graphics.

When the feed arrives, the received-games list becomes an import desk. Select a game and tick only the values you want — home score, away score, game clock, period — then press **Import selected fields**. Everything unticked keeps its current value.

### 3. Put it on the display

1. Open **Display Studio**, add the elements that should follow the controller: `{{HOME_SCORE}}`, `{{AWAY_SCORE}}`, `{{GAME_CLOCK}}`, `{{PERIOD}}`, `{{DOWNS}}` and the rest. The controller writes the same game state those tokens read, so the graphic needs no special hardware token.
2. For the league round-up, press **Add league ticker layout** in League Cloud. The generated transparent layout carries `{{LEAGUE_GAMES}}`; style it and place it where the ticker belongs.
3. Open the display's **Audience Output** with **▶** in the top row. If the game has several displays, choose the one the venue screen is connected to.
4. Press **Update Output** to put the staged layout and values on air, then **F11** for fullscreen. Leave **Live: ON** if score and clocks should follow the controller immediately; down, distance, possession and layout changes still wait for **Update Output** by design.
5. Score a test point on the controller and confirm three things in order: the ScorePlus console changes, the preview changes, and the audience display changes. Then change a league game and confirm the ticker picks it up on the next poll.

### 4. Save the working setup

Press **Save Game**. The `.spg` file carries the displays, layouts, ticker choices and macros, but not the API token or the live feed. Reopen it next week, check the Hardware window says **Connected**, press **Update Output**, and the same signal path is live again. Keep the league token in Preferences on the show machine; never put it in a layout, a screenshot or a public repository.

---

[← Home](Home) · [Getting Started](Getting-Started) · [Troubleshooting](Troubleshooting) · [Report an issue](https://github.com/lhultimate/ScorePlus/issues)
