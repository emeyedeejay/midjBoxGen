# boxGenerator release notes

boxGenerator makes laser-cut finger-joint boxes and lanterns with fill patterns, a 3D preview and SVG/DXF export. It runs in the browser as one HTML file.

**Use it:** https://emeyedeejay.github.io/midjBoxGen/

Version numbers: the middle number goes up for new features and the last number for fixes. The version also shows next to the title in the app (click it for a short list), and every downloaded SVG records the version that made it.

---

## v1.30.0 (6 December 2026): place the parts on the bed

- New **Place the parts** setting in the Layout section: **At 0, 0** (the default) or **At a set position** with X and Y in millimetres.
- In the SVG the position is measured from the top-left corner; in the DXF from the bottom-left, as each format expects. The page grows to fit, so the parts land exactly where you set them when the file is imported.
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

## v1.8.0 (4 December 2026): original site's patterns

- Added the fill patterns from the box generator website that inspired this tool.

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

- A standalone page for finger-joint laser boxes, modelled on an online box generator, with a Voronoi fill pattern and SVG export.
