# Team Identity and Colours

![The home team identity window with Portland colours, record and logo.](https://raw.githubusercontent.com/wiki/lhultimate/ScorePlus/assets/team-identity.png)


Names, abbreviations, mascots, logos and team colours are set in the console and read live by every layout.

Team identity lives in the console, not the studio.

1. Click the **…** beside **Visitors** (or **Home**). The team box opens.
2. Set the **name**, the **abbreviation**, the **mascot name** and the **logo**. The logo is imported once here and is then available to logo elements on every layout, every display; the mascot prints through `{{HOME_MASCOT}}` / `{{AWAY_MASCOT}}`.
3. Pick the **primary** and **secondary** colors. A live swatch in the three-dot menu shows the current pair whenever you're not editing them, so you can read a team's palette at a glance.
4. Change any of it and the graphic follows: team names are live, and every element pointed at a team color slot recolors itself.

That last part is the real trick. In the studio, an element's color can be *Custom* — a fixed hex — or one of four **palette slots**:

`Home Primary` · `Home Secondary` · `Away Primary` · `Away Secondary`

Point the scorebox at `Home Primary` and the graphic will be correct for whoever is home tonight, without opening the studio. It works for foreground, background, the gradient's second color and borders.

The abbreviation is what fits where a full name won't, and it also feeds tokens like `{{HOME_ABBR}}`, `{{BALL_SIDE}}` and `{{POSSESSION}}`. The mascot is a separate team property, so a graphic can print the nickname without changing the team name.

---

[← Home](Home) · [Getting Started](Getting-Started) · [Troubleshooting](Troubleshooting) · [Report an issue](https://github.com/lhultimate/ScorePlus/issues)
