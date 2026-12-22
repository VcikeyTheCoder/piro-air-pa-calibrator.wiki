# Commands

## PA_LOADCELL_TEST

```
PA_LOADCELL_TEST [PA_MAX=<value>] [UPPER_STEP=<value>] [PA_LIMIT=<value>] [CYCLES=<count>]
  [FAST_FLOW=<mm³/s>] [FAST_TIME=<s>] [SLOW_FLOW=<mm³/s>] [SLOW_TIME=<s>]
  [PRIME_LENGTH=<mm>] [PRIME_FLOW=<mm³/s>] [PRIME_REST=<s>] [REST_TIME=<s>]
  [SKIP_FIRST=<0|1>] [MAX_FILAMENT=<mm>]
  [TEST_X=<mm>] [TEST_Y=<mm>] [PARK_X=<mm>] [PARK_Y=<mm>] [FILAMENT=<name>]
  [MODE=edge|fall|area] [METHOD=push|klipper] [AREA_WINDOW=<s>] [MAX_VALUES=<n>] [MOVE_AXIS=X|Y] [TEST_ACCEL=<mm/s²>] [SMOOTH_TIME=<s>]
  [LINE_LENGTH=<mm>] [LINE_DIR=-1|0|1]
  [APPLY=0|1] [FAIL_PA=<value>] [REUSE_HOURS=<h>] [RESTRICT=0|1]
```

Runs the PIRO-EDGE test. Omitted parameters come from `[pa_loadcell]`
(see [Configuration](Configuration)). **Start test** on the page sends this command.

Before starting, the test checks:

| Check | Message if it fails |
|---|---|
| Load cell found | `Load cell not found. Check load_cell: in [pa_loadcell]` |
| All axes homed | `Must home all axes first` |
| Z at `required_z` ± `z_tolerance` | `Z must be at required_z 20.0 mm (now 5.00 mm)` |
| Extruder at `min_temp` or above | `Extruder 190 °C below min_temp 200 °C` |
| Filament within `max_filament` | `Test needs up to 420 mm of filament, MAX_FILAMENT is 400 mm. …` |
| Flows within `max_extrude_only_velocity` | `FAST_FLOW 30.0 mm3/s needs 12.5 mm/s, above max_extrude_only_velocity …` |
| Push: speed change short next to the legs | `Push: a speed change at TEST_ACCEL 50 takes 375 ms, too long …` |
| Positions inside the axis limits | `Test position outside axis limits` |

During the test Klipper's pressure advance is set to 0.000001 (push method: keeps Klipper's smoothing on) or to
each tested value (klipper method), and restored afterwards. The nozzle moves to the test
position, primes, runs the search and parks. Progress is printed to the console (this one from the test printer
of the development harness, PIRO-EDGE balanced):

```
PIRO-EDGE: reference PA 0
PIRO-EDGE: PA 0.0000 reference: dip -3.9%, overshoot -3.9%
PIRO-EDGE: PA 0.1000 upper: dip +80.3%, overshoot +80.4%
PIRO-EDGE: estimate 0.0448 (fall edge 0.0428, rise edge 0.0468)
PIRO-EDGE: PA 0.0470 edge: dip +2.5%, overshoot +2.4%
PIRO-EDGE: estimate 0.0474 (fall edge 0.0454, rise edge 0.0494)
PIRO-EDGE: PA 0.0425 edge: dip -0.3%, overshoot -0.4%
PIRO-EDGE: estimate 0.0441 (fall edge 0.0431, rise edge 0.0451)
PIRO-EDGE: PA 0.0520 edge: dip +9.4%, overshoot +9.5%
PIRO-EDGE: estimate 0.0443 (fall edge 0.0434, rise edge 0.0452)
PIRO-EDGE: PA 0.0375 edge: dip -0.8%, overshoot -0.8%
PIRO-EDGE: measuring done, analysing
Run 1 complete: 6 PA values, PIRO-EDGE PA 0.0430 +- 0.0002 (good)
```

Apply the result:

```
SET_PRESSURE_ADVANCE ADVANCE=0.0430
```

To keep it, set `pressure_advance` in `[extruder]`, or put the command in the filament's start G-code.

**Cancel test** on the page stops after the current pulse. The partial run is saved.

### Auto PA options

Used by `PA_AUTO` before a print, see [Auto PA before every print](Auto-PA).

