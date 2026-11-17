# PIRO-LC load cell homing

Z homing with Klipper's own `[load_cell_probe]`, a paper test for the real nozzle height, and nozzle growth
correction. Klipper does the probing (tare, trigger, pullback fit). PIRO-LC sets how `G28 Z` touches, where
Z=0 is, and the growth.

## Install

```
cd ~/piro-air-pa-calibrator && git pull && bash install.sh --lc
```

`--lc` adds it to whatever you already installed (`--pa --lc`, `--both --lc`). It copies `piro_lc.cfg` to your
config folder and adds `[include piro_lc.cfg]`, only if a `[load_cell_probe]` exists.

## Setup

```
[stepper_z]
endstop_pin: probe:z_virtual_endstop
homing_retract_dist: 2            # > 0, or touch 2 never runs
# no position_endstop

[load_cell_probe]
z_offset: 0
homing_first_speed: 10            # these four are the defaults
homing_second_speed: 2
homing_first_samples: 2
homing_second_samples: 2
```

Inside `[homing_override]` home Z with a plain `G28 Z`. Remove any `SET_KINEMATIC_POSITION` + `PROBE` homing
macros: `G28 Z` does it now.

All options: [`piro_lc.cfg`](https://github.com/VcikeyTheCoder/piro-air-pa-calibrator/blob/main/loadcell/piro_lc.cfg).

## How G28 Z works

1. Klipper's homing marks Z as homed and asks for touch 1.
2. Touch 1: 2 taps at 10 mm/s. Each tap: tare, go down until the trigger force, then Klipper's pullback fit.
3. Klipper retracts `homing_retract_dist` and asks for touch 2: 2 taps at 2 mm/s.
4. The taps of a touch must agree within `homing_samples_tolerance` (0.01 mm), else they are retried
   (`homing_samples_retries`, 5). The median goes back to Klipper, which sets Z and sends its homing events.
5. The nozzle temperature is saved as the latest homing temperature.

## Calibrate

```
PIRO_LC_CALIBRATE                                   home Z, then the paper test
PIRO_LC_CALIBRATE GROWTH=1 START=0 END=250 STEP=50  home Z, paper test, then nozzle growth
SAVE_CONFIG
```

Or on the page: **Probe** tab, **Calibrate**.

**Paper test.** Put the paper under the nozzle. Lower with TESTZ (or the -0.1 ... +0.1 buttons on the page)
until the paper just drags, then ACCEPT. The paper thickness is 0.08 mm; change it on the page or with
`PIRO_LC_PAPER_THICKNESS VALUE=0.1`, also during the test. Offset = paper touch Z - probed Z - paper. It is
`paper_offset` in `[load_cell_probe]`, kept apart from the growth offset, and added at every homing.
`SAVE_CONFIG` writes it (and `nozzle_growth`) into the SAVE_CONFIG block of `printer.cfg`. Don't also set
them in `[load_cell_probe]` in an included file: SAVE_CONFIG refuses options that are in both places.

**Nozzle growth.** At each temperature from START to END: heat, settle, touch 3 times. A straight line through
the results gives `nozzle_growth` (mm per °C). Keep the bed temperature fixed while it runs.

## PRINT_START

```
G28                                      saves the homing temperature
Z_TILT_ADJUST
G28 Z                                    saves it again, the latest counts
BED_MESH_CALIBRATE ADAPTIVE=1
NOZZLE_GROWTH_APPLY TEMP={target_extruder}
M109 S{target_extruder}
purge, print
```

`NOZZLE_GROWTH_APPLY`: offset = `nozzle_growth` × (TEMP - last homing temperature). It is set before the
nozzle heats, so it predicts the growth. A new Z homing clears it.

## Probe tests on the page

**Probe** tab, **Tests**: accuracy, homing repeat, bed mesh and Z tilt. Only these runs are recorded. The same
commands in a print or a macro are not.

| Plot | Shows |
|---|---|
| Drift | Z of every accuracy tap over time and against nozzle temperature |
| Repeatability | Spread of each test, and each tap of the newest test against its mean |
| Bed weak spots | Spread and peak force at every mesh point. High spread or low force: ooze or a soft bed area |

Files: `~/printer_data/prio_edge/loadcell/`.

## Test procedure

1. `FIRMWARE_RESTART`. No `!! piro_lc` warning in the console.
2. `G28`. The console shows no retries, and `PIRO_LC_STATUS` shows the homing temperature.
3. On the page: **Homing repeat** 5 times. Repeatability should be a few µm.
4. **Home Z + paper test**, ACCEPT, `SAVE_CONFIG`.
5. Home again, `G1 Z0.1`, check the paper drags the same.
6. **Accuracy** at 150 °C and again at print temperature: the Drift plot shows the growth.
7. A print: the console shows `piro_lc: nozzle growth offset ...` after the mesh.

## Safety

- Errors stop the command, never Klipper. A failed homing turns the motors off like any failed homing.
- A paper offset over `max_paper_offset` (1 mm) or a growth offset over `max_growth_offset` (0.3 mm) is refused.
- Klipper's own `force_safety_limit` still stops a touch on the MCU.
- Files are written on a worker thread, so a slow SD card never stalls Klipper.
