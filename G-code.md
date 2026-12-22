Kerf's sequence follows the Fusion 360 plasma post V1.0.49, which the controller and the THC are set up for, with one difference: after probing, Kerf goes back to where the switch closed. Per contour:

```
G0 X.. Y..          to the pierce point
G0 Z6               probe start
G38.2 Z.. F..       probe the sheet (floating head)
G53 G0 Z#5063       back to where the switch closed
G10 L20 P1 Z-1.5    Z0 = sheet surface (switch travel subtracted)
G0 X.. Y.. Z..      pierce height, X/Y set again
M3 S1000            torch on (FluidNC waits for arc OK)
G4 P..              pierce
G1 Z.. F..          down to cut height
...                 lead-in
M62 P0              THC on
G1/G2/G3 ...        contour
M63 P0              THC off, hold height
...                 lead-out
M5                  torch off
G0 Z15              safe height
```

- `M62`/`M63` are only written when the machine profile has a THC, with the output number from the profile.
- Without arc OK `M3` does not wait. The pierce time then has to include the time to ignite.
- Kerf probes before **every** pierce. The probe only searches to just below the sheet, so the target stays within Z travel.
- **Back to the contact:** after the switch closes, FluidNC runs on for a moment, 2.3 mm at F1000 and about 0.6 mm at F300. `G10 L20` takes the place where the torch stands, so without the way back it would pierce and cut that much too low. `#5063` is the machine height FluidNC noted when the switch closed. "Probe Z", added probes and the drill marks do the same. Kerf up to 0.1.0-alpha.2 did not: write such programs again.
- **Starts from a start hole or the edge** (sheet too thick to pierce): the probe is beside the start, so the torch goes straight up to the probe start height first, then over to the start, then down to cut height. Kerf up to 0.1.0-alpha.3 went up and sideways at once and dragged the tip over the sheet: write such programs again.
- After probing, X and Y are set again: FluidNC snaps the position to the step grid there, and the next arc would otherwise be rejected with `error:33`.
- Arcs are written as G2/G3 with I/J. Nearly straight or tiny arcs become lines, because they would fail the FluidNC arc check (32-bit floating point).
- The header is readable: material, thickness, current, torch, kerf, cut values, probing, lead-in, where the work zero is, number of pierces, cut length and time. Each contour has a comment such as `(Contour 3/27 - Flange DN80: round hole 2, D14)`. The comments follow the UI language: the same program made in German says `(Kontur 3/27 - Flansch DN80: Bohrung 2, D14)`.
- **ASCII only.** FluidNC reads every byte from 0x80 up as a realtime command, even inside a comment. Umlauts are spelled out (`Zuendhoehe`), control characters removed.
- The **time estimate** treats every move as a trapezoid with the accelerations and rapid rates from the machine profile and the corner speed from junction deviation, plus the pierce delays. The G-code header and the display use the same calculation. It leaves out FluidNC's run-on after probing and its slower small circles, so a job with many small holes takes up to 17 % longer than shown.
- G-code from Fusion (plasma post) can be opened, checked and cut the same way. A file that pierces without probing gets **Add probing**, which puts Kerf's probe sequence in front of each pierce. A file with probes of its own stays as it is, so without the line `G53 G0 Z#5063` its torch ends up too low; add it in the post, between `G38.2` and `G10 L20`. A file that does not fit on the measured sheet gets **Find a place** (turned by 0/90/180/270° and shifted, shown dashed first).

How this is tested:

- **G-code audit** (`crates/kerf-cam/tests/gcode_audit.rs`): a separate parser rebuilds every cut from the program text and compares it with the drawing: offset by half the kerf, direction, lead-ins only in scrap, distance between pierce points, holes before their contour, arc radii checked the way FluidNC checks them, and only words that FluidNC v4 knows. A run with random parts (fuzzing) found edge cases; the smallest of them are kept there as fixed tests.
- **Through the simulator** (`crates/kerf-sim/tests/kerf_cam_programs.rs`): Kerf's programs run line by line through the simulated controller, with arc check and with soft limits. Every line must be accepted; at the end the machine is idle and the torch is off.
- **On the real firmware** (`npm run test:fluidnc`, `crates/kerf-cam/tests/fluidnc_firmware.rs`): FluidNC 4.0.3 is built for the PC and runs Kerf's programs; only the table around it is simulated. Checked are the way of the torch, pierce and cut height, pierce delay, THC on and off, soft limits and the run time. This test found the run-on after probing. What it found and is not solved yet is under [Status](Status).
- **What the UI writes itself, on the real firmware** (`ui/src/lib/job/firmware.test.ts`, same command): "Probe Z" and the probe test, jogging, zeroing and its undo, moves to a point, the outline, drill marks, the test hole for the laser; and jobs with probes put in, turned, or resumed after a stop. The controller is left in inches and relative before each run, so no line may rely on the modes it finds.
- The planner checks the kerf offset itself. If it does not work out, the part is not cut, and the app warns.
