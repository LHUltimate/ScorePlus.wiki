# Replay Booth

![The Replay Booth with the camera wall, recorded clocks and replay scrubber.](https://raw.githubusercontent.com/wiki/lhultimate/ScorePlus/assets/replay-booth.png)


The Replay Booth is the referee’s review room: every camera, a two-minute rewind, frame stepping, and the game, play and stoppage clocks as they read at that moment.

**Replay Booth** in the header is the referee's review room. It records every camera in the library while it is open and lays them out like a multiview wall. Select a camera with the arrow keys and press **Enter** to open its big replay picture. **Esc** goes back to the wall.

The app keeps a rolling **two-minute** recording of every camera in the library while ScorePlus is running, so the Replay Booth has footage from before it was opened. In the big view, use the scrub bar or **−15s**, **−5s**, **+5s**, **+15s** and **Live edge** to find the exact frame. **Play** rolls the clip forward from the playhead; **Pause** freezes it. If a clip crosses from one recorded segment into the next, playback follows it automatically.

The clocks shown under the big picture are the **game clock**, **play clock**, **stoppage time** (for soccer) and **period at that recording time**, not the current live clocks. That is what makes the booth useful for a referee: find the frame, then confirm exactly what the clock read when the play happened. The clock history covers the same rolling window as the camera recordings.

Open the **✎ Edit** bar to turn the camera name in the bottom corner on or off. The preference is saved and applies to both the desktop booth and its browser page. **Refresh recordings** forces the newest finished camera clip into the scrubber if the booth has been open for a while.

### Replay Booth and Multiview in the browser

With the phone remote enabled, sign in at the remote URL and choose **Replay Booth** or **Multiview** in the header. The browser wall uses the same selection and controls as the desktop:

- **Arrow keys** select a camera, **Enter** enlarges it, and **Esc** returns to the wall.
- Clicking a tile selects it; double-clicking (or right-clicking) a desktop wall tile enlarges it.
- **Names** in the page header shows or hides the camera name in the bottom-left corner.
- The Replay Booth page has the two-minute scrubber, step buttons, Play/Pause and the recorded game, play and stoppage clocks. The Multiview page is the same camera wall with the added controls hidden.

The pages use the same remote login as the console, so they are not exposed on the network without the password.

---

[← Home](Home) · [Getting Started](Getting-Started) · [Troubleshooting](Troubleshooting) · [Report an issue](https://github.com/lhultimate/ScorePlus/issues)
