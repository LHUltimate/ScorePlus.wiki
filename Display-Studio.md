# Display Studio

![The Display Studio with a Portland vs Seattle broadcast scorebar, layer list and element properties.](https://raw.githubusercontent.com/wiki/lhultimate/ScorePlus/assets/studio.png)

The studio is where the graphic is built. Start with the walkthrough below, then use the [Studio Reference](Studio-Reference) for every element and property.


## Design a Scorebug

Open **Display Studio** from the second row of the console. The studio opens maximized and fills the desktop: toolbar on top, layers on the left, property panel on the right, and the scorebug canvas in the middle framed with a border marking exactly where the artwork ends.

### Add Your First Three Elements

1. Press **TEXT +** in the toolbar. A text element appears on the canvas with placeholder content.
2. In the property panel, set **NAME** to something you'll recognise later (`Home score`), then set **TEXT** to `{{HOME_SCORE}}`. The canvas immediately prints the current value — the token is bound to the game, not to a typed number.
3. Press **SHAPE +**, then set **Shape type** to *Rectangle*, drag it behind the text, and give it a background color. The layer list on the left controls the stacking order — the top row is the front of the picture.
4. Press **LOGO +** and choose which team it shows. Logos themselves are configured in the console's **…** team box, not here, so one imported logo serves every layout.

### Positioning, Resizing and the Modifier Keys

Drag an element to move it, or type exact **X**, **Y**, **Width** and **Height** values in the property panel and press **Enter**. The canvas is scaled by the panel, so all four edges stay reachable no matter how big the window is.

Matching plates never have to be measured by eye: **Copy size** remembers one item's width and height and **Paste size** gives them to everything selected (`Ctrl+Shift+C` / `Ctrl+Shift+V`). **Copy X Y rot** and **Paste X Y rot** do the same for position and rotation (`Ctrl+Alt+C` / `Ctrl+Alt+V`), so a second logo can land exactly on the first one's spot and angle.

With several items selected, a group edit only follows the field you actually changed. Setting a colour, a border or a shadow never moves the group, and typing a new **X** moves all of them together.

Hold a modifier while resizing for precise control:

| Hold | While resizing |
| --- | --- |
| `Ctrl` | The box and **all of its text** scale together, instead of text keeping its point size |
| `Shift` | Aspect ratio is locked — drag one edge and the other follows proportionally |
| `Ctrl` + `Shift` | Both at once |

### Selecting, Layering and Deleting

| Action | How |
| --- | --- |
| Select one element | Click it |
| Add or remove an element from the selection | `Ctrl` + click |
| Add a range of elements | `Shift` + click |
| Deselect everything | `Escape` (or click empty canvas) |
| Select layers | `Ctrl` + click rows in the layer list, `Shift` + click for a contiguous range |
| Delete the selection | `Delete` |
| Change many at once | Change any property — box, border, color, gradient, opacity, size — with several selected |

Every property change with a multi-selection lands on all of them, so restyling a row of stat boxes is one color pick rather than six.

### Styling

The property panel only shows sections the selected element can actually use: text gets typography, rotation, transitions and player data; a logo gets a team picker; a video box gets a media tag and an audio output; a shape gets a shape type. Anything irrelevant stays hidden.

Options available on almost everything:

- **Border** — thickness and color, fixed or from a team palette slot. Zero thickness hides it entirely, and a shape with a transparent background becomes a clean outline.
- **Gradient background** — a second color and a direction in degrees, and both colors can be team slots.
- **Paint & texture** — open the finish editor for any text, shape or logo. It can paint a multi-stop gradient on the text and on the plate, linear or radial, then lay a material over either one.
- **Opacity** — per element, so a stat box can sit at 60% over live video.
- **Color sources** — anywhere a color is offered, choose *Custom* for a hex/alpha picker, or **Home Primary**, **Home Secondary**, **Away Primary**, **Away Secondary** so the graphic recolors itself when you change a team's identity. The picker's **Pick from screen…** button hides the dialog and samples any pixel on any monitor, so a sponsor's exact color is one click away.

### Paint, Material and Logo Finish

Select an element and press **Paint & texture…**. The window has two columns — **text** and **plate** — and every control applies to the live graphic while you move it. You do not need to tick a separate "use this finish" box first: moving a slider or picking a material switches the finish on.

1. Choose a **material** — `Matte`, `Metal`, `Chrome`, `Glass`, `Frost`, `Fabric`, `Velvet`, `Stone`, `Concrete`, `Paper` or `Hologram` — then tune roughness, glossiness, ambience, shine, metallic, grain, emboss, bevel, satin, iridescence, opacity, scale, contrast, light angle and tint.
2. Add any number of **gradient stops** to the text or the plate, switch to radial, and set the angle or centre. The stop list is live; add, remove and recolor a stop without closing the window.
3. For a **logo**, the plate finish still paints the area around the crest, and the same finish is washed across the logo artwork itself. The text finish follows the logo's transparent areas too, so an imported team crest is not a flat image sitting on top of an untouched material.
4. Press **Done** when the look is right. The finish is stored with the element and travels in the layout, display and saved game.

This is the quickest way to make a sponsor mark look embossed, give a score plate a brushed-metal edge, or turn a flat team logo into a glass or chrome badge without editing the source image.

### Type and Motion

Every text element picks its own font from 25+ installed families, or imports a `.ttf`/`.otf`/`.ttc` of its own (kept in the app's `Fonts` folder so the layout travels with it). Each one can be **bold**, *italic*, <u>underlined</u> or ~~struck through~~, rotated to any angle, and animated.

Two separate animation systems, easy to confuse:

- **Value transition** — what happens when the number/word changes. Thirteen choices:
  `Cut`, `Fade`, `FadeScale`, `Slide Up`, `Slide Down`, `Slide Left`, `Slide Right`, `Wheel Up`, `Wheel Down`, `Flip`, `Zoom`, `Pop`, `Drop`
  Set the crossing time from **0 to 5 seconds**. `0` is an instant snap.
- **Ambient motion** — `None`, `Pulse` or `Drift`, which runs all the time regardless of the value.

There is also a show-wide **value switch delay** in Preferences (0 by default): how long a graphic deliberately holds the old value before printing the new one. Use it when a fast-changing score needs a beat to be readable — say, 0.3 seconds.

### Live Artwork Instead of Numbers

Any text element can draw artwork from game state instead of (or alongside) typed text, chosen from the **ICON** section:

| Icon | What it draws | Follows |
| --- | --- | --- |
| **Timeout bars** | A row of short horizontal lines, one per timeout the team has left; **Timeout bar size** scales the bars from 0.25× to 3× | Home or visitors timeouts |
| **Possession dot** | A dot on the left edge for the visitors, on the right for home (mirrorable) | Possession |
| **Bases** | Three diamond bases, filled when a runner is on, faint outline when empty | The runner on each base |
| **Possession arrow** | A solid arrow pointing into the plate of the team with the ball, and nothing at all on the other team | The team with the ball; **Visitors** picks the away plate and **Flip** turns the arrow around |
| **Timeout dots** | Round pips instead of bars, one per timeout left | Home or visitors timeouts |
| **Yellow card / Red card** | The referee's angled card, in its own yellow or red whatever the plate's colour is | Nothing — a fixed mark |
| **Custom** | An icon you made in the **Icon Creator**: a glyph on its own plate | Nothing — pick which made icon under **Made icon** |

They update themselves with no studio edit, and **every icon animates** with the element's own value transition: a base fades and pops in as a runner arrives and shrinks away when they leave, new timeout bars slide or dissolve into the row, and the possession dot slides across the plate when the ball changes hands. The possession dot and the text are exclusive: turning on the dot removes the text rather than sitting under it. Small icons keep their size when you resize the box, unless you hold `Ctrl`, exactly like text.

A baseball base has two colors of its own: the **outline** follows the element's text color, while **Base fill** sets the inside independently — a fixed color, or one of the team palette slots, so a lit base can wear the scoring team's color.

### Canvas Size and Background

Beyond the canvas's own bar you choose the size: **HD (1280×720)**, **Full HD (1920×1080)**, **QHD (2560×1440)**, **4K UHD (3840×2160)**, **Vertical (1080×1920)** or **Square (1080×1080)**. Changing it scales the layout and is remembered with it.

**Canvas background** belongs to the layout — green screen, navy, black, any color, or a typed hex — and the studio, the program preview and the audience all paint the same thing. The **Reset** button puts it back to the ScorePlus navy; it sits beside the green-screen button so a chroma key and a clean backdrop are one click apart.

### Multi-Select, Duplicate, and the Finer Points

- Layers list runs **front of the picture at the top**.
- Every element flies forward/back with the layer buttons, or you can drag rows.
- The canvas is a real drag surface: no element can be pushed outside it, and an element can sit flush with any edge.
- The studio itself follows the app's theme, so a light theme gives you a light studio — but the artwork never changes color because of a theme. The graphic keeps the colors you designed.

## See also

The [Studio Reference](Studio-Reference) lists every element type, property and keyboard shortcut. Data bindings live in [Data Tokens](Data-Tokens).

---

[← Home](Home) · [Getting Started](Getting-Started) · [Troubleshooting](Troubleshooting) · [Report an issue](https://github.com/lhultimate/ScorePlus/issues)
