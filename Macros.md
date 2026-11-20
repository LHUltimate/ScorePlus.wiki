# Macros

![The macro board and the timeout sequence editor.](https://raw.githubusercontent.com/wiki/lhultimate/ScorePlus/assets/macros.png)


A macro is one button that changes several things in order, so a recurring sequence never needs four hurried clicks.


A **macro** is one button that changes several things in order. Use it for a recurring sequence — “timeout, stop the clock, show the sponsor card”, “period break, clear the floor, ready the next layout” — instead of pressing four controls while the play is moving.

1. Open the **MACROS** tab. The board starts empty.
2. Press **+ New macro**, give it a **name** and an optional colour, then add steps. Each step chooses an action and its value: score, down, timeouts, any clock, period, a sport value, a custom value, possession, football distance or ball spot, a console button, a media item, or a roster stat.
3. A **media** step can play a library clip or put a camera, microphone or speaker bus on air. A **roster stat** step changes a specific player's stat. A **console button** step runs an existing control action, so a macro can reuse the same behaviour as the keyboard and the phone remote.
4. Press **Save macro**. The card shows only its name, leaving room for more buttons; press the card to run the whole list from the current game state.
5. Drag a card by its handle to any empty cell. The board keeps empty cells open, so a group of buttons can stay where your hand expects it. Dropping onto an occupied cell swaps the two cards, and right-clicking a card offers **Edit** and **Delete**.
6. Use **◀ / ▶** beside **PAGE** to move between boards, or **+ Page** to add a blank canvas. A blank page is a real page: it can hold the next set of macros, and it saves with the game.

Each step also has **Bypass Update Output for this step**. Leave it unchecked when the step should stay staged until you press **Update Output**; check it when that step must publish immediately. Media steps always bypass, because playback is never staged. If a macro contains a held step, later checked steps stay held too, so they cannot publish the earlier staged values by accident.

Macros are stored in the game (`.spg`), so the same show sequence opens with the same fixture.

---

[← Home](Home) · [Getting Started](Getting-Started) · [Troubleshooting](Troubleshooting) · [Report an issue](https://github.com/lhultimate/ScorePlus/issues)
