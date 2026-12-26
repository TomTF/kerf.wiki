What to write under [Describe the part](Draw#describe-the-part), and what comes of it. AI support has to be [switched on](Settings#ai-support) first.

> [!NOTE]
> The pictures show Kerf with prepared answers. A model answers differently each time, free shapes most of all. That is why every proposal is checked by you before it becomes a sketch.

## A flange: what the model decided itself

> Flange 350, bore 100, 8 holes for M24 on bolt circle 240, leave out the hole at the upper right

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/ai-flange-dark.png"><img alt="Proposal of a flange with three rows to check" src="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/ai-flange-light.png"></picture>

"For M24" is not a hole size. The model takes 26 mm, so the screw passes through, and says so. The same goes for 350 as the outside diameter and for the first hole at the top. Tick what is right, or tap the size and type another. Below stands what Kerf found in your text.

To change more, tap **Change something** and write it: "holes 28 instead of 26" or "no hole left out".

## A base plate: everything said

> Base plate 200 x 120, corners R10, a hole 60 in the middle, 4 slots 11 wide and 20 long, centres 25 from the edges

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/ai-plate-dark.png"><img alt="Proposal of a base plate with four slots, all sizes from the text" src="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/ai-plate-light.png"></picture>

Every size is in the text or follows from it, so there is nothing to tick. Still compare the drawing with what you want: whether the slots lie or stand, for example, was not said.

## A lug: a size is missing

> Lug 60 x 120, two holes for M10 on the centre line

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/ai-asks-dark.png"><img alt="Kerf asks how far the holes are from the short sides" src="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/ai-asks-light.png"></picture>

The place of the holes decides the part, so Kerf asks. Tap an answer or give another one.

## A horse: a shape without sizes

> A horse from the side, standing, 200 wide, with a hole to hang it up

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/ai-horse-dark.png"><img alt="Proposal of a horse as a free shape" src="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/ai-horse-light.png"></picture>

Nobody can check an animal size by size, so the outline is one row: look at the picture. It comes as a [free contour](Draw#free-contours). After **Apply**, drag the corners that are off, or make one sharp or soft.

- Say the view, the pose and one overall size.
- The model draws from memory and does not see its own drawing. Expect to correct it, or ask for one change at a time: "legs thicker", "tail shorter".
- Thin places burn away. Keep legs, ears and tails wider than the web you would leave between two holes.

## A photo of your sketch

Draw the part by hand with its sizes and add the photo. Words are only needed for what the sketch does not say, such as "holes for M8".

- Write the sizes large and clear, with a dark pen on white paper.
- Photograph from straight above, in good light, the whole sheet in the picture.
- Write a size at every edge that matters. What is missing, the model asks for or assumes.
- Compare the numbers under **Read from the photo** before you apply.

## More wordings

These are some of the 20 **sample parts** in Settings, with which you can test your model.

| Write | What it should give |
|---|---|
| Plate 200 x 100, 4 holes 9 mm in the corners, centres 15 from the edges | a hole pattern held from the edges |
| Lug 60 wide, 120 long over all, one end a half circle, a hole 25 at the centre of that round | a round end, the hole on its centre |
| L shape, legs 100 and 80, both 30 wide | one outline with six corners |
| Triangular gusset, right angle, 150 x 100 | a triangle |
| Plate 300 x 200 with corners R20 and a cutout 150 x 80 in the middle | rounded corners, a rectangular cutout |
| Strip 400 x 40, 9 holes 6 mm at 45 spacing, centred both ways | a row you can change as a pattern |
| Hexagon 50 across the flats with a hole 20 in the middle | six equal sides |
| Ring 20 cm outside, 12 cm inside | converted to mm |

## What helps

- **Say from where to where:** "centres 15 from the edges" instead of "15 from the edge".
- **Outside or inside, over all or not:** "120 long over all".
- **Threads:** "for M10" gives a hole the screw passes through. If the thread is to be cut into the part, say so.
- **Name the shape** you mean: flange, lug, gusset, ring, L shape.
- **One part** at a time. Quantity, material and thickness are set in Kerf, not in the text.

## What it cannot do

Bends, countersinks, engraving and welded parts: Kerf names them as not drawn. A bent part comes from a [3D model](Draw#bent-sheet-laid-flat). For lettering use [Text](Draw#text), and for a finished drawing [File](Draw#file-dxf-or-svg).
