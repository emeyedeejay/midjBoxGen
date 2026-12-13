# boxGenerator release notes

boxGenerator makes laser-cut finger-joint boxes and lanterns with fill patterns, a 3D preview and SVG/DXF export. It runs in the browser as one HTML file.

**Use it:** https://emeyedeejay.github.io/midjBoxGen/

Version numbers: the middle number goes up for new features and the last number for fixes. The version also shows next to the title in the app (click it for a short list), and every downloaded SVG records the version that made it.

---

## v2.0.1 (13 Dec 2026): Kerf is now half the cut width

A fix for the way the Kerf box was read.

- **Kerf now takes half the cut width**, the same figure as LightBurn's Kerf Offset and most other laser software. Before, the box held the full width and the app took half of it for each edge, which made it easy to enter twice the value you meant and get loose joints. Outlines grow and holes shrink by the figure you enter, so leave LightBurn's own offset at 0 for these files.
- **Your settings still cut the same.** Saved settings, your own defaults, saved material presets and older share links are converted once on load (halved), so an old design opens with the new, smaller number and produces the same cut. New share links use new names, so older links keep working.
- **Built-in materials** show the new figures (3 mm MDF is now 0.075 instead of 0.15).
- The shaded kerf strip in the cut layout is still the full width of the cut (twice your kerf setting).
- The cut files are unchanged for the same material and settings.

## v2.0.0 (10 Dec 2026): Text on any panel, free 3D turning

The first release from the new dev branch.

### Text

- **Add text, per panel.** "Engrave a name or label" is now **Add text**, in its own **Text** section after Extras. Each panel has its own switch, text (starting as the panel name), lettering, letter height, Clear pattern switch, choice of **Engrave**, **Score** or **Cut through**, and **Across** and **Up** sliders (0 to 100%, 50% is the middle).
- Text switches are greyed out for panels that are not in the box, and come back when the panel does.
- **True to the cut.** With Clear pattern off over a cut pattern, engraved and scored text only lands on material, and cut-through letters join the pattern holes they overlap into single holes, in 3D, the cut layout and the exports.
- **Smoother lettering.** Text is traced at about three times the detail, so strokes and curves are no longer wavy.
- Fixed: the middles of letters such as o, b and A were filled in on engraved text.
- Fixed: some text could lose letters or vanish completely, because neighbouring points of an outline did not quite meet.

### 3D view

- **Free turning.** Drag to rotate turns over the top and underneath without stopping, carries on briefly when you let go, and side-to-side always stays level. The view cube and Home stand it upright again.
- **Spin with mouse.** Turning it on captures the mouse with a dot in the middle of the view and the box still; the further you move from the middle, the faster it turns that way, like pushing it, including over the top. Esc lets go and it keeps spinning; click the view to steer again.
- **Thin bridges.** A new menu next to Hidden lines: Off, Mark, or Mark with sizes. Markers and widths show in the 3D view and the cut layout, and the warning sits at the top left of the preview so the sidebar no longer jumps. Replaces the Fragile spots switch.
- **Lantern.** Brightness slider; the glowing orb is about half its old size.

### Materials and textures

- New **birch ply**, **bamboo** and **MDF** textures, made for boxGenerator with Google Gemini (Nano Banana 3) from text prompts and blended to tile seamlessly. MDF also has a warmer, lighter colour.
- The cut layout shows the same textures as the 3D view, at the same grain size.
- **Darker / lighter** is named to match its direction; grain size runs from 1 to 500%.
- **Edge darkness** replaces "Cut edges": higher means darker, default 10%, with a short explanation. Saved settings carry over.

### Patterns

- **Own file per panel.** Silhouette cut-out, Image halftone and SVG artwork: pick a panel at the top of Fill pattern, then load a file for just that panel; **Remove own** puts it back on the all-panels file.
- Finger width and spacing are sliders in multiples of the material thickness.

### Settings and layout

