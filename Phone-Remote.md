# Phone Remote

![The console whose state and controls the phone remote mirrors.](https://raw.githubusercontent.com/wiki/lhultimate/ScorePlus/assets/console.png)


Serve the control panel to a phone or tablet on the same Wi-Fi, with a read-only wall board at `/watch`.

Preferences can serve the whole control panel to a phone or tablet on the same Wi-Fi.

1. Open **Preferences → Remote** and switch it on. Set a **port** (8080 by default) and a **password**.
2. Press **Open remote**. The URL it prints is your machine's **network address**, not localhost — e.g. `http://192.168.1.5:8080` — so the address bar shows a URL a phone can actually use.
3. On the phone, open that address, sign in with the password, and the console appears in a thumb-sized layout: both teams above and below the clock, so nothing clips on a narrow screen.
4. Type into any value and press **Enter**. Every action runs exactly the same code as the on-screen button.

The remote is three tabs, the same shape as the desktop:

- **Console** — both teams (name, abbreviation, score, color, timeouts, timeout clock), the game clock, period, play clock, shot clock, down & distance with **Next down / Previous down / New series / Last down**, the ball spot and its side, possession, the sport's own values, custom stats, a display picker with layout switching, **Update Output**, **Live** and **Undo**.
- **Media** — the library as a list, with one tap to put a clip on air, one to take it off, and a **Play / Pause** for whatever is on air now.
- **Roster** — both sides, the roster each one draws from, and its players; tap a roster to assign it and a player to put them on the graphic.

It also serves a read-only wall board at **`/watch`** on the same address: the program layout with the published game data on it, for a screen in a hallway that should not be able to change anything. The board updates its values in place, without reloading the page.

It is off until you enable it, requires the password for everything (hashed, constant-time compared, login throttled), and serves nothing without a signed-in session. Windows may ask once whether ScorePlus can accept connections — allow it on **private** networks and leave it blocked on public ones.

> Anyone on your Wi-Fi with the password can change the score. Don't enable the remote on a network you don't trust, and change the password if it leaves the building.

---

[← Home](Home) · [Getting Started](Getting-Started) · [Troubleshooting](Troubleshooting) · [Report an issue](https://github.com/lhultimate/ScorePlus/issues)
