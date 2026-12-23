There are four ways to a part: **Template**, **Sketch**, **Text** and **File**. Name, quantity, the library (folder symbol) and **Add to sheet** stand at the foot of the right column in each of them.

## Templates

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/draw-template-dark.png"><img alt="The flange template with its dimensions on the right" src="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/draw-template-light.png"></picture>

Rectangle with corner radius, plate with holes, disc, ring, flange with bolt circle, slot, gusset and angle. Tap a dimension, type it on the number pad, and the part follows.

## Sketch

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/draw-sketch-dark.png"><img alt="A gusset in the sketch with one size still open" src="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/draw-sketch-light.png"></picture>

The tools stand in the rail beside the drawing: select, line, rectangle, circle, arc through three points, [**Contour**](#free-contours), **Dimension** and **Several**. Points snap to each other and to the grid.

- **Sizes:** length, diameter, radius, angle, distance. With **Dimension**, tap an element twice for its own size, or two elements for the size between them.
- **Constraints:** horizontal, vertical, equal, parallel, perpendicular, tangent.
- **Dashed lines are not fully defined yet.** The note above the drawing names the open size or the open outline and leads to it.
- **Many sizes:** from 25 on, only the overall width and height stand at the drawing. Tap an element for its own.
- Undo and redo.

### Describe the part

Only with [AI support](Settings#ai-support) switched on. With nothing selected, tap **Describe the part** on the right and write it as you would say it: "Flange 350, bore 100, 8 holes for M24 on bolt circle 240, leave out the hole at the upper right".

- If a size is missing, Kerf **asks back** instead of guessing.
- The **proposal** takes the place of the sketch on the canvas, but is not in it yet. On the right is what to check: everything the model decided itself, and every size Kerf does not find in your words. Tick each row, or change the size there.
- **Change something** takes a change in words: "holes 14 instead of 11".
- **Apply** opens once everything is ticked. The proposal then is an ordinary sketch with sizes. It replaces the one before; undo brings that back.

An animal, a leaf or another shape without sizes of its own comes as a [free contour](#free-contours).

**With a photo:** add a picture of your hand sketch, with words or without. Choose the file, drag it into the window or paste it with Ctrl+V; JPG and PNG work.

- The sizes read from the photo stand together as numbers. Compare them with the photo: a tap on a number lights up its place in the drawing, a tap on the photo shows it large.
- **Wrong …** puts a misread size right, and the part is drawn again. That is one more request.
- To tick is only what the drawing does not show, or what the model assumed. **Kerf cannot notice a size that was misread and drawn just as wrong**, only the comparison with the photo does.
- Not every model takes photos. Kerf says so if yours does not.

**From the phone:** tap **From phone** and scan the QR code with the phone's camera. It opens a page that Kerf itself serves in your Wi-Fi: no app, no account, no other server.

1. If Windows asks about access to the network, choose **Allow**. If it was declined once, Windows does not ask again: allow Kerf under Windows Security › Firewall › Allow an app through firewall. Phone and computer have to be on the same Wi-Fi, not the guest network.
2. On the phone take a photo or choose a picture, add words if you like, and tap **Send**. Words alone work too. To dictate, use the microphone on the phone's keyboard.
3. The photo lies in **Describe the part**. If you are somewhere else in Kerf, it only says that a photo is there. A dot at **Draw** stays until it is dealt with. It never replaces another photo by itself and disturbs no job.

Put the page on the phone's home screen, then the QR code is not needed again. If the computer gets another address in the network, scan it anew.

**Dictate:** with a microphone connected, a text field here has a microphone in its corner. It opens the voice typing of Windows (as Windows key + H does), tapping again ends it. Windows sends what you say to Microsoft to recognise it; Kerf does not listen itself. Without a microphone there is no button.

[**Examples**](AI-examples) show what to write and what comes of it.

The model can be wrong. Kerf only takes what can be cut: one closed part, no cutouts over the edge or over each other.

### Free contours

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/draw-contour-dark.png"><img alt="A horse as a free contour, one of its corners selected" src="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/draw-contour-light.png"></picture>

For shapes nobody would describe by lengths and angles. A free contour is held by its corners alone: moving one changes the outline around it and nothing else, and no size is ever open.

- **Draw one:** the tool **Contour**, corner by corner. The first corner closes it.
- **From a sketch:** select a closed outline and tap **Turn into free contour**. The outline stays as it is; its sizes and constraints go.
- **Change a corner:** drag it, or tap it and type its radius and place.
- **Soft corner:** as round as there is room, also after moving it. **Round corners softly** does this for the whole contour. Tips between round corners stay sharp; width and height stay.
- **Add a corner:** tap the outline between two corners, then **Add corner here**.
- **Overall size:** type the width or the height, and the contour grows or shrinks as a whole. Holes in it stay as they are.
- **Holes in it** are placed by their middle, from the left and the bottom of the contour.

If a contour crosses itself or a hole, Kerf says so and does not put it on the sheet.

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

## File: DXF or SVG

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/draw-file-dark.png"><img alt="A drawing with twelve parts, ten of them ticked" src="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/draw-file-light.png"></picture>

Closed outlines become parts, outlines inside them become holes. With several parts in one file, tick the ones you want. They are numbered row by row from the bottom left.

### DXF

Kerf reads lines, circles, arcs, polylines with arcs, splines and ellipses. The unit comes from the file (`$INSUNITS`); without one, the numbers count as mm. Gaps up to 0.1 mm are closed. Open contours and things Kerf does not read (text, dimensions) are listed.

From Onshape, export the face as DXF.

### SVG

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/draw-size-dark.png"><img alt="Kerf asks which of two sizes is right" src="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/draw-size-light.png"></picture>

**Size.** If the file states a size in mm, cm, inches or points, Kerf takes it. Many SVG files do not. Then Kerf asks **Which size is right?** and offers both readings: 96 pixels per inch, as in a browser, or the numbers in the file as mm. For another size, tap **Width** or **Height** of the whole drawing and the other one follows.

**What gets cut.** The outlines of the shapes, not the width of their lines:

| In the file | In Kerf |
|---|---|
| Shape inside another one | a hole, whatever its color |
| Filled shapes that overlap or share an edge | one part |
| Plain lines that cross | the smaller shape is left out, with a note |
| Text, pictures, hidden elements | not cut, a note names them |

To cut text from an SVG, turn it into paths in your drawing program first, or write it in Kerf under [Text](#text).

## Library

Save parts under a name and put them on a sheet later, with a quantity. Parts from templates, sketches and text can still be edited; for a part from a DXF or SVG file, open the file again.
