Kerf has been tested against the built-in simulator, with the real FluidNC firmware on the PC, and on the Corgi controller without mechanics attached (connection, status, commands, read only). **Nothing has been cut on a fully built machine yet.** The cut table holds Hypertherm's values from the cut charts; none of them has been checked with a test cut on this machine.

## Still open on the real controller

Checked only on the PC so far:

- upload to the SD card and `$SD/Delete` on real FluidNC,
- the height after probing and the switch travel of the floating head: right in the firmware on the PC, not yet measured on a machine,
- the Wi-Fi part of the THC firmware has so far only run in a test on the PC, not yet on the ESP32,
- machine profiles for other machines: tried in the simulator only,
- ohmic sensing: tried in the simulator only,
- the laser crosshair: module, mount and offset check (test hole) are not tried on the machine yet.

3D models: a STEP file and Part Studios from a real Onshape account open. The other STEP files tried were generated; none written by Fusion or SolidWorks was tried yet. Flat patterns were compared with calculated ones, **no part has been bent yet**. Before you rely on one, bend the [test strip](Draw#k-factor-and-test-strip).

The page for the phone has been tried by hand with a real phone. How different phones behave, and the page on the home screen, has not been compared.

Dictation has been tried by hand with spoken words, in Kerf and on a phone.

The AI support is tested against a stand-in server and has been tried by hand with a real provider. How well the different models draw has not been compared, and how well they read a photo of a hand sketch has not been tested yet.

## Known, not solved yet

Found with the FluidNC firmware on the PC:

- **Slow feed rates run too fast.** At 13.333 steps/mm X and Y never go slower than about 172 mm/min. With the Powermax45 values this affects mild and stainless steel from 20 mm, and small holes in stainless steel from 16 mm. Finer motor steps help: the limit is about 2290 divided by the steps per mm (tried only in the firmware on the PC).
- **Small circles run too slow.** A 14 mm hole at F3500 reaches about half its feed rate. Finer motor steps help here too, and so do two settings in FluidNC: with `arc_tolerance_mm: 0.01` and `junction_deviation_mm: 0.02` the same hole ran at 3100 instead of 1735 mm/min, just as accurate. Tried only in the firmware on the PC; the template keeps its values until it is tried on the machine.

## Not in yet

- Onshape assemblies, and company addresses (`name.onshape.com`),
- laying flat closed tubes, rolled cones and sheet with edges rounded on both sides,
- the order of the bends,
- moving the lead-in start point by finger,
- saving and reusing remnant sheets,
- in the sketch: snapping to line midpoints and mirroring,
- library as a file in the data folder (today in the UI's storage),
- Linux and Android tablet.
