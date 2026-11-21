# Troubleshooting

![The Event Log window with the show’s recorded actions and status messages.](https://raw.githubusercontent.com/wiki/lhultimate/ScorePlus/assets/event-log.png)

Above is the event log window, which shows everything that has happened in your game. 
Looking through the event log would be a good first step to solving an issue.

Here are the problems that come up most often in a venue, and the quickest way through each one.

**The audience screen is black, or a video disappeared.**
Check which display the window is showing and press **Update Output**. A display that has never been published shows nothing. If a *video* box is empty, its tag doesn't match the clip that's cued — check the clip's tag, or set the element to **ANY**.

**The score updates but the audience doesn't.**
**Live: ON** is off. Click it back on. (Down, distance, possession, timeouts and layout changes still need **Update Output** by design.)

**A keybind doesn't fire.**
Keybinds only list the sport you're playing. If the binding belongs to another sport's controls, switch sports or rebind. Also check the console window has focus — a phone remote session doesn't own the keyboard.

**The phone remote won't load.**
It is off until Preferences turns it on. Use the network URL (e.g. `http://192.168.1.5:8080`), not localhost, and allow ScorePlus through Windows Firewall on private networks. Phones must be on the same Wi-Fi.

**Replay shows a black box.**
Replay is staged in the preview until **Start replay**. The audience and the audience view thumbnail keep the live camera, or the replay already on air, until then. If the preview itself is black, the camera may have been cleared or routed away — check **Route…**.

**Video restarts, or the scrub bar drifts.**
Each clip's position is preserved while the studio is edited. If a clip was re-imported or replaced, it starts from the beginning. Seek with the bar rather than waiting through a clip.

**The update prompt never appears.**
Only installed copies check, and the release must be published (not a draft), tagged with a higher number, and carry an asset named `ScorePlusSetup.exe`. Portable builds never update.

**A new game opened an old game.**
It shouldn't — New Game wipes to a blank slate. If you see stale data, check you're on the latest build; the launch box's autosave list is the most common mix-up, since those load a game you chose.

**Something is clipped or the window doesn't fit.**
The console and studio reflow onto portrait monitors and high-DPI scaling. The studio canvas fills its panel and re-fits when the window resizes, so drag space always matches the framed artwork area.

---

[← Home](Home) · [Getting Started](Getting-Started) · [Troubleshooting](Troubleshooting) · [Report an issue](https://github.com/lhultimate/ScorePlus/issues)
