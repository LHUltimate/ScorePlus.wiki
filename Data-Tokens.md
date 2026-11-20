# Data Tokens

![The Display Studio binding real game values into a broadcast scorebar.](https://raw.githubusercontent.com/wiki/lhultimate/ScorePlus/assets/studio.png)

Tokens bind an element to live game data. Type one into a text element, or insert it with the studio toolbar.

Bind live data by typing a token into a text element's content, or by using the toolbar buttons which insert them for you.

### Game and Clock

| Token | Prints |
| --- | --- |
| `{{HOME_TEAM}}` / `{{AWAY_TEAM}}` | The team's full name, exactly as typed |
| `{{HOME_ABBR}}` / `{{AWAY_ABBR}}` | The abbreviation |
| `{{HOME_MASCOT}}` / `{{AWAY_MASCOT}}` | The team mascot name |
| `{{HOME_SCORE}}` / `{{AWAY_SCORE}}` | The score |
| `{{PERIOD}}` | The period, in the element's chosen style |
| `{{GAME_CLOCK}}` | Game clock as `MM:SS` |
| `{{PLAY_CLOCK}}` | Play clock in seconds |
| `{{SHOT_CLOCK}}` | Shot clock in seconds |
| `{{TIMEOUT_CLOCK}}` | Timeout clock as `MM:SS` |
| `{{TIMEOUTS}}` | Both teams' remaining timeouts |
| `{{POSSESSION}}` | The abbreviation of the team with the ball |
| `{{DOWN}}` / `{{TO_GO}}` / `{{DOWNS}}` | Down, distance, and both (`3rd & 7`) |
| `{{BALL_ON}}` | The yard line as a number |
| `{{BALL_SIDE}}` / `{{BALL_TEAM}}` | Which side the spot is on |
| `{{BALL_SIDE_SPOT}}` | Both together (`HOME 37`) |
| `{{SPORT}}` | The sport id, upper case |
| `{{LEAGUE_GAMES}}` / `{{LEAGUE_TICKER}}` | The league ticker cards, including the rotating game, news and alert items |
| `{{LAST_SCORE_TEAM}}` / `{{LAST_SCORE_ABBR}}` | The team and abbreviation from the latest scoring action |
| `{{LAST_SCORE_CHANGE}}` / `{{LAST_SCORE_AMOUNT}}` | `+3` / `3`, or blank when the last action was not a score |

### Sport Values

| Token | Prints |
| --- | --- |
| `{{SPORT:baseball.balls}}` | Any sport control value |
| `{{SPORT:hockey.powerplay}}` | Flags print their words (`PP`) |
| `{{BALLS}}` / `{{STRIKES}}` / `{{OUTS}}` | Baseball count pieces |
| `{{BASEBALL_COUNT}}` | `2-1 · 1 OUT` |
| `{{BASEBALL_OUTS}}`, `{{HITS}}` | Baseball figures |
| `{{BASES}}` | Which bases are occupied (`1B 3B`) |
| `{{INNING_HALF}}` | `TOP` or `BOTTOM` |
| `{{POWERPLAY}}` | `PP` or blank |
| `{{SHOTS}}`, `{{CORNERS}}`, `{{CARDS}}` | Shared sport figures |

### Player, Stats and Time

| Token | Prints |
| --- | --- |
| `{{PLAYER:HOME:Name}}` | A value from the selected player |
| `{{PLAYER:AWAY:Number}}` | Same, other side |
| `{{PLAYER:HOME:Yards}}` | Any stat column the roster tracks |
| `{{STAT:Turnovers}}` | A custom stat by name |
| `{{DATE}}` / `{{TIME}}` | Today's date, the current time |

Tokens are resolved at draw time, so an element holding `{{HOME_SCORE}}` always shows the current score — including during a value transition, where the old and new values are both known.

---

[← Home](Home) · [Getting Started](Getting-Started) · [Troubleshooting](Troubleshooting) · [Report an issue](https://github.com/lhultimate/ScorePlus/issues)
