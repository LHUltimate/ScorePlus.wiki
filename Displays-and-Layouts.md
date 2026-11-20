# Displays and Layouts

![The display picker used to send an audience window to one of the show displays.](https://raw.githubusercontent.com/wiki/lhultimate/ScorePlus/assets/display-picker.png)


A **display** is one audience screen. A **layout** is one design that a display can show. This page covers adding screens, building hand-overs, linking displays, sharing parts and switching layouts during a show.

A **display** is one audience screen. A **layout** is one design that a display can show. A display can hold many layouts; a layout belongs to exactly one display.

### Add a Lower Thirds Screen

1. In the console, use the display dropdown directly above the program preview. Choose **+ New display** (or open the studio, where the **DISPLAY** bar has the same controls).
2. The new display starts blank — one empty layout, nothing on air — because it is meant for something other than the scorebug.
3. In the studio, switch the **DISPLAY** bar to the new display, then build the lower third on its canvas: a shape, `{{PLAYER:HOME:Name}}`, `{{PLAYER:HOME:Position}}`, a team logo.
4. Back in the console, select that display in the dropdown and come back to the scorebug display when you're done.

To change the display inside the studio, use the **DISPLAY** bar at the top. It sits above the **LAYOUT** strip on purpose: pick the screen first, then pick what it shows.

### Layouts as Pictures, Not a Dropdown

Every layout on the chosen display appears as a strip of **thumbnails with the layout's name underneath**. Click one to edit it. In the console, the program preview has **◀ / ▶** arrows beside it that step through the displays' layouts; step to the one you want and press **Update Output** to send it. It's a slideshow of scorebugs — every layout still reads the same live game data, so nothing needs re-entering.

### Switching Transitions

When a display switches layouts, the hand-over belongs to the layout **arriving**. Each layout carries its own **TRANSITION IN** — `Cut`, `Fade`, `Slide Left`, `Slide Right`, `Slide Up`, `Slide Down` or `Zoom` — over anything from **0 to 5 seconds**. Set it on the layout bar. One scorebug can snap on while the next dissolves in slowly, and the choice saves in the game, the `.spl` file and the `.spd` file.

### Building the Hand-Over (Transition Maker)

**Transition Maker** sits beside the studio in the header. A clip has two legs — **Exit** and **Enter** — and each leg is keyed on its own ruler. The **PIECES** list is the heart of it: choose **Whole graphic**, one of the layout's real items, or a **temporary piece** you create here. Tracks and keys are scoped to the selected piece, so a score can swing out while its plate stays put, and several items can move on their own timings inside the same leg. The preview plays the real layout, with temporary pieces in place, through the exit and the arrival, and the timeline always shows the selected piece's keys.

**Add temporary piece** creates artwork that is saved inside the clip and drawn only while the transition runs — a flash card, a strap, a wipe bar. It has its own name, text, size, position, plate and text color, and it is keyed exactly like a real item. **Remove piece** deletes it again; layout items are edited in the studio. Add a track for any of ten properties: move X, move Y, uniform scale, scale X, scale Y, rotate, opacity, blur, skew X and skew Y. Each key takes a time in seconds, a value and a curve (`Linear`, `In`, `Out`, `InOut`, `Back`, `Bounce`, `Elastic`), so a score can swing out on a back curve and settle in on a bounce. Click the ruler to place the playhead, double-click to add a key there, and drag a key dot to retime it.

**Color keys** are the second half. For the text, the plate or the outline, add color keys at points through either leg: the graphic can wash to the team color as it leaves and back to white as it arrives. Color keys are scoped to the selected piece too. **Save clip** puts the named clip in the show's library and in the studio's transition dropdowns; nothing is applied from this window. On air, a per-piece exit crops each item out of the outgoing frame and moves it on its own, while a per-piece arrival runs on each item's own box.

Clips live in the show's library and are written on their own as **`.spt`** files. Because the clip is copied onto the layout or element that uses it, an exported `.spl`, `.spd` or saved game always carries its motion with it — nothing points at a library entry that might move.

### Motion a Value Follows (Animation Maker)

**Animation Maker** keys motion rather than a hand-over. A loop runs from its first key to its last for as long as the graphic is up — a bob, a sway, a breathe, a spin, a color cycle — and **ping-pong** runs it back the other way instead of snapping to the start. Tick **Play when the value changes** and the same clip becomes the flourish a new number plays: a pop, a ticker roll, a slide-in.

Apply it to an element and it replaces the two motion presets for that element; the value-change form runs after the new value lands. Animations are written as **`.spa`** files and, like transitions, are copied onto the element that uses them so they save with the layout, the display and the game.

### Per-Window Layout Choice

The staged layout and display are chosen **per window**. Open a second console with **New Panel** (the ⧉ icon) and it can be lining up a lower third on display 2 while the first window works the scorebug on display 1. Nothing you stage moves until **Update Output**. A detached panel carries its own **sound level meter** and show line under the preview, so the operator at that screen sees the output level and what is on air without turning back to the main window.

Below the staged preview sits a second, smaller thumbnail: the **audience view**. It mirrors exactly what the chosen display is really showing on air, and it follows Update Output, not your staging. It's a monitor, not another preview — you can point it at any display to check what that screen looks like.

Under the preview is a **sound level meter** with the peak level the machine is putting out, next to the on-air display and layout, so you can see at a glance what is live and whether audio is actually flowing.

Above the meter sit **twelve quick-layout buttons**, navy in every theme, in three rows of four. Each one can point at any layout on **any display** — a scorebug, a lower third, a sponsor board — and every detached panel carries the same twelve. Right-click a button to reassign it, or to **clear** it so the button does nothing until it is assigned again. By default a press only **stages** the layout, so Update Output still sends it; **Preferences → Quick layout buttons also update output** makes the same press go straight to air. The assignment and that switch are stored in preferences, so they follow the operator, not the game.

Above the layouts, **QUICK MEDIA** carries another twelve assignable buttons. Left-click an assigned button to cue that clip, camera or microphone immediately; right-click to choose a different library item or clear the slot. Empty slots open the picker when clicked, and the same assignments appear on the main rail and every detached panel.

### Linking Displays Together

A layout can be **linked** to a layout on another display. Choose it under **LINK THIS LAYOUT TO**, and tick **both ways** if the link should work in reverse too — then choosing layout A on display 1 also stages layout F on display 2, and choosing F on display 2 stages A on display 1. One **Update Output** publishes both.

A link that points at another display can't survive a single-display export (there's no second display in the file), so it is cleared on import. That's deliberate: a file never silently rewires your show.

