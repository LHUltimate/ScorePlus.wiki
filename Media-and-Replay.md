# Media, Cameras and Replay

![The MEDIA tab with the clip library, live cameras, microphones, speaker buses and transport controls.](https://raw.githubusercontent.com/wiki/lhultimate/ScorePlus/assets/media.png)


The MEDIA tab is the show’s clip library, camera router, audio mixer and replay deck. This page covers folders, playlists, tags, speaker routing, live cameras, replay and switch animations.


Everything audiovisual lives in the **MEDIA** tab. It is a full-size pane, not a dock: buttons are the same size as the console's, and it stays usable in a **New Panel** window parked on the media machine.

### Import Clips and Organise Them

1. Switch to **MEDIA** and press **Import**. Pick audio or video files. Each becomes a thumbnail tile in the browser.
2. Press **+ Folder** to make a folder, then drag a clip onto the folder card to file it. **Double-click** any folder card to open it, and folders can sit inside folders. **← Back** and the path bar walk you out again. **Double-click a clip** to put it on air; double-click the same tile again to take it off air.
3. Press **+ Playlist** and drag clips onto it — or open the playlist and use **Add clip**. A playlist opens into a full ordered list rather than hiding behind a dropdown.
4. The **search box** looks through every clip, folder and playlist, and deliberately ignores which folder you're standing in. A clip never disappears just because somebody filed it away.
5. **Export folder…** writes a whole folder — everything nested inside it and its media — as one **ScorePlus Folder (`.spf`)**; **Import folder…** brings it back whole on another machine.

### Tags Are What Connect Media to the Graphic

A tag is a folder that the scorebug can watch. If a clip is tagged **Ads**, it plays inside a video element watching **Ads**, and a video element watching **Highlights** shows nothing while that ad runs. Tags keep two video boxes independent without any routing step.

There is one special tag: **ANY**. A video element tagged ANY plays whatever clip is currently cued, regardless of its tag — the "just show me what I loaded" option.

To tag a clip: select it, pick the tag from the dropdown, press **Set tag**. Suggested tags include General, Ads, Highlights, Music, Anthem, Sponsors, Camera and Microphone, and you can type your own.

### Volume, Speaker, Loop

- The scrub bar seeks anywhere in a clip; you don't have to sit through it.
- **Play/▶**, **Stop/■** and the transport bar drive the selected clip. Stop clears the last frame from the preview and takes the overlay down.
- **Volume** is per clip, so an ad can be quiet and a highlight loud.
- **Speaker** is per clip *and* per element: pick the Windows audio device this clip goes out through. In the studio, a video element also names its own audio output, so two clips on two overlays can go to two different speakers. Routing happens only when an element is actually on an audience screen, so several preview windows never open the same speaker twice. When the library has **speaker buses**, the tag decides what the room hears: a clip plays only through a bus carrying its tag (or an `ANY` bus), and only while that bus is on air — switching a bus off takes its clips silent rather than letting them leak out of another output.
- **Loop this clip** repeats one video indefinitely — the stadium-screen behaviour.
- **Loop playlist** repeats the whole ordered run. Without it, a playlist plays its clips one after another until it ends or you press **Stop**.

### Live Cameras

**Add camera** puts a capture device (webcam, HDMI capture, SDI card) into the library as a live item. It routes by tag like anything else.

- **Route…** points a camera item at a different device, and can rename it — the item keeps whatever name you gave it, with the device name shown beside it, so "ICS Spring Camera" is identifiable in a list of three.
- **Switching the device while it is live changes the shot immediately.**
- **Add microphone** adds an audio capture device the same way, for a commentary or ambient feed. Cameras themselves carry no audio; only a microphone item that you explicitly cue is heard.
- **Add speaker** adds an output bus. **Route…** names it and chooses its Windows device; select the bus and use the bottom **VOLUME** slider to set that speaker's house level. A bus carries the clips tagged like it, so the tag on a clip is what sends it to that speaker.

A single click puts a **green outline** around a camera, video, microphone or speaker without cueing it. The rail and its **Route…**, **VOLUME**, tag, loop and switch-animation controls edit that outlined item; double-clicking is what puts it on air. Selecting a second camera is therefore safe during a replay: its attributes can be changed while the replay already on air keeps playing.

### Replay, End to End

The camera keeps rolling a two-minute buffer while it is live (a camera shown in the multiview records too). A green-outlined camera is the replay source; if it has never recorded, the first Replay press starts its recorder and asks for a second press. Replay itself is staged, not fired blindly.

1. Something good happens. Press **Replay**. It uses the **green-outlined camera** when one is selected, otherwise the camera behind the replay or the one on air. The replay opens **in the program preview only** — the audience keeps watching live camera — frozen on the newest frame, and the scrub bar becomes a replay timeline.
2. Drag back to where the play started. You can go back as far as two minutes.
3. Press **Start replay** to cut it to air exactly as it stands. A paused replay goes out as a freeze frame rather than suddenly jumping into motion; press **▶ Play** to roll it. The replay enters with the switch animation and timing chosen for the camera in **SWITCH ANIMATION**.
4. Pause and resume freely while it is on air.
5. Press **Save replay…** to write everything from where you are through to the moment you pressed it as a video clip on your computer.
6. Press **↩ Jump to live** to jump back to the present and pick up the camera again — instantly, with no black frame in between.

If you never press **Start replay**, nothing on air changes. The audience screen and the audience view thumbnail both keep feeding live until you do.

**Prepare another replay during a replay.** While a replay is on air, select the camera you want and press **Replay** again. A second replay opens in the preview and you can scrub it normally; the first replay keeps playing to the audience. The multiview **REPLAY** tile follows the prepared replay and labels it **PREVIEW · NEXT**, so you can check it before committing. Press **Start replay** when the new one is ready and the output switches directly to it with the camera's switch animation. The preview's **Play** button auditions the new replay without putting it on air.

The **SWITCH ANIMATION** rail sets how a selected video or camera arrives: **Cut**, **Fade**, **Slide** or **Zoom**, with a **TIME** field from 0 to 5 seconds. A replay inherits the camera's choice, and each clip keeps its own animation and timing.

**Clear** takes every video, camera and microphone off air and blanks the screen — the way out of a camera that is holding on its last frame. The library, its folders and its playlists are kept.

> **Why replay is staged.** A live camera has no "rewind" that the audience can see. Staging the replay means you can find the start of the play, confirm the frame, and only then make the cut — and if the moment passes, you just press **↩ Jump to live** and nothing ever went out.

---

[← Home](Home) · [Getting Started](Getting-Started) · [Troubleshooting](Troubleshooting) · [Report an issue](https://github.com/lhultimate/ScorePlus/issues)
