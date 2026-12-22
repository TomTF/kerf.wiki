Lay the parts out on the sheet, choose the material, and hand the job to the machine.

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/cut-dark.png"><img alt="The Cut view with numbers" src="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/cut-light.png"></picture>

| | |
|---|---|
| **1** | Sheet size. **New sheet …** starts a new one |
| **2** | **Arrange** places the parts, **Paths** shows lead-ins and rapids |
| **3** | Material, thickness and cut values |
| **4** | The parts and how many of each |
| **5** | Lead-ins, holes and rapids |
| **6** | Contours, cut length and time |
| **7** | Checks the sheet and sends the job to [Machine](Machine) |

## Sheet

- Drag and rotate parts by hand, or tap **Arrange**: rows with spacing and margin. It is simple row packing, not nesting of free shapes.
- A sheet can also be a **free shape** that you measured at the machine, see [Machine](Machine#an-irregular-sheet). Arrange then keeps the parts inside it, with a 10 mm margin.
- If parts are too close together, there is no job, and Kerf says why.

### More parts from the same sheet

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/cut-locked-dark.png"><img alt="A used sheet: cut areas are hatched, two new plates lie beside them" src="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/cut-locked-light.png"></picture>

After a job, **More parts from this sheet** keeps sheet, corner and angle. What was cut is hatched and locked, with a safety distance. Tap an area to free it. **Same parts again** puts the same parts beside the cut ones.

## Material and cut values

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/cut-material-dark.png"><img alt="Material and thickness with the values from the cut chart" src="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/cut-material-light.png"></picture>

For the Powermax45, 65, 85 and 105 SYNC the values come from Hypertherm's cut charts (810500MU rev. 4, air, best-quality speed), for mild steel, stainless steel and aluminium, and for thin steel up to 4 mm also with the **FineCut** cartridge. Hypertherm calls them a starting point, so a test cut decides. For other plasma cutters Kerf estimates the values and says so, see [Machine profile](Machine-profile#plasma-source).

**Add cut values** adds a row of your own.

### When the cut does not look right

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/cut-data-dark.png"><img alt="The cut data page: every value with what it does, and four pictures of a bad edge" src="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/cut-data-light.png"></picture>

This page lists every value with what it does. Tap the picture that looks like your edge, and Kerf suggests one change, for example 10 % more feed. **Apply** saves it for the material, and you can undo it. The same question comes after every job.

## Thick sheets

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/cut-thick-dark.png"><img alt="20 mm steel: outlines start at the sheet edge, holes have start holes to drill" src="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/cut-thick-light.png"></picture>

Some sheets are too thick to pierce. With the Powermax45 SYNC these are mild steel 16–25 mm, stainless steel 16–20 mm and aluminium 12–16 mm. Kerf then uses an **edge start**:

- Every outline gets a straight lead-in from the sheet edge. The torch fires over the edge and waits there.
- Holes start in a hole you drill first (⌀ 8 mm, B1, B2 … in the picture), or they are left out with **Outline only**. The machine can [mark the drill points](Machine#marking-drill-points).

## How Kerf plans the paths

- **Kerf:** the path runs half the kerf width outside the part. Arcs stay arcs. Outer contours run clockwise, holes counterclockwise.
- **Lead-ins** are quarter arcs on the scrap side, at outer corners or on edges, never at inner corners. They keep clear of neighbouring parts.
- **Start point:** where possible, an outline does not start above a neighbour that is already cut free.
- **Small holes** (under 2.5 × the sheet thickness) start in the centre, run slower and without THC, and run a little past the start.
- **Order:** holes before their outline, parts inside others first, then short ways.
- **Rapids go round cut parts,** because a part that is free can tip up. Where there is no room, the rapid stays straight and the check says so.
- **Thin webs:** a web between hole and edge needs at least 5 mm, or the sheet thickness if that is more. A thinner one holds the job. If a web is narrower than the kerf and would burn away, Kerf warns.
