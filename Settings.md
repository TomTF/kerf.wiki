**Settings** is at the foot of the rail, connected or not. On the left are the topics with what is set now.

<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/settings-dark.png"><img alt="Settings with the three choices for the appearance" src="https://raw.githubusercontent.com/wiki/TomTF/kerf/images/settings-light.png"></picture>

| Topic | What you set |
|---|---|
| **Connection** | simulator or controller, its address, **Search network**. Connecting never moves the machine and sends no unlock, reset or feed hold |
| **Machine profile** | which machine Kerf works for; new, copy, save or load as a file |
| **Plasma source** | plasma cutter with cartridges or nozzles, arc OK, marking with plasma |
| **Axes** | travel, speed, acceleration, jog speeds; by hand or from FluidNC's `config.yaml` |
| **THC** | whether there is one, its address and output. It connects together with the machine |
| **Laser crosshair** | whether there is one, the offset to the torch, **Check offset** |
| **Appearance** | dark, light, or as the system |
| **Language** | Deutsch or English |

Everything from machine profile to laser crosshair belongs to the machine in use, see [Machine profile](Machine-profile). While connected, most of it is locked.

## Appearance

**Dark** is for a dark workshop, **Light** for daylight. **As the system** follows Windows. Kerf starts dark until you choose. It changes at once, also while a job runs.

In both, a colour means the same: blue is what to do next, orange the torch, green ready, yellow something to look at, red a fault or Stop, violet the simulator, magenta the laser.
