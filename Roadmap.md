# Roadmap

![The current audience output window.](https://raw.githubusercontent.com/wiki/lhultimate/ScorePlus/assets/output.png)


ScorePlus is an evolving production tool. These are the areas still being built.

ScorePlus is an evolving production tool, not yet a full broadcast package. Still ahead:

- Network and hardware control (Major WIP right now)
- Multi-game communication (Also major WIP right now)
- Media launch from remote (very buggy right now)
- More stuff to make this the ultimate production software.
- Professional/commercial use

Also worth knowing: video sound plays through the audience output window while the preview and studio stay muted, so you never hear a cue twice — and a video element with its own audio output is only routed when it is on an audience screen, so several preview windows never open the same speaker more than once.

Several live sources can be on air together: each camera and each microphone keeps its own capture, its own level and its own output, so a wide shot, a tight shot and two commentary mics can run at once, each on its own scorebug element (by tag) or its own speaker. Cueing a live item adds it; it does not take another feed down. **Add microphone** creates a mic slot without asking which device — the **Route** button on that item chooses it — so setting up a four-mic desk is four clicks.

---

<sub>ScorePlus · beta · bugs are expected and reports are welcome.</sub>

---

[← Home](Home) · [Getting Started](Getting-Started) · [Troubleshooting](Troubleshooting) · [Report an issue](https://github.com/lhultimate/ScorePlus/issues)
