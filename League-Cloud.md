# League Cloud and Tickers

![The League Cloud setup window with upload, feed, polling and import controls.](https://raw.githubusercontent.com/wiki/lhultimate/ScorePlus/assets/league-cloud.png)


Bring league scores into ScorePlus and build a rotating ticker with games, news headlines and score alerts.

### Bring in league scores

Press **☁** in the top row to open **League Cloud**. Configure an upload endpoint, a league feed endpoint, a league id and a poll interval; an optional bearer token stays in your local preferences. Turn the feed on and use **Upload now** and **Fetch now** while you are setting it up.

The received-games list is an import desk, not an all-or-nothing sync. Select a game, tick only the values you want — **Home score**, **Away score**, **Game clock**, **Period** — and press **Import selected fields**. Everything you leave unticked keeps the current value, so a clock from one game and a score from another can be brought in independently.

### Make the ticker

Press **Add league ticker layout** to create a transparent layout with a text element bound to `{{LEAGUE_GAMES}}`. Set the element's **Ticker** property in the studio if you want to turn an existing text element into one; the generated layout already does. **Reverse direction** makes a scrolling ticker enter from the left and reverses the card order when rotation is on. Style the text, plate, border and position like any other graphic.

Then open **Ticker rotation…** from League Cloud, or press **⇄** in the main header:

- Tick the **games** to include. **Select all** and **Clear** cover the whole list.
- Add **news headlines**, one per line, below the games.
- Set **hold** time and **transition** time. The ticker shows one card at a time and slides the next card in instead of scrolling one long line.
- Leave **score alerts** on to interrupt the rotation when the local game scores or one of the chosen league games changes its score. The alert shows the team, the scoring change where available, and the updated score, then the rotation resumes.

The rotation choices are saved in the game. The league feed itself is live data, so it refreshes from the cloud rather than being frozen into the save.

---

[← Home](Home) · [Getting Started](Getting-Started) · [Troubleshooting](Troubleshooting) · [Report an issue](https://github.com/lhultimate/ScorePlus/issues)
