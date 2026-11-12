# Auto PA before every print

PIRO-EDGE can measure pressure advance at the start of every print, at the flow the slicer will use for the
outer wall, and set the result as Klipper's PA. Nothing to copy. With [dual_pa](https://github.com/VcikeyTheCoder/dual_pa) installed it sets a push
and a pull value (`SET_DUAL_PA`), both from the same run.

- It runs only when **pressure advance is off** in the OrcaSlicer filament profile. With PA on, Orca sets its
  own value and the test is skipped.
- It runs at the **wall temperature** (Orca's *Other layers* nozzle temperature), not the first layer one.
- A result of the same filament, temperature and wall flow from the last hour is **reused** instead of
  testing again.
- A poor result, an error or a cancel sets **0.02** and the print goes on. The print is never stopped by it.

## Setup

`install.sh` copies `pa_auto.cfg` to your config folder and adds `[include pa_auto.cfg]` to `printer.cfg`.
Then two lines.

**1. OrcaSlicer**, Printer settings → Machine G-code → Machine start G-code. Add five values to `print_start`
(one line):

```
print_start EXTRUDER=[first_layer_temperature] BED=[first_layer_bed_temperature] CHAMBER=[chamber_temperature] PRINT_TEMP={nozzle_temperature[initial_extruder]} PA_ON={if enable_pressure_advance[initial_extruder]}1{else}0{endif} WALL_FLOW={outer_wall_volumetric_speed} FILAMENT="{filament_settings_id[initial_extruder]}" OUTER_ACCEL={outer_wall_acceleration[initial_extruder]}
```

| Value | From Orca |
|---|---|
| `PRINT_TEMP` | Filament → Nozzle temperature → Other layers |
| `PA_ON` | Filament → Pressure advance → Enable pressure advance |
| `WALL_FLOW` | Outer wall speed × outer wall line width × layer height, capped at the filament's max volumetric speed (mm³/s) |
| `FILAMENT` | Filament profile name |
| `OUTER_ACCEL` | Outer wall acceleration: the test runs at it (both methods) |

**2. PRINT_START**, one line after the bed mesh:

```
    BED_MESH_CALIBRATE ADAPTIVE=1

    PA_AUTO {rawparams}
```

`{rawparams}` passes on everything the slicer sent to `print_start`. `PA_AUTO` uses what it needs.

**3. Filament profile**: untick *Enable pressure advance* for the filaments that should be measured.

Set `max_filament` in `pa_loadcell.cfg` to 1000: at high wall flows a test can need more than the default 550 mm.

## The macros

`pa_auto.cfg` holds four macros. Each one also works on its own from the console.

| Macro | Job |
|---|---|
| `PA_AUTO` | Called by PRINT_START. Runs the three below in order and handles the temperatures |
| `PA_AUTO_POSITION` | Moves to the PA location |
| `PA_AUTO_RUN` | Runs the test at `WALL_FLOW` and sets the result |
| `PA_AUTO_FLICK` | Retract and flick (`flick: 1`), and optionally push the purge off the bed |

`PA_AUTO` in order:

| Step | |
|---|---|
| 1 | `PA_AUTO_POSITION`: X max, Y 220, Z 15 (Z first when going up, last when going down) |
| 2 | Heat to `PRINT_TEMP`, wait, settle 10 s |
| 3 | `PA_ON=0`: `PA_AUTO_RUN`. `PA_ON=1`: skipped, the slicer sets PA |
| 4 | Heat or cool to the first layer temperature, only when it differs |
| 5 | `PA_AUTO_FLICK` |

Then PRINT_START goes on (heat for print, purge line).

### PA_AUTO_RUN: the two methods

| `method` | During the test |
|---|---|
| `push` (default) | The nozzle stays still. The extruder does exactly what Klipper's own PA does on a `line_length` line at the slicer's outer wall acceleration (capped at `max_accel`) |
| `klipper` | Klipper's own PA on a back-and-forth line that **starts at the PA location** and runs `line_length` along `line_axis` in `line_dir`, at the same acceleration |

With `klipper` the nozzle travels the whole line while extruding: point `line_dir` so the line stays over the
bucket. The filament per mm follows from the length (30 mm: 0.30 mm² line, 40 / 6 mm/s at 12 / 1.8 mm³/s).
A line too short for `max_extrude_cross_section` fails with the shortest length that works, and `fail_pa` is set.

### PA_AUTO_FLICK: push-off

For printers without a purge bucket, `push: 1` sweeps the purge off after the flick, at the flick speed and
acceleration:

1. move `push_back` mm against `push_dir`
2. lower to `push_z`
3. move `push_forward` mm in `push_dir` (by default the same distance, back to where it started)
4. raise back to the PA height

All targets are kept inside the axis limits.

## Variables

At the top of each macro in `pa_auto.cfg`. After editing, `FIRMWARE_RESTART`.

When an update brings a new `pa_auto.cfg`, `install.sh` writes the new file and carries over every `variable_`
value you set (position, flick, push, ...). Your own extra variables and macros in the file are kept too. Old
defaults move to the new ones: `mode "fall"` (or `"area"` with its old comment) becomes `"edge"`. The old file is
kept as `pa_auto.cfg.bak-<date>`. Changes you made to the `gcode:` parts are not carried over: copy them from the
backup. The file has a version line (`# pa_auto version: 2`); the same version is never touched.

| Macro | Variable | Default | |
|---|---|---|---|
| `PA_AUTO` | `settle_time` | 10 | s at print temperature before the test |
| `PA_AUTO_POSITION` | `pos_x` | -1 | mm, -1 = X max |
| | `pos_y` | 220 | mm |
| | `pos_z` | 15 | mm |
| | `travel_speed` | 200 | mm/s |
| `PA_AUTO_RUN` | `method` | push | `push` or `klipper` |
| | `mode` | edge | `edge`, `fall` or `area` |
| | `dual` | 1 | 1 = push and pull (`SET_DUAL_PA`, needs [dual_pa](https://github.com/VcikeyTheCoder/dual_pa)), 0 = one PA |
| | `reuse_hours` | 1 | reuse a matching result this recent, 0 = always test |
| | `fail_pa` | 0.02 | set on a poor result, an error or a cancel |
| | `line_axis` | Y | klipper method: X or Y |
| | `line_dir` | 1 | klipper method: 1 = towards +, -1 = towards − |
| | `line_length` | 30 | mm, sets the filament per mm (both methods) |
| | `use_slicer_accel` | 1 | 1 = `OUTER_ACCEL`, 0 = `test_accel` from `pa_loadcell.cfg` (both methods) |
| `PA_AUTO_FLICK` | `flick` | 1 | 1 = retract and flick, 0 = off (the push still runs with `push: 1`) |
| | `retract` | 5 | mm |
| | `retract_speed` | 30 | mm/s |
| | `flick_count` | 6 | back-and-forth strokes |
| | `flick_near`, `flick_far` | 3, 10 | mm in from X max |
| | `flick_speed` | 350 | mm/s, also the push |
| | `flick_accel` | 10000 | mm/s², restored after |
| | `push` | 0 | 1 = push the purge off |
| | `push_axis` | X | X or Y |
| | `push_dir` | 1 | 1 = push towards +, -1 = towards − |
| | `push_back` | 20 | mm moved against `push_dir` first |
| | `push_forward` | 20 | mm pushed in `push_dir` |
| | `push_z` | 5 | mm, nozzle height for the push |

## Trying it without a print

Home, then:

```
PA_AUTO_POSITION
M109 S230
PA_AUTO_RUN WALL_FLOW=12 FILAMENT="test"
PA_AUTO_FLICK
```

## Console

```
PIRO-EDGE: pull 0.0493, push 0.0578 applied (good, +- 0.0007)
PIRO-EDGE: pull 0.0493, push 0.0578 reused from Run 117 (Bambu ASA-CF, 280 °C, 12.0 mm³/s, 22 min ago)
PIRO-EDGE: PA 0.0742 applied (good, +- 0.0008)
PIRO-EDGE: push = pull (Overshoot at the lowest PA)
PIRO-EDGE: PA 0.0493 (push 0.0578 not set: [dual_pa] is not installed) applied (good, +- 0.0007)
PIRO-EDGE: test failed (No dip up to PA 0.2), PA 0.0200 applied
PIRO-EDGE: test cancelled, PA 0.0200 applied
```

## Reuse

The **last** auto run is reused when all of these hold:

| | |
|---|---|
| Age | within `reuse_hours` of the test |
| Filament name | the same (case and spacing ignored); an empty name is never reused |
| Target temperature | within ±2 °C |
| Wall flow | within ±5 % |
| Method, mode and smooth time | the same |
| Push value | set again with `SET_DUAL_PA` when `dual: 1` and it was set the first time |
| Result | applied (good or fair), not a fallback |

Any other auto run in between (another filament, a fallback) ends the chain: the next print tests again.

## History

Auto runs carry an **Auto** tag: *applied* (with *reused n×*) or *fallback 0.02*. The run shows the wall
flow, target temperature and filament it ran with.

![Auto runs in History](images/ui-auto-history.png)

A test that cannot start (too cold, filament limit) leaves no run, only the console line.

## Command options

The same options work by hand, see [Commands](Commands#auto-pa-options):

```
PA_LOADCELL_TEST RESTRICT=0 APPLY=1 FAST_FLOW=14.7 FILAMENT="Fibreel red PLA" REUSE_HOURS=1 FAIL_PA=0.02
```
