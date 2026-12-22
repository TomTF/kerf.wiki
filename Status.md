Kerf has been tested against the built-in simulator, with the real FluidNC firmware on the PC, and on the Corgi controller without mechanics attached (connection, status, commands, read only). **Nothing has been cut on a fully built machine yet.** The cut table holds Hypertherm's values from the cut charts; none of them has been checked with a test cut on this machine.

Checked only on the PC, still open on the real controller:

- upload to the SD card and `$SD/Delete` on real FluidNC,
- the height after probing and the switch travel of the floating head: right in the firmware on the PC, not yet measured on a machine,
- the Wi-Fi part of the THC firmware has so far only run in a test on the PC, not yet on the ESP32,
- machine profiles for other machines: tried in the simulator only,
- the laser crosshair: module, mount and offset check (test hole) are not tried on the machine yet.

Known, not solved yet (found with the FluidNC firmware on the PC):

- **Slow feed rates run too fast.** At 13.333 steps/mm X and Y never go slower than about 172 mm/min. With the Powermax45 values this affects mild and stainless steel from 20 mm, and small holes in stainless steel from 16 mm. Finer motor steps help: the limit is about 2290 divided by the steps per mm (tried only in the firmware on the PC).
- **Small circles run too slow.** A 14 mm hole at F3500 reaches about half its feed rate. Finer motor steps help here too.
- **Starts from a start hole or the edge:** after probing, the torch moves up and sideways at once, and the tip drags a few millimetres over the sheet.

Not in yet:

- Onshape integration (until then DXF export from Onshape),
- SVG import,
- moving the lead-in start point by finger,
- saving and reusing remnant sheets,
- in the sketch: snapping to line midpoints and mirroring,
- library as a file in the data folder (today in the UI's storage),
- light theme, Linux and Android tablet.