### Copying and Moving Layouts

- **Copy to…** clones a layout — plus its artwork — onto another display as an independent copy. Editing one does not touch the other.
- **Move to…** hands the layout over entirely, artwork and identity included, and follows it to the target display so you stay where you were working.

A display never gives away its last layout; there is always something on that screen.

### Sharing Parts Between Layouts

If two layouts need the same score bar, don't build it twice. In the studio press **PARTS +** and pick elements from another layout on any display in the game. The copies land nudged clear of the original and stay **linked**: move one, resize one, restyle one, and every copy follows on every layout. That's how you avoid a dozen nearly identical scorebugs.

When one copy should stop following, open its properties and press **Break link** — that copy becomes independent while the others stay together.

### Adding Embedded HTML

**HTML +** drops a live HTML/CSS widget on the graphic. It is drawn by a real browser engine, so the studio, both previews and the audience output show the same picture, and it can carry a full CSS layout — a sponsor ticker, a cleaned-up lower third, a countdown strip. Anything inside it can still read live data through `data-token` attributes and the small `window.ScorePlus.set(token, value)` helper, so the HTML element animates and updates like any other.

---

[← Home](Home) · [Getting Started](Getting-Started) · [Troubleshooting](Troubleshooting) · [Report an issue](https://github.com/lhultimate/ScorePlus/issues)
