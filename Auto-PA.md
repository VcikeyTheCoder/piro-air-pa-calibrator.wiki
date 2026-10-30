# Auto PA before every print

PIRO-EDGE can measure pressure advance at the start of every print, at the flow the slicer will use for the
outer wall, and set the result as Klipper's PA. Nothing to copy.

- It runs only when **pressure advance is off** in the OrcaSlicer filament profile. With PA on, Orca sets its
  own value and the test is skipped.
- It runs at the **wall temperature** (Orca's *Other layers* nozzle temperature), not the first layer one.
- A result of the same filament, temperature and wall flow from the last hour is **reused** instead of
  testing again.
- A poor result, an error or a cancel sets **0.02** and the print goes on. The print is never stopped by it.

## Setup

`install.sh` copies `pa_auto.cfg` to your config folder and adds `[include pa_auto.cfg]` to `printer.cfg`.
Then two lines.

**1. OrcaSlicer**, Printer settings → Machine G-code → Machine start G-code. Add four values to `print_start`
(one line):

```
print_start EXTRUDER=[first_layer_temperature] BED=[first_layer_bed_temperature] CHAMBER=[chamber_temperature] PRINT_TEMP={nozzle_temperature[initial_extruder]} PA_ON={if enable_pressure_advance[initial_extruder]}1{else}0{endif} WALL_FLOW={outer_wall_volumetric_speed} FILAMENT="{filament_settings_id[initial_extruder]}"
```

| Value | From Orca |
|---|---|
| `PRINT_TEMP` | Filament → Nozzle temperature → Other layers |
| `PA_ON` | Filament → Pressure advance → Enable pressure advance |
| `WALL_FLOW` | Outer wall speed × outer wall line width × layer height, capped at the filament's max volumetric speed (mm³/s) |
| `FILAMENT` | Filament profile name |

**2. PRINT_START**, one line after the bed mesh:

```
    BED_MESH_CALIBRATE ADAPTIVE=1

    PA_AUTO {rawparams}
```

`{rawparams}` passes on everything the slicer sent to `print_start`. `PA_AUTO` uses what it needs.

**3. Filament profile**: untick *Enable pressure advance* for the filaments that should be measured.

Set `max_filament` in `pa_loadcell.cfg` to 1000: at high wall flows a test can need more than the default 400 mm.

## What PA_AUTO does

| Step | |
|---|---|
| 1 | Move to the PA spot: X max, Y 220, Z 15 (over the purge bucket) |
| 2 | Heat to `PRINT_TEMP`, wait, settle 10 s |
| 3 | `PA_ON=0`: `PA_LOADCELL_TEST RESTRICT=0 APPLY=1 FAST_FLOW=<WALL_FLOW> …` |
| 4 | Heat or cool to the first layer temperature, only when it differs |
| 5 | Retract 5 mm |
| 6 | Flick 6 times between X max − 3 and X max − 10 at 350 mm/s, 10 000 mm/s² (restored after) |

Then PRINT_START goes on (heat for print, purge line).

## Variables

At the top of `pa_auto.cfg`. The file is yours: `install.sh` never overwrites it.

| Variable | Default | |
|---|---|---|
| `pos_x` | -1 | mm, -1 = X max |
| `pos_y` | 220 | mm |
| `pos_z` | 15 | mm |
| `travel_speed` | 200 | mm/s, move to the spot |
| `settle_time` | 10 | s at print temperature before the test |
| `method` | push | `push` or `klipper` |
| `reuse_hours` | 1 | reuse a matching result this recent, 0 = always test |
| `fail_pa` | 0.02 | set on a poor result, an error or a cancel |
| `retract` | 5 | mm |
| `retract_speed` | 30 | mm/s |
| `flick_count` | 6 | back-and-forth strokes |
| `flick_near`, `flick_far` | 3, 10 | mm in from X max |
| `flick_speed` | 350 | mm/s |
| `flick_accel` | 10000 | mm/s² |

## Console

```
PIRO-EDGE: PA 0.0742 applied (good, +- 0.0008)
PIRO-EDGE: PA 0.0742 reused from Run 31 (Fibreel red PLA, 230 °C, 14.7 mm³/s, 22 min ago)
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
| Method and smooth time | the same |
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