- **Defaults.** Every setting saved with your defaults shows a faint ★, bright when yours differs from the built-in one. Click a ★ to make that setting's current value your default, or click a bright one to undo it.
- Double-click a setting's name, slider or value to reset it to its default; drag a slider's name left or right to change it.
- **Bed use** replaces "Sheet use" and now measures how much of the laser bed the parts cover; it used to read far too high.
- Part spacing of 0 mm now packs parts edge to edge, even when side panels are left out.
- Layout margins have one row each; divider height shows its full value; Extras hole sizes show plain "mm" and are described as diameters.

## v1.57.1 (9 Dec 2026): Bamboo and MDF textures

- **Photographed bamboo texture removed.** Bamboo uses the drawn texture again.
- **MDF texture.** MDF now shows a subtle fibre texture in the 3D view, drawn by boxGenerator itself, so no licence applies. Grain size also scales it.

## v1.57.0 (9 Dec 2026): Grain size

- **Grain size.** A new **Grain size** slider under Material (shown for wood and bamboo) scales the grain texture in the 3D view from 25% to 400%. Double-click it to go back to 100%. Saved with your settings and defaults.

## v1.56.1 (9 Dec 2026): Seamless bamboo

- **Seamless bamboo.** The bamboo texture is now a seamless one (about 250 mm square per repeat), so large panels show no joins or mirrored repeats.

## v1.56.0 (9 Dec 2026): Realistic bamboo

- **More realistic bamboo.** Bamboo (and the Stained bamboo finish for a custom colour) now uses a photographed bamboo-ply texture in the 3D view instead of a drawn one. It is greyscale, tinted by the material colour, follows the Grain direction setting, and adds about 60 KB to the page.

## v1.55.0 (9 Dec 2026): Cut edges slider

- **Cut edges slider.** A new **Cut edges** slider under Material makes the cut edges (finger ends and the insides of pattern holes) lighter or darker than the faces in 3D, from -60% to +40%. It starts at -12%, just enough to see the joints; double-click to go back to that. It also shades the charred colour when Show cut edges dark is on. Saved with your settings and defaults.

## v1.54.1 (9 Dec 2026): Studio lighting removed, floor patch fixed

- **Studio lighting removed.** The Lighting list now offers **From viewer** and **Flat** only; a saved Studio setting opens as From viewer.
- **Fixed: a dark patch on the inside floor.** A small rectangle of speckled shadow showed on the inside of the bottom panel (with or without a hole). It was a stray shadow from a light that should not have cast one; it is gone.

## v1.54.0 (9 Dec 2026): Lighting choice with Flat

- **Lighting choice.** The **Light from viewer** switch is replaced by a **Lighting** list in the 3D view's top bar: **From viewer** (the light comes from where you are looking), **Studio** (fixed lights round the room) and the new **Flat**.
- **Flat lighting.** No shading at all: every face shows the plain material colour, exactly as chosen. The cut edges are drawn a shade darker so finger joints and pattern holes still read (or charred, if Show cut edges dark is on).
- **Fixed: From viewer.** The bottom came out lighter than the other sides. From viewer now uses an even all-round light plus the light from your eye only, so every face seen square-on is equally bright (within about 4%).

## v1.53.2 (9 Dec 2026): Underside lighting

- **The underside is lit properly.** Seen from below, the bottom panel looked grey in both lighting modes, because no light reached it. A soft light bouncing up from the table and a lighter ground tone now light it like the other sides, and the viewer light sits closer to your eye so faces at an angle are lit more evenly.

## v1.53.1 (9 Dec 2026): Even studio lighting

- **Studio lighting rebalanced.** The studio lights stay fixed in the room, but they were weighted towards one side, so whichever side faced that light looked white and the others grey. A second front light and a moved back light now light all four sides equally (within about 2%), from every angle, with the top a little brighter so the box still looks solid.

## v1.53.0 (9 Dec 2026): Panel names in 3D, even studio lighting

- **Panel names in 3D.** New **Panel names** switch in the 3D view's top bar shows each panel's name (FRONT, BACK, LEFT and so on, or A1, B1 in Panel mode) on a small label in the bottom-left corner of its outside face, as you look at it, clear of the finger joints. The 3D view only; the cut files are unchanged.
- **More even studio lighting.** With Light from viewer off, every side of a light-coloured box now shows light, with a little shading left for depth, instead of only the front being bright.

