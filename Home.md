Draw a part, lay it out on the sheet, cut it. Kerf is CAD, CAM and control panel in one app, for a CNC plasma table with FluidNC.

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/cut-plain-dark.png"><img alt="Cut: eight parts on the sheet, with pierce points and cut order" src="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/cut-plain-light.png"></picture>

**[Try it in the browser](https://tomtf.github.io/kerf/)** without a machine · **[Download for Windows](https://github.com/TomTF/kerf/releases)** (early test version)

> [!WARNING]
> Nothing has been cut with Kerf on a real machine yet. See [Status](Status) and [Safety](Safety).

## From the drawing to the cut

| 1 · [Draw](Draw) | 2 · [Cut](Cut) |
|---|---|
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/draw-pattern-dark.png"><img alt="Sketch of a flange with a bolt circle" src="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/draw-pattern-light.png" width="400"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/cut-material-dark.png"><img alt="Choosing material and thickness" src="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/cut-material-light.png" width="400"></picture> |
| Templates, sketch, text, a drawing or a 3D model | Lay out the sheet, choose the material |
| **3 · [Machine](Machine)** | **4 · [Running a job](Running-a-job)** |
| <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/machine-ready-dark.png"><img alt="The set-up list with all four steps done" src="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/machine-ready-light.png" width="400"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/running-dark.png"><img alt="A job at contour 9 of 27" src="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/running-light.png" width="400"></picture> |
| Preview the job, then set up in four steps | Cut, pause, resume after a stop |

## All pages

| Using Kerf | |
|---|---|
| [Draw](Draw) | templates, sketch, free contours, describing a part in words, patterns, text, DXF and SVG, 3D models, Onshape, bent sheet laid flat, library |
| [AI examples](AI-examples) | what to write to describe a part, and what comes of it |
| [Cut](Cut) | sheet, cut values, lead-ins, order |
| [Machine](Machine) | preview, set-up, jogging, laser crosshair |
| [Running a job](Running-a-job) | display, pause, resume, faults |
| [Settings](Settings) | connection, equipment, probing, appearance, language, Onshape, AI support |
| [Machine profile](Machine-profile) | Kerf on your own machine |

| Background | |
|---|---|
| [G-code](G-code) | what Kerf writes and how it is tested |
| [Hardware](Hardware) | the machine Kerf was built for, FluidNC config, THC |
| [Simulator and web demo](Simulator-and-web-demo) | trying Kerf without a machine |
| [Development](Development) | building, checks, folders |
| [Status](Status) | what is tested, what is missing |
| [Safety](Safety) | read this before you cut |

The pictures follow your GitHub theme: Kerf has a light and a dark one too.
