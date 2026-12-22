![PIRO-EDGE](images/theme-piro.png)

**PIRO-EDGE** finds pressure advance for Klipper with the load cell on the **PIRO-AIR** toolhead (HX717, 320 Hz).
The nozzle extrudes fast and slow pulses into the air. The load cell measures the force at every speed change, and
the plugin finds the PA where the force starts to dip after a slow-down (fall edge) and where it starts to overshoot
after a speed-up (rise edge). The result, **PIRO-EDGE balanced**, is halfway between them, with an uncertainty and a
grade.

Tested on printers with more than 200 runs across several filaments. The PIRO-EDGE examples in this wiki use
**Run 215, Fibreel PLA at 225 °C**, result **0.0530 ± 0.0004 (good)**.

## Pages

| Page | Contents |
|---|---|
| [Installation](Installation) | Install, update, uninstall, first setup |
| [Configuration](Configuration) | Every `[pa_loadcell]` option |
| [Commands](Commands) | `PA_LOADCELL_TEST`, `PA_LOADCELL_DIAG` |
| [Using the page](Using-the-page) | Live, PA test, History, Probe, Compare, Settings |
| [Reading a result](Reading-a-result) | What each number and graph on a result means |
| [Auto PA before every print](Auto-PA) | Measure and set PA at the slicer's outer wall flow when a print starts |
| [BTT Eddy](BTT-Eddy) | A BTT Eddy as the pressure sensor, sample rates |
| [PIRO-TAP probe](PIRO-TAP-probe) | The Eddy as a nozzle-contact Z probe: mesh, Z tilt, homing, ooze checks |
| [How PIRO-EDGE works](How-PIRO-EDGE-works) | The pulses, the measurement, the search and the maths, step by step |
| [Themes](Themes) | Built-in themes and custom theme files |
| [Data and files](Data-and-files) | Run storage, export format, webhooks |
| [Troubleshooting](Troubleshooting) | Common messages and fixes |
| [Development](Development) | Tests and the offline page |

## At a glance

![Overview](images/fig-overview.png)

| | Run 215 |
|---|---|
| Filament | Fibreel PLA, 225 °C, 18.3 mm³/s |
| Fall edge (dip starts) | 0.0500 |
| Rise edge (overshoot starts) | 0.0561 |
| PIRO-EDGE balanced | **0.0530 ± 0.0004, good** |
| PIRO-FALL / PIRO-AREA, same data | 0.0548 / 0.058 |
