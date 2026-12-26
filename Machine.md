Check the job in the preview, then set the machine up in four steps and start.

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/machine-dark.png"><img alt="The Machine view with numbers" src="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/machine-light.png"></picture>

| | |
|---|---|
| **1** | Set-up list. The next step is open, done steps fold into one line |
| **2** | **Start**, green when all is done. Until then it names what is open and leads there |
| **3** | The sheet with the job and the torch |
| **4** | Position, work or machine, and **Zero one axis** |
| **5** | Jog pad |
| **6** | THC, inputs and console |
| **7** | Connection and state |
| **8** | **Pause** and **Stop**, in every view |

## Preview

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/preview-play-dark.gif"><img alt="A whole job played back in the preview" src="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/preview-play-light.gif"></picture>

Play back the finished G-code before you cut, jobs from Kerf as well as files from Fusion. You see torch, rapids, pierce points, height and THC, at up to 50× speed. Kerf checks:

- all paths within travel, and Z zero plausible (Z only once the surface is probed),
- probed before every pierce, THC off before the torch, torch off at the end,
- inner contours before outer ones (hint),
- no rapid over parts already cut (hint).

An error blocks the start and leads to where you can fix it.

## The four steps

1. **Home machine.** After an alarm there is also **Unlock only**.
2. **Job** from Cut or from a G-code file.
3. **Sheet.** Jog to the front left corner and tap **Corner here**, then probe the surface. Optional: **Align** takes two points on the sheet edge and turns the job to match. **Trace outline** drives round the job at safe height, torch off.
4. **Cut voltage** (only with a THC): one tap sends the job's voltage to the THC.

**Start** asks once more and names anything unusual, for example a voltage that differs or a job that was already cut at the same zero.

A zero only counts if it was set after homing and before the last run. Older ones show as "old controller zero – set again". Every zero can be undone without moving.

### An irregular sheet

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/free-shape-dark.png"><img alt="A sheet with six corners, measured at the machine" src="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/free-shape-light.png"></picture>

Choose **Free shape** and jog the laser crosshair to each corner (without one, the torch tip). Tap **Point n here**, then **Close shape**. **Use this shape** puts the zero on its lower left corner, and Cut places the parts inside.

### Holes in a part on the table

The step is called **Part** here. Put the laser crosshair on the reference, tap **Reference here** and trace the holes with the laser before you cut.

### Marking drill points

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/drills-dark.png"><img alt="Drill points B1 to B6 on the sheet" src="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/drills-light.png"></picture>

For [thick sheets](Cut#thick-sheets) the machine can show where to drill:

- **Laser crosshair:** goes slowly from point to point with the head all the way up, and you centre-punch each one.
- **Plasma:** one dot per hole with the FineCut cartridge at 9 A. Start then asks for the standard cartridge again. The dwell of 0.3 s is a first guess, so try it on scrap.

Points for [bending](Draw#bent-sheet-laid-flat) are set the same way, with **Mark bend points**. Do it before you cut. If some are missing, the question at the start says so.

## Jogging

Tap for one step (0.1, 1, 10 or 100 mm), hold to keep moving. A held key goes to the end of travel at most, so a lost release does not run past it.

## Laser crosshair offset

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/laser-check-dark.png"><img alt="The offset check: the hole lay 0.8 mm beside the expected place" src="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/laser-check-light.png"></picture>

The crosshair sits beside the torch, and Kerf has to know how far. **Check offset** cuts a small hole on a free spot. You move the crosshair onto its centre, and Kerf stores the difference with the sheet thickness.

## THC, inputs and console

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/console-dark.png"><img alt="The console explains a command before you send it" src="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/console-light.png"></picture>

- **THC:** voltage, state, correction, faults. Target voltage and delay can be changed while no job runs.
- **Inputs:** limit switches, float switch with a test, feed hold button.
- **Console:** `$` commands and G-code, with history, a list of commands and an explanation of each line. `M3` (torch on) is left out of the list on purpose. While a job runs, the console only shows messages.