| Option | Default | |
|---|---|---|
| `APPLY` | 0 | 1 = set the result as Klipper's PA. A poor result, an error or a cancel sets `FAIL_PA`. Never raises an error, so a print start goes on |
| `FAIL_PA` | `fail_pa` (0.02) | Value set when there is no usable result |
| `REUSE_HOURS` | `reuse_hours` (0) | With `APPLY=1`: reuse the last auto run when it is this recent and has the same filament, target temperature (±2 °C), fast flow (±5 %), method and smooth time. 0 = always test |
| `RESTRICT` | 1 | 0 = run where the nozzle is: no Z check, no move to the test or park position. Only the temperature and homing checks remain. The klipper method's line is moved inside the axis limits |

### Examples

```
PA_LOADCELL_TEST FILAMENT="PETG black"
PA_LOADCELL_TEST FAST_FLOW=8 CYCLES=4
PA_LOADCELL_TEST PA_MAX=0.3 PA_LIMIT=0.8 UPPER_STEP=0.1
PA_LOADCELL_TEST METHOD=klipper
PA_LOADCELL_TEST MODE=fall
PA_LOADCELL_TEST MAX_VALUES=9 TEST_ACCEL=3000
PA_LOADCELL_TEST SMOOTH_TIME=0.04
PA_LOADCELL_TEST LINE_LENGTH=30 LINE_DIR=1
PA_LOADCELL_TEST RESTRICT=0 APPLY=1 FAST_FLOW=14.7 FILAMENT="Fibreel red PLA" REUSE_HOURS=1
```

## PA_LOADCELL_DIAG

```
PA_LOADCELL_DIAG
```

Reads the load cell for 3 s and reports, for example:

```
samples: 962 in 3 s (321/s), unit: g
newest sample is 0.412 s behind the estimated print_time (expected 0.1 to 1.0 s: ...)
```

| Result | Meaning |
|---|---|
| About 320 samples/s | HX717 streaming normally |
| Delay 0.1 to 1.0 s | Timestamps usable |
| Negative delay or several seconds | Timestamps not usable; the test cannot line up pulses |
| `No samples in 3 s` | Load cell not streaming; check wiring and Klipper state |
| `unit: counts` | Load cell not calibrated; run `LOAD_CELL_CALIBRATE` |

Run it once after installing and after hardware changes.

## Related Klipper commands

| Command | Use |
|---|---|
| `LOAD_CELL_CALIBRATE` | Calibrate the load cell to grams |
| `LOAD_CELL_TARE` | Zero the load cell (the **Tare** button) |
| `SET_PRESSURE_ADVANCE ADVANCE=<value>` | Apply the result |

## PIRO-TAP probe commands

`PIRO_TAP_STATUS`, `PIRO_TAP_TEST`, `PIRO_TAP_CALIBRATE MODE=THRESHOLD|DRIFT|QUALITY`,
`PIRO_TAP_THERMAL_CALIBRATE`, `PIRO_TAP_THERMAL_APPLY`, `NOZZLE_CLEAN_CHECK` and `PIRO_TAP_SET_RATE`: see [PIRO-TAP probe](PIRO-TAP-probe#commands). Klipper's own probe
commands (`PROBE`, `PROBE_ACCURACY`, `BED_MESH_CALIBRATE`, `Z_TILT_ADJUST`, ...) work with it as usual.

## PIRO-LC load cell homing

| Command | Description |
|---|---|
| `G28 Z` | Klipper's own homing with the load cell: 2 touches, 2 taps each ([how](PIRO-LC-load-cell-homing#how-g28-z-works)) |
| `PIRO_LC_CALIBRATE [THICKNESS=0.08] [GROWTH=1 START= END= STEP=]` | Home Z, paper test, and with `GROWTH=1` nozzle growth after it. Then `SAVE_CONFIG` |
| `PIRO_LC_PAPER_TEST [THICKNESS=] [START_Z=1]` | Paper test only (Z must be homed). TESTZ, then ACCEPT or ABORT |
| `PIRO_LC_PAPER_THICKNESS VALUE=` | Paper thickness, also while the paper test runs |
| `PIRO_LC_GROWTH_CALIBRATE [START=0] [END=200] [STEP=50] [SETTLE=20] [SAMPLES=3]` | Nozzle growth per °C at the current XY |
| `NOZZLE_GROWTH_APPLY TEMP=` | In PRINT_START after the mesh: correct Z for growth from the last homing to TEMP (calls `PIRO_LC_GROWTH_APPLY`, `RESET=1` removes it) |
| `PIRO_LC_TEST KIND=accuracy\|homing\|mesh\|ztilt\|growth` | A test whose taps are saved for the page (`SAMPLES=`, `COUNT=`, `REPEAT=`) |
| `PIRO_LC_STATUS` | Paper offset, growth, last homing temperature |
