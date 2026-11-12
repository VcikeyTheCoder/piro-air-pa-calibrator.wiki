![PIRO-EDGE](images/theme-piro.png)

**PIRO-EDGE** finds pressure advance for Klipper with the load cell on the **PIRO-AIR** toolhead (HX717, 320 Hz).
The nozzle extrudes fast and slow pulses into the air. The load cell measures the force at every speed change, and
the plugin raises PA until the force dips after the slow-down. The result is the PA value where that dip begins,
with an uncertainty and a grade. With dual PA the same pulses also give the PA for the speed-up: a push and a pull
value for [dual_pa](https://github.com/VcikeyTheCoder/dual_pa) from one run.

Tested on printers with more than 200 runs across several filaments. All examples in this wiki use one of those
runs: **Run 7, Fibreel red PLA at 220 °C**, result **0.0878 ± 0.0007 (good)**.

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

| | Run 7 |
|---|---|
| Filament | Fibreel red PLA, 220 °C |
| PA values tested | 6 (0, 0.1, 0.0935, 0.0765, 0.078, 0.0885) |
| Time / filament | 1:05 / 159 mm |
| Edge (as tested) | 0.0884 |
| Klipper PA | **0.0878 ± 0.0007, good** |