## v1.52.0 (9 Dec 2026): Light from viewer, evenly lit panels

- **Light from viewer** (new switch in the 3D view's top bar, on to start): the main light now travels with the camera, slightly above and to the right of your eye, so whichever side faces you is the brightest. Turn it off for the fixed studio lighting.
- **Fixed: some panels always looked dull.** Panels that are mirrored into place (such as the right side and the top) were inside out as far as the lighting was concerned, so they stayed dark whatever the angle. They now light the same as the others.

## v1.51.0 (9 Dec 2026): Lighter or darker colours, charred edges

- **Lighter / darker.** A new slider under Material lightens (up to +60%) or darkens (down to -50%) any material colour in the 3D view, including your custom colour. Double-click it to go back to 0. It is saved with your settings and defaults.
- **Cut edges dark.** New **Show cut edges dark (charred)** switch: on shows every laser-cut edge, including the finger ends and the insides of pattern holes, as dark brown-black, as they come off the laser; off shows them in the material colour.

## v1.50.0 (9 Dec 2026): Panel mode moves to Labs

- **Panel mode is now a Labs feature.** The Box / Panel switch is hidden unless you open the page with `?labs=1` on the end of the address (for example https://emeyedeejay.github.io/midjBoxGen/?labs=1). Your browser remembers it; `?labs=0` hides it again. A design or link saved in Panel mode opens as a box while Labs is off.

## v1.49.1 (8 Dec 2026): Engraved panels in 3D

- **Fixed: engraved panels in 3D.** Where an engraved shape was split at a join, the 3D view filled it in solid (for example half a turtle's head, eyes and all). The cut layout and downloads were already right; the 3D view now matches them.

## v1.49.0 (8 Dec 2026): Separation distance, no bridges when engraving

- **Panel mode: Separate by.** **Show the pieces separated in 3D** now has a **Separate by** distance in mm (30 to start).
- **No bridges when engraving or scoring.** SVG artwork and the other picture-based patterns only add bridges when cutting through. Engraved or scored, every inner shape is kept and filled even-odd, so the result matches a fill in LightBurn, in the cut layout, the 3D view and the downloads.

## v1.48.0 (8 Dec 2026): Join choices for panel patterns

- **Panel mode: At the joins.** A new choice replaces the switch from v1.47.0: **Shapes carry on over the joins** (the pattern runs straight across, through the tails and sockets), **Leave out shapes that cross a join** (the pattern still lines up, but any shape crossing a join is dropped, so the joints stay solid without a wide strip) or **Keep a solid strip at each join** (the original behaviour).
- **Fixed: engraved and scored panel patterns** now carry on over the joins too, drawn right up to each piece's edge, instead of leaving a gap.
- **Show the pieces separated in 3D** (renamed from "Spread the pieces apart") now leaves a much wider gap between pieces.
- Tidier spacing for the ZIP switch under Export.

## v1.47.0 (8 Dec 2026): Panel pattern over the joins, rounded dovetails

- **Panel mode: the pattern runs over the joins.** New **Pattern runs over the joins** switch (on to start): the pattern is laid over the finished panel and cut out before it is split, so shapes carry straight on across the joins, even through the tails and sockets. Only the solid border stays clear. Turn it off for the previous behaviour, with a solid strip either side of each join. Engraved or scored patterns always keep off the joins.
- **Panel mode: rounded dovetails.** New **Round the corners** setting (mm radius, 0 = sharp) rounds the tail tips and the sockets they sit in. It is limited so the tails keep their shape.

## v1.46.0 (8 Dec 2026): View cube, material presets, scored outlines

- **Score the outermost outline (SVG artwork).** With **Skip the outermost outline** on, the new **Score the outermost outline** switch scores the outline (blue) and cuts the shapes inside it (red), keeping the rest of the panel. It shows in the cut layout and 3D view, and goes into the SVG (blue score path) and DXF (SCORE layer). Not used in Panel mode.
- **View cube.** A small cube in the top-right corner of the 3D view turns with the camera. Click a face for the front, back, left, right, top or bottom view, a corner dot for a three-quarter view, or **Home** for the starting view. Click the face you are already looking at to swing round to the opposite side. The view glides there.
- **Your own material presets.** Under Material, **Save as preset** keeps the current thickness, kerf and material (including a custom colour) under a name; they appear under "My presets" in the list, and **Delete preset** removes the one selected.
- **Export and import your defaults.** **Export my defaults** saves your defaults and material presets to a file; **Import my defaults** loads them on another browser or computer.
- **★ markers.** Every setting is saved with your defaults; a ★ now marks each setting where your default differs from the built-in one. Hover over it to see both values.
- **Each panel as its own SVG.** New **Put the panel files in one ZIP** switch: on gives one ZIP, off downloads a separate SVG per panel. A single panel always downloads as a plain SVG.

## v1.45.1 (8 Dec 2026): SVG artwork matches LightBurn

- **Fixed: SVG artwork now matches a LightBurn fill.** The black areas are cut out, and anything drawn inside a shape (such as the candle in a lantern's window) is left as material. Before, the outermost outline was skipped to start, which cut the opposite areas.
- **Skip the outermost outline** is now off to start; turn it on to cut only the shapes inside the outer outline.
- **Better bridges.** Each loose piece of material gets one short bridge, across the shortest gap to its nearest neighbour (as wide as Wall thickness), instead of two long straight ones, so detailed artwork keeps far more of its shape.

## v1.45.0 (8 Dec 2026): SVG artwork pattern

- **New SVG artwork (vector) pattern.** Under Image & Text in the pattern picker, choose **SVG artwork (vector)**, then **Choose SVG file…**. The closed shapes in your file are cut out as crisp vector shapes (not turned into a bitmap) on any panel, and it works in Box and Panel mode.
- **Fit, Size, Invert:** Fit inside, Fill panel (crop) or Stretch; a Size percentage; and Invert to cut around the artwork instead.
- **Skip the outermost outline** cuts only the shapes inside a drawing's outer outline, which suits line art such as lanterns. Turn it off to cut the whole silhouette, with shapes drawn inside it left as material and joined by small bridges (set by Wall thickness).
- Open lines are ignored; only closed shapes are used. The file is remembered in your browser and saved with your designs, but not in share links.

## v1.44.3 (7 Dec 2026): MIT Licence

- boxGenerator is released under the MIT Licence, with a LICENSE file in the repository and a licence section in the README and the Credits panel. The third-party works keep their own licences.

## v1.44.0 (7 Dec 2026)

- **New Panel mode.** Use the **Box / Panel** switch at the top of the controls to make one large panel instead of a box. It is split into pieces that fit your laser bed, and the pieces join with dovetails.
- **Shapes:** rectangle (with optional rounded corners), circle or oval, or any outline from an SVG file. With an SVG, the largest closed shape is the outline and closed shapes inside it are cut out; it is scaled to the width you set.
- **Splitting:** automatic (the fewest pieces that fit inside the bed's margins) or a set number of pieces across and down. Pieces are named by column and row, A1 at the top left.
- **Dovetails:** tail width, depth, angle and spacing, plus a fit clearance. Kerf is allowed for automatically. Tails are kept clear of the outline and of crossing joins.
- **Continuous pattern:** the fill pattern is laid out once across the whole panel, so it lines up over the joins. It stays out of a solid border and a solid strip either side of each join; shapes crossing those edges are trimmed, and slivers too thin to cut are left out.
- The 3D view shows the panel lying flat and assembled, or spread apart. The cut layout, SVG, DXF, job estimate, fragile-spot check, designs, share links and your defaults all work with panels.
- **Faster Voronoi:** large Voronoi patterns are now worked out many times faster (a 1200 × 800 mm panel went from about 18 seconds to about 1). Boxes are unchanged.
- Credits now include Clipper (Boost Software License), which Panel mode uses for cutting and offsetting shapes.

## v1.43.1 (7 Dec 2026)

- New **Credits and licences** panel at the top of the "What's new" list (click the version badge). It credits three.js and the fonts with their licences, and links to the full list.
- The repository now has THIRD_PARTY_NOTICES.md, including the three.js MIT licence text, and the README has a short credits section.

## v1.43.0 (7 Dec 2026)

- **A tab for each panel in Fill pattern:** All panels, Front, Back, Left, Right, Top / lid and Bottom replace the "Pattern for" list. An orange dot marks a panel with its own pattern; a crossed-out tab has no pattern.
- On a panel's tab, a **Pattern on the …** switch turns that panel's pattern on or off. The six panel switches only show on the All panels tab.
- **Fixed:** choosing or changing a pattern on a panel's tab now switches that panel's pattern on. Before, a panel that was switched off stayed blank, so its own pattern never appeared.
- **Fixed:** changing other settings (box size, lid, layout) while on a panel's tab no longer gives that panel its own pattern by mistake.
- The pattern size readout now describes the panel you are editing.

## v1.42.0 (7 Dec 2026)

- New **Show the lid raised in 3D** switch in the Lid section, with **Raise the lid by** (50 mm to start). It lifts the top panel, or the lift-off lid and its locator, above the box so you can see inside. Hidden when there is no lid.
- Only the 3D view changes; the cut files stay the same. The setting is saved with your designs, share links and your own defaults (★ Set as my defaults).

## v1.41.2 (7 Dec 2026)

- Unit labels such as **× thick**, **mm dia.** and **% of inside** were cut off at the new text size. Each number box and its unit now share one slot, so long units fit and the boxes still line up.
- **Finger joints** now shows the real sizes in mm, for example "With 3 mm material: fingers about 9 mm wide with 9 mm gaps".

## v1.41.1 (7 Dec 2026)

- In the 3D view, dimension lines and sizes are now hidden wherever the box is in front of them, instead of showing through it.

## v1.41.0 (7 Dec 2026)

- **Separate light or dark for the controls panel:** a small button at the panel's top right cycles **Auto**, **Light** and **Dark**, independently of the preview's own button in the top bar. It starts on Dark, the original navy look, and is remembered.
- **Resizable controls panel:** drag its right edge to make it wider or narrower (280 to 640 px). Double-click the edge to go back to the standard width. The width is remembered.
- Warning text about the bed size is now readable in both themes.

## v1.40.0 (7 Dec 2026)

- **Easier to read:** the interface now uses Inter, a font designed for screens, with equal-width numbers. Hint text is larger, and pale text is stronger; every text colour now meets the WCAG AA contrast level.
- **Light and dark mode:** a new button in the top bar cycles **Auto** (follows your device), **Light** and **Dark**. Dark mode covers the workspace, cut layout, 3D grid and labels, pattern picker and pop-ups; the navy sidebar is the same in both. Your choice is remembered.

## v1.39.0 (7 Dec 2026)

- A byline under the boxGenerator title.

## v1.38.0 (7 Dec 2026)

- The **Check for fragile spots** switch has moved to the cut layout's top bar as **Fragile spots**, next to Grid, Dimensions and Kerf. The bridge limit and the warning stay under Pattern.

## v1.37.0 (7 Dec 2026)

- New **Grid in front** switch on the cut layout draws the grid lines over the parts (darker but see-through) instead of behind them. It only appears on the Cut layout tab, greys out when the grid is off, and is remembered.
- Part sizes are now always drawn on top of everything, so the grid never hides them.

## v1.36.1 (7 Dec 2026)

- The cut layout now shows each part at its finished size. The kerf strip sits outside the part, in the waste, with the blue beam path running down its middle. Inside corners come out slightly rounded, as they do on the laser.

## v1.36.0 (6 Dec 2026)

- New **Kerf** switch in the cut layout's top bar shows or hides the shaded kerf strip along each cut line. It only appears on the Cut layout tab and is remembered. The cut files are unaffected.

## v1.35.1 (6 Dec 2026)

- 3D view shows the finished parts without the kerf allowance, so fingers no longer stick out of the joints
- Set as my defaults buttons no longer overflow

## v1.35.0 (6 December 2026): your own defaults

- New **★ Set as my defaults** button in the Export section. It remembers everything as it is now (bed size, margins, material, kerf, finger sizes, pattern and so on).
- From then on **Reset to defaults** comes back to your settings instead of the built-in ones, and a first visit in that browser starts from them.
- **Factory defaults** forgets your defaults and goes back to the built-in 100 mm MDF box.
- A note under the buttons says which defaults Reset will use, with the date you set them.
- Share links still compare with the built-in defaults, so they open the same way for anyone.

## v1.34.1 (6 December 2026): parts land at the bed's 0, 0

- The SVG page is now the size of your laser bed (from the Layout settings), not just big enough for the parts. The parts sit at the page's bottom-left, or at your margins or set position.
- Laser software lines an imported page up with the bed, so the parts now land at the bed's real 0, 0 instead of near the back of the bed.
- Multi-sheet jobs get a page holding every sheet side by side. The DXF already used the bed's bottom-left as 0, 0 and is unchanged.

## v1.34.0 (6 December 2026): finished sizes and visible kerf

- The sizes printed on each part in the cut layout are now the finished part's size, not the size including the kerf allowance (a 100 mm panel now reads 100 × 100 mm).
- The kerf is drawn as a shaded orange strip along every cut line, outlines and holes alike, showing the material the beam burns away. It is the width of your kerf setting, so zoom in to see it.
- The cut files are unchanged: cut lines are still offset by half the kerf so the finished parts come out at the right size.

## v1.33.0 (6 December 2026): bed margins

- New **Margins** boxes in the Layout section for the top, left, right and bottom of the bed, in mm (all 0 to start).
- Parts are laid out inside the margins: the usable width and depth shrink, and a job that no longer fits moves on to another sheet.
- On the cut layout the margins are shaded and the usable area is dashed.
- With **Bottom-left, inside the margins** (the starting choice) the parts start at the left and bottom margins; **At a set position** still places them exactly where you say.
- Every sheet's parts now sit on the same bottom line, to match the bottom-left origin.

## v1.32.0 (6 December 2026): box position in 3D

- New **Box at** setting in the 3D view's top bar:
  - **Front-left corner at 0, 0** (the starting choice): the box's front-left bottom corner sits on the grid's 0, 0, marked with a red dot.
  - **Set position:** type X (to the right) and Y (going back) in millimetres to put that corner anywhere on the grid.
  - **Centre of the grid:** the previous behaviour, with the grid measured from the middle of the box.
- The grid numbers count from 0, 0, and the note in the corner explains the axes.
- Your choice is remembered. The cut layout's bottom-left origin from v1.31.0 is unchanged.

## v1.31.0 (6 December 2026): bottom-left origin

- The cut layout now works like most lasers: 0, 0 is the bottom-left corner of the bed, marked with a small red dot.
- Parts sit in the bottom-left of the bed, and the rulers count up from 0 along the bottom and up the left side.
- **At a set position** measures X from the left and Y from the bottom, and the preview shows the parts exactly where they will go.
- The SVG now also measures from the bottom-left (the page extends below the parts by the Y amount), matching the DXF, so both files line up the same way on the bed.

## v1.30.0 (6 December 2026): place the parts on the bed

- New **Place the parts** setting in the Layout section: **At 0, 0** (the default) or **At a set position** with X and Y in millimetres.
- The page grows to fit, so the parts land exactly where you set them when the file is imported. (From v1.31.0 both files measure from the bottom-left.)
- Applies to the single SVG, the DXF and the per-panel ZIP. Handy for lining a job up with a jig or a marked spot on the bed.

## v1.29.0 (6 December 2026): version numbers

- The version now shows next to the boxGenerator title. Click it for a "What's new" list of every version.
- Downloaded SVG files carry a note saying which version made them, so you can tell later which version produced a cut file.
- The repository now has a change log and these release notes.

## v1.28.0 (6 December 2026): new starting box

- A fresh page, or **Reset**, now gives a plain 100 × 100 × 100 mm box measured on the outside, in 3 mm MDF, with no pattern.
- The starting kerf is 0.15 mm so it matches the "3 mm MDF" preset, which now shows in the preset box.
- Your browser still remembers your last design; press **Reset** to see the new starting box.

## v1.27.0 (6 December 2026): readable share links

- Share links are now plain settings you can read and edit, for example `#pat=dashRows&mat=mdf&w=250&d=130&h=90`.
- Only settings that differ from a fresh page are included, so links stay short.
- Panels with their own pattern use the panel name as a prefix, for example `top.pat=qr`.
- Older coded links (`#d=…`) still open.

## v1.26.0 (6 December 2026): fragile-spot switch

- New **Check for fragile spots** switch under Wall thickness. Turn it off to hide the red warning and the red circles on the cut layout; the limit box greys out until you turn it back on.
- Your choice is remembered.

## v1.25.0 (6 December 2026): more scenes

- **Constellations:** each side shows a real star pattern (Orion, the Southern Cross with its pointers, Scorpius, the Big Dipper, Cassiopeia), with dotted joining lines and faint background stars.
- **Desert cacti:** saguaro silhouettes with a sun.
- **Baobab at dusk:** a baobab silhouette with a setting sun.

## v1.24.0 (6 December 2026): fonts and stencils

- Text and labels can use 4 fonts on your computer, 21 Google fonts (including Bebas Neue, Lobster, Pacifico, Cinzel, Permanent Marker and Press Start 2P) and 5 stencil fonts (Black Ops One, Allerta Stencil, Stardos Stencil, Saira Stencil and Big Shoulders Stencil).
- Google fonts download the first time you choose them, then the box redraws. If one cannot load, a system font is used and a message says so.
- Lettering cut right through the panel gets small bridges across the middles of letters such as O, A and B so nothing falls out. Stencil fonts have their bridges designed in.

## v1.23.0 (6 December 2026): designs, sharing, labels and new patterns

- **My designs:** save the current box under a name with a small picture; load, delete, export and import designs.
- **Share links:** one button copies a link that opens the same box for anyone (everything except an uploaded picture).
- **Name or label:** engrave a name on any panel, at the top, middle or bottom, in your chosen letter height. It clears the pattern behind it and appears in the SVG, DXF, cut layout and 3D view. Find it under Extras.
- **QR code pattern:** type a web address or short text and it becomes a scannable code. Engraving scans best; cut through, the squares are kept apart so none fall out.
- **Each panel as its own SVG:** downloads all panels as separate files in one ZIP.
- **New patterns:** lantern scenes (Table Mountain, savanna sunset, mountains, pine forest, night sea, lighthouse, Halloween, hot-air balloons, snowy village), gears, gear train, jigsaw puzzle, dragon curve, Sierpinski carpet, Apollonian gasket, ginkgo leaves, feathers, dandelion clocks, fireflies, moon phases, Shweshwe print and mudcloth.
- **Quicker to use:** ‹ › buttons and the **,** and **.** keys step through patterns, **R** picks one at random, the picker shows recently used patterns, folded sections show their main setting, and on phones the settings slide in from a ☰ button.
- **Faster and more accurate:** unchanged panels reuse their 3D model; the fragile-spot check no longer flags sturdy points or engraved patterns.
- Sheet use is shown with the other box details.

## v1.22.0 (5 December 2026): speed

- The 3D view only redraws when something changes, and shadows are only recalculated when the box or light moves. This cut background drawing work by roughly nine tenths.
- The view you are not looking at is not rebuilt until you switch to it; patterns are reused when a change does not affect them.
- The pattern picker opens instantly; thumbnails draw as they scroll into view.
- Drag a setting's name left or right to change its number (**Shift** for big steps, **Alt** for fine ones).
- Keyboard shortcuts: **1** and **2** switch views, **P** opens the picker, **F** fits the view, **L** toggles the lantern, **S** downloads the SVG, **[** and **]** change the pattern size, **?** lists them all.

## v1.21.0 (5 December 2026): custom colour

- A **Custom colour** swatch opens a colour picker for any box colour.
- Choose a finish: painted (smooth), stained wood or stained bamboo, which tints the grain.
- The colour only changes the preview, not the cut files.

## v1.20.0 (5 December 2026): pan and zoom the cut layout

- Scroll to zoom around the pointer, drag to pan, pinch on touch screens, or use the + − Fit buttons. Double-click to see the whole layout.
- The drawing stays sharp at any zoom, and the view stays put when you change settings.

## v1.19.0 (5 December 2026): pattern scale

- **Fit whole repeats:** adjusts the scale slightly on each panel so whole repeats fit with an even border.
- **Repeats across the front:** size the pattern by count instead of millimetres.
- **Readout:** shows repeats on the front, how much of the panel is open, and any fitted size.
- **Fragile-spot warning:** flags bridges thinner than your limit (2 mm to start) and holes under 1 mm, with red circles on the cut layout.
- A slider sits under the scale box.

## v1.18.2 (5 December 2026): steadier candle flicker

- The candle flicker no longer moves the light; it varies brightness and warmth at random, with occasional dips like a draught, and never repeats.

## v1.18.1 (5 December 2026): lantern light fix

- Fixed the light sphere growing each time it was moved; it is now a fixed size and always stays inside the box.

## v1.18.0 (5 December 2026): candle flicker

- New **Flicker like a candle** switch and strength slider for the lantern light.

## v1.17.0 (5 December 2026): lantern walls and light position

- Lantern light now throws the pattern's shadows onto walls round the box, with a wall distance setting.
- Sliders place the light anywhere inside the box by percent, left to right, bottom to top and back to front.

## v1.16.0 (5 December 2026): new interface

- A dark blueprint-style sidebar with numbered sections that fold away, switches instead of tick boxes, units joined to their number boxes, and SVG and DXF buttons always at the bottom.
- The material preset now stays on your choice and shows "Custom" when you change thickness or kerf by hand.

## v1.15.0 (5 December 2026): bamboo and grain

- Bamboo added as a material, with 3 mm and 5 mm bamboo plywood presets.
- Wood and bamboo show grain in 3D and in the cut layout, running horizontally or vertically.
- The chosen material is now remembered.

## v1.14.0 (5 December 2026): overnight batch

- A large batch of new patterns and features added overnight on 4 to 5 December, taking the catalogue to about 300 patterns.

## v1.13.0 (4 December 2026): boxGenerator

- Renamed to boxGenerator.
- New option to invert engraving.

## v1.12.0 (4 December 2026): many more patterns

- A large batch of new fill patterns across every category.

## v1.11.4 (4 December 2026): outside-up layout

- Every panel is drawn outside-up in the SVG and DXF, so the inner face sits on the bed and nothing looks reversed.

## v1.11.3 (4 December 2026): mirrored text fix

- Fixed text and monogram patterns reading backwards on two sides.

## v1.11.2 (4 December 2026): option names

- Removed "blue" from the engrave and score option names.

## v1.11.1 (4 December 2026): engraving in 3D

- Engraved and scored patterns now show on the outside faces in the 3D view.

## v1.11.0 (4 December 2026): view switches and missing panels

- Switches to show or hide the grid and dimensions.
- Spin the box with mouse movement.
- Leaving out a panel no longer leaves the box floating or the frames uneven.

## v1.10.0 (4 December 2026): grid units

- The 3D grid shows its units.

## v1.9.0 (4 December 2026): many new pattern types

- Added a long list of extra pattern ideas in one go.

## v1.8.0 (4 December 2026): more fill patterns

- More fill patterns.

## v1.7.0 (4 December 2026): wireframe views

- Wireframe views, with hidden lines shown, dashed or hidden.

## v1.6.0 (4 December 2026): inside or outside sizes

- Choose whether width, depth and height are inside or outside measurements.

## v1.5.0 (4 December 2026): blue colour scheme

- The interface moved to a blue colour scheme.

## v1.4.0 (4 December 2026): more patterns

- More fill patterns.

## v1.3.0 (4 December 2026): choose the panels

- Choose which panels are made at all, alongside which panels get the pattern.

## v1.2.0 (4 December 2026): panels separately

- Pattern settings can be set for each panel on its own, not just in pairs.

## v1.1.0 (4 December 2026): Voronoi dots

- Dots at the Voronoi intersections, either a set size or a random size within a range.

## v1.0.0 (4 December 2026): first version

- A standalone page for finger-joint laser boxes with a Voronoi fill pattern and SVG export.
