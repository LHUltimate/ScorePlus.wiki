# Studio Reference

![Display Studio with the artwork, layer list and element properties open.](https://raw.githubusercontent.com/wiki/lhultimate/ScorePlus/assets/studio.png)


Every toolbar button, element type and property in Display Studio, plus the display and layout bars, icons, safety rules and keyboard controls.

Layout: toolbar across the top, layers down the left, canvas in the middle, properties on the right, and the display/layout bars above the canvas.

### Toolbar

Every button is a capitalised label with a plus: **TEXT +**, **LOGO +**, **IMAGE +**, **SHAPE +**, **SPORT DATA +**, **PLAYER DATA +**, **VIDEO +**, **HTML +**, **LAYOUT +**, **PARTS +**.

### Element Types

| Type | What it draws | Notable properties |
| --- | --- | --- |
| **Text** | Any bound or typed string | Font, size, bold/italic/underline/strike, rotation, color or text gradient, texture, value transition, icon, quarter style, per-element down caps and play-clock colon |
| **Logo** | One team's logo | Which side (Home/Away); the artwork itself comes from the console |
| **Image** | A still picture imported with **IMAGE +** | The file is copied into the app, so the design survives the original being moved |
| **Shape** | Rectangle, circle or triangle | Shape type, fill or gradient, border, opacity |
| **Video** | Live clip from one tag | Media tag (or **ANY**), preserve aspect ratio, audio output, border, radius |
| **HTML** | A live web widget | Free HTML/CSS/JS, `data-token` bindings |
| **Layout** | Another layout, playing live inside this one | Source layout, keep the source's shape or stretch to the box |

### Properties Worth Knowing

Down-line capitals and the play-clock colon are per element, not global preferences. Select a text element that contains `{{DOWNS}}`, `{{DOWN}}`, `{{TO_GO}}` or `{{YARDS_TO_GO}}` and tick **Print the down words in full caps** to get `1st & GOAL`, `2nd DOWN` or `3rd & INCHES` on that element alone. A text element with `{{PLAY_CLOCK}}` can tick **Print the play clock with a colon (:22)** and prints `:22` instead of `22`; the rest of the graphics keep their own choice.

- **Quarter style** is per element (`Quarter 1`, `Q1`, `1` or `1st`), so two graphics can print the period differently in the same game.
- **Preserve video aspect ratio** locks the box to the clip's shape — nothing is stretched or cropped. Turn it off and the box can be any shape, with the picture filling it.
- **Media tag** decides which clips can appear. **ANY** accepts every clip.
- **Audio output** is per video element, independent of the clip's own speaker, so two overlays can feed two destinations.
- **Border** and **gradient** each take a fixed color or a team palette slot.
- **Paint & texture** opens the finish editor: a gradient on the text itself as well as the plate, with any number of stops, either linear at an angle or radial out from a centre. The same editor lays a material over the paint — `Matte`, `Metal`, `Chrome`, `Glass`, `Frost`, `Fabric`, `Velvet`, `Stone`, `Concrete`, `Paper` or `Hologram` — with fourteen knobs of its own: roughness, glossiness, ambience, shine, metallic, grain, emboss, bevel, satin, iridescence, opacity, scale, contrast and light angle, plus a tint. On a logo, the finish also follows the crest's own artwork rather than stopping at the plate behind it.
- **Opacity** is four sliders, not one: the whole element, the printed value, the background plate and the outline each fade on their own. A score can dissolve away while its plate stays solid, or a border can fade without touching the text.
- **Motion** has three routes: the built-in `None / Pulse / Drift` presets, a ready-made preset from the animation maker's list, or a saved clip that replaces them.
- **Rotation** is in degrees; negative angles are fine.
- **Text shadow** puts a shadow behind the letters, with its own colour, offset and softness. It is what keeps white names and scores readable over a photograph of a crowd, and a hard black shadow at 3–5 px is the classic broadcast look.
- **Transition** and its **duration** (0–5s) live with the element, next to the font controls.

### Keyboard and Mouse

| Input | Result |
| --- | --- |
| Click | Select one element |
| `Ctrl` + click | Add or remove from selection |
| `Shift` + click | Add to selection |
| `Ctrl` + click layer row | Select an extra layer |
| `Shift` + click layer row | Select every layer between the two clicks |
| `Delete` | Remove the selected elements |
| `Escape` | Deselect everything |
| `Ctrl` + resize | Scale the box and its text together |
| `Shift` + resize | Lock the box's aspect ratio |
| `Ctrl` + `Shift` + resize | Both |
| `F11` in any window | Toggle true full screen — no title bar, frame or taskbar; `Escape` restores the window |
| `Enter` in a value field | Commit and leave the field |

### Making Icons

The **ICON** section of the element panel draws live artwork — timeout bars, the possession dot or arrow, the baseball diamond, the referee's yellow and red cards — or an icon you make. Choose **Custom** in the Icon list, press **Icon creator…**, and draw one: a glyph (one to three characters — ★ ⚑ ▲ ⬤ or a letter), its colour and its plate, round or squared. Saved icons go into one shared library, so a house badge works in every layout and every display, and it travels inside any layout you export. Use **Import .spi…** and **Export .spi…** in the Icon Creator to move one icon, including its data states, between machines; a `.spi` is a ScorePlus Icon file.

**One design per data state.** In the Icon Creator, the **DESIGN FOR** picker chooses the fallback look or one data state. Select a state in the **DATA STATES** list and edit its glyph, colour, plate, offset, scale, opacity and rotation; those fields belong to that state alone, so the home and away marks can look completely different. **Add data state** creates another design, and the first matching state wins when the game runs.

**Photos as icons.** Select the fallback or a data state, press **Use photo…** and choose a PNG, JPEG, GIF, WebP or BMP. ScorePlus copies it into its own `IconImages` folder and draws the photo in place of the glyph for that design only. **Clear photo** returns to the glyph. Exported HTML embeds the picture, so the report remains self-contained.

### Display and Layout Bars

- **DISPLAY** — which screen you're editing; also where displays are added, renamed and removed.
- **TRANSITION IN** — the arriving layout's hand-over and its duration. The **Transition Builder** also has a **TIMELINE**: pick the layout, then order its items with **Move up / Move down**, and the hand-over runs them in that order instead of moving every box at once. **Layout order** clears the timeline back to a single beat.
- **LINK THIS LAYOUT TO** — the layout on another display that moves with this one, with a both-ways checkbox.
- **LAYOUT** — the display's layouts as thumbnails with their names underneath, plus **Import .spl… / Export .spl…** and **Import .spd… / Export .spd…**, **Copy to… / Move to…** and **PARTS +**.
- **LAYOUT +** — puts another layout inside this one as a resizeable live feed. It draws the source's real artwork, game values, video and animations, follows edits to the source immediately, and can keep the source's shape or stretch to the box. Loops are refused, so a layout can never contain itself directly or through another feed.
- **CANVAS BACKGROUND** — green screen, navy reset, black, custom color.
- **Size presets** — HD, Full HD, QHD, 4K UHD, vertical, square.

### Safety in the Studio

The studio is a real editor: a maximized window that never sizes past the working area, a canvas that scales with the panel and keeps all four edges reachable, and layer ordering that reads front-to-back. Multi-select plus one property change applies to the whole selection, so a row of stat boxes is never edited six times.

---

[← Home](Home) · [Getting Started](Getting-Started) · [Troubleshooting](Troubleshooting) · [Report an issue](https://github.com/lhultimate/ScorePlus/issues)
