<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/running-dark.png"><img alt="A running job: contour 9 of 27, voltage and feed below" src="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/running-light.png"></picture>

The view shows the current contour, the time left, the cut voltage with the THC's correction, and the feed, which you can change in steps of 10 %. **Pause** and **Stop** are always at the bottom right.

## Pause

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/pause-dark.png"><img alt="Paused: torch off, axes stopped" src="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/pause-light.png"></picture>

Kerf says what the machine does, read from the THC. It turns amber if the torch is still enabled and red while there is an arc. Do not move the sheet.

**Resume** goes on where the machine stopped. If the arc went out, choose **Stop** instead and resume from the contour.

## After a stop

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/interrupted-dark.png"><img alt="Stopped at contour 7: resume from there or pick another contour" src="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/interrupted-light.png"></picture>

After Stop, an alarm or a lost connection, Kerf keeps the job, the corner and the sheet angle, even after a restart of the app. The zero stays locked until you resume or end the job.

1. Home or unlock, if Kerf asks for it.
2. **Resume from contour n**, or **Pick another contour**.
3. The torch first goes **all the way up**, then round the parts already cut to the next contour. If there is no room to go round, it goes straight, but at the top. There it probes and pierces again.

The numbers are those of the whole job, also when you resume a second time. For a job on the SD card, Kerf starts one contour earlier when in doubt. Programs with `G91` cannot be resumed.

**End job …** is the only other way out. It frees the corner.

## Done

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/done-dark.png"><img alt="Done: what next, and how was the cut?" src="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/done-light.png"></picture>

- **Next sheet, same stop:** a new sheet against the same stop, corner and preview stay.
- **More parts from this sheet:** locks what was cut, see [Cut](Cut#more-parts-from-the-same-sheet).
- **How was the cut?** leads to a suggestion for better values.
- If you ran slower than 100 %, you can keep that feed for the material. For hole patterns there is **Next part**.

## When something goes wrong

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/alarm-dark.png"><img alt="An alarm: what happened, and what to do next" src="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/alarm-light.png"></picture>

| What | What happens |
|---|---|
| **Stop** | Kerf sends a reset. The controller halts and switches the torch off, as on every alarm (`off_on_alarm: true`) |
| **Pause** | feed hold; **Resume** is cycle start |
| **An error in the job** | the job ends with a reset, not a feed hold, so the torch does not keep burning |
| **Connection lost** | Kerf tries again after 1, 2, 4, 8 and 15 s and picks up a running SD job |
| **Reloading the window** | blocked in the app, so a running job does not drop out of sight |

> [!CAUTION]
> Pause and Stop depend on Wi-Fi. The machine needs an E-stop that works without software.

![Connection lost while the THC still reports an arc](https://raw.githubusercontent.com/TomTF/kerf/main/docs/screenshots/connection-lost-arc.png)

If the THC reports an arc while the machine cannot be reached for 5 s, every view shows this red bar. Gaps of 3–5 s are only yellow; they happen on Wi-Fi while cutting.

## How the job gets to the controller

With a readable SD card, Kerf uploads the job, checks its size and starts it there. A Wi-Fi dropout then does not stop the cut. Without a card, Kerf sends line by line, and the job ends if the connection drops.

If you disconnect during a job from the card, Kerf asks whether it should stop or keep running. It only says "stopped" if the reset really went out.
