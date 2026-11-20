# Conditionals

![The Conditionals editor with a trigger, a clock condition and a clock-decimals action.](https://raw.githubusercontent.com/wiki/lhultimate/ScorePlus/assets/conditionals.png)

Conditionals are rules that change the artwork when the game says so: colours, visibility, text, position and even the layout on air.

Conditionals are rules that change the artwork when the game says so. Open **Conditionals…** in the Display Studio's layout bar, press **+ Rule**, and build a condition from the game's fields — score, clock, period, possession, down, timeouts, penalty, game-ended and the rest — with the operators that field supports.

Each rule can match **all** or **any** of its conditions and can carry actions that:

- set text, background or border colour (including a team palette slot),
- change opacity, position or size,
- show, hide or set the text of an element,
- switch the display to another layout.

Actions can run on match, **after a wait**, or as an **else** branch. A **Wait until** condition holds the rule after its trigger matches and runs the after-wait actions only when that condition becomes true — useful for “show the bonus mark when the period ends, then hide it after the next basket”. A rule can **bypass Update Output** when it should react to live state immediately; otherwise it evaluates the published values, the same values the audience sees. Rules save with the display and can be exported and imported as a ScorePlus Rule bundle.

---

[← Home](Home) · [Getting Started](Getting-Started) · [Troubleshooting](Troubleshooting) · [Report an issue](https://github.com/lhultimate/ScorePlus/issues)
