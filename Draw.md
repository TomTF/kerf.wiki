There are four ways to a part: **Template**, **Sketch**, **Text** and **DXF file**. Name, quantity, the library (folder symbol) and **Add to sheet** stand at the foot of the right column in each of them.

## Templates

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/draw-template-dark.png"><img alt="The flange template with its dimensions on the right" src="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/draw-template-light.png"></picture>

Rectangle with corner radius, plate with holes, disc, ring, flange with bolt circle, slot, gusset and angle. Tap a dimension, type it on the number pad, and the part follows.

## Sketch

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/draw-sketch-dark.png"><img alt="A gusset in the sketch with one size still open" src="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/draw-sketch-light.png"></picture>

The tools stand in the rail beside the drawing: select, line, rectangle, circle, arc through three points, **Dimension** and **Several**. Points snap to each other and to the grid.

- **Sizes:** length, diameter, radius, angle, distance. With **Dimension**, tap an element twice for its own size, or two elements for the size between them.
- **Constraints:** horizontal, vertical, equal, parallel, perpendicular, tangent.
- **Dashed lines are not fully defined yet.** The note above the drawing names the open size or the open outline and leads to it.
- Undo and redo.

## Patterns

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/draw-pattern-dark.png"><img alt="A bolt circle of eight holes with one left out" src="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/draw-pattern-light.png"></picture>

A circle, rectangle or slot can be repeated as a **Row**, a **Grid** or a **Bolt circle**. The first element is the original and the copies follow it.

| Pattern | What you can set |
|---|---|
| Row | spacing, or edge to edge; along an axis or a line |
| Grid | rows and columns, also with offset rows |
| Bolt circle | full circle or a range, angle of the first hole |

Single copies can be left out. **Dissolve pattern** turns them into plain elements. Kerf finds holes over the edge, webs under 5 mm and enclosed holes, and offers fixes. A pattern has up to 2000 holes.

## Holes in a finished part

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/draw-holes-dark.png"><img alt="Four holes measured from the front left corner, with helper lines" src="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/draw-holes-light.png"></picture>

With **Cutting: Holes only** you draw holes for a part that already lies on the table. Every closed shape is a hole. Lines can be helper lines: dashed, they carry sizes and are never cut. At the machine you move the laser crosshair onto the **reference**, here the front left corner.

## Text

As single letters, or as a sign: a plate with the text cut out, where bridges hold the inner shapes of letters such as "A" and "O". Kerf warns about letters too close together, inner shapes too small and bridges too narrow. It uses the fonts installed in Windows or your own TTF or OTF file; in the browser only a file.

## DXF file

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/draw-dxf-dark.png"><img alt="A plate with a hole read from a DXF file" src="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/draw-dxf-light.png"></picture>

Kerf reads lines, circles, arcs, polylines with arcs, splines and ellipses. The unit comes from the file (`$INSUNITS`). Gaps up to 0.1 mm are closed and holes are found. Open contours and things Kerf does not read (text, dimensions) are listed.

From Onshape, export the face as DXF.

## Library

Save parts under a name and put them on a sheet later, with a quantity. Parts from templates, sketches and text can still be edited.
