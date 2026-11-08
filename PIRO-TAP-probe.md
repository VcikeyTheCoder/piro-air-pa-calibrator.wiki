# PIRO-TAP probe

PIRO-TAP turns the BTT Eddy that senses nozzle pressure into a Klipper Z probe that touches the bed with the
nozzle. It is its own part of this repository (folder `piro_tap/`): install it alone or together with the PA
calibrator. It works with everything that uses `[probe]`: `PROBE`, `PROBE_ACCURACY`, `G28` with
`probe:z_virtual_endstop`, `BED_MESH_CALIBRATE`, `Z_TILT_ADJUST`, `QUAD_GANTRY_LEVEL` and
`SCREWS_TILT_CALCULATE`.

Everything is in **Hz**: the change of the Eddy frequency from a tare taken just before each touch.

![Probe tab](images/ui-probe.png)

## How a touch works

| Step | What happens |
|---|---|
| Tare | Before **every** touch (every probe point, retry and homing touch): the Eddy frequency over `tare_time` with the nozzle in the air is the zero. Too noisy, or far from the last free-air value (nozzle already pressed): the touch stops before moving |
| Down | Z moves down. The EBB's MCU filters every sample (Klipper's `trigger_analog`, low-pass `lowpass_hz`) and stops Z the moment the pressure passes `trigger_hz`. Past `force_limit_hz` (2000 Hz) the move stops with an error. The limit is only armed during this move, never in PA tests |
| Pullback | Right after the stop, Z lifts `pullback_distance` (0.2 mm) at `pullback_speed` (probe rate × 0.001: 0.4 mm/s at 400 samples/s). No dwell |
| Z | Kalico's tap analysis. Five straight lines are fitted to the pressure over time: approach, press, dwell, release, free air. Z is the toolhead position, read from Klipper's move queue, at the moment the release line meets the free-air line: the nozzle leaves the bed |
| Quality | Kalico's classifier scores the tap 0 to 100 % once `decompression_angle` is set. A bad tap is handled by `bad_probe_strategy` |

The stop happens on the MCU, so there is no Pi delay, and Z does not depend on when the trigger fired.

The tap analysis, the quality classifier, the bad-tap retries and the `TAP_PERFORMANCE` calibration are copied
1:1 from [Kalico](https://github.com/KalicoCrew/kalico) (`klippy/extras/load_cell/tap_analysis.py`,
`tap_quality_classifier.py`, `load_cell_probe.py` and `probe.py`, GPLv3). Only what Kalico takes from its own
version of Klipper is swapped for mainline Klipper's, and the force is in Hz instead of grams. Kalico's analysis
needs numpy in Klipper's Python: the installer adds it.

## Install

From the repo folder on the Pi:

| Command | Installs |
|---|---|
| `bash install.sh` | Asks the first time: PA calibrator, PIRO-TAP, or both. Later runs keep the choice |
| `bash install.sh --probe` | PIRO-TAP only. The page shows only the Probe tab |
| `bash install.sh --both` | Both |
| `bash install.sh --pa` | PA calibrator only |
| `bash install.sh --uninstall` | Everything (your config files are kept) |

The installer links `piro_tap` and `piro_eddy.py` (the Eddy sample hub, shared with the PA calibrator) into
Klipper, copies `piro_tap.cfg` to your config folder with `[piro_tap]` commented out, and adds
`[include piro_tap.cfg]` to `printer.cfg`. It refuses to remove the probe while `[piro_tap]` is still active in
your config, so Klipper always starts.

## Setup

1. Wire the Eddy to the toolboard's I2C pins. If you have a `[pa_eddy]` section on the same Eddy, remove it
   (one Eddy, one section) and set `eddy: piro_tap` in `[pa_loadcell]`.
2. Remove every other probe (`[probe]`, `[load_cell_probe]`, `[probe_eddy_current]`, ...): Klipper allows one.
3. In `[stepper_z]`:

   ```
   endstop_pin: probe:z_virtual_endstop
   position_min: -2
   homing_speed: 5
   second_homing_speed: 2
   homing_retract_dist: 5
   ```

4. In `piro_tap.cfg`, uncomment `[piro_tap]` and set `i2c_mcu` and `i2c_bus`. Leave `trigger_hz`,
   `pressure_sign`, `drift_filter_hz`, `pullback_distance`, `decompression_angle`, `thermal_coeff` and
   `reg_drive_current` commented there: `SAVE_CONFIG` writes them, and Klipper refuses `SAVE_CONFIG` for values
   set in an included file.
5. `FIRMWARE_RESTART`. Home X and Y, put the nozzle (clean) about 5 mm above the bed, then:

   | Command | Sets |
   |---|---|
   | `LDC_CALIBRATE_DRIVE_CURRENT CHIP=piro_tap` | `reg_drive_current` |
   | `PIRO_TAP_CALIBRATE MODE=THRESHOLD` | `trigger_hz` = 3 × noise, then one touch for `pressure_sign` |
   | `SAVE_CONFIG` | writes them |

   The touch of `MODE=THRESHOLD` needs Z homed. The very first time, set Z by hand
   (`SET_KINEMATIC_POSITION Z=5`) with the nozzle 5 mm above the bed.
6. With a clean nozzle: `G28`, then `PIRO_TAP_CALIBRATE MODE=TAP_PERFORMANCE` and `SAVE_CONFIG` (see below).
7. Check: `G28`, then `PROBE_ACCURACY SAMPLES=10`.

**Firmware:** the Pi and the board the Eddy is wired to need Klipper v0.13.0-496 or newer with LDC1612 support.
If the board's firmware is older, Klipper stops at start with a message naming the board: update and flash it.

## Trigger: 3 × noise

`PIRO_TAP_CALIBRATE MODE=THRESHOLD` takes a tare first, then watches the Eddy for 3 s (`DURATION=`) through the
same filter the MCU trigger uses. Noise = the largest value minus the lowest value (peak to peak).
`trigger_hz` = 3 × noise. Using the full swing, not the standard deviation, keeps noise from ever reaching the
trigger.

## Z homing

`G28` homes Z through Klipper's own homing code (`probe:z_virtual_endstop`). Klipper asks the probe twice:

| Klipper's step | PIRO-TAP |
|---|---|
| First home at `homing_speed` (5 mm/s) | 2 touches, each with its tare and pullback. They find the bed |
| Retract `homing_retract_dist` | |
| Second home at `second_homing_speed` (2 mm/s) | 2 touches. Z = their average. If they differ by more than `home_tolerance` (0.01 mm), it touches again (up to `bad_probe_retries` more pairs), then stops with an error |

Each touch's speed is in the Probe tab. The nozzle temperature of this homing is the reference for the thermal
offset.

## Nozzle thermal expansion

A hot nozzle is longer: it touches the bed earlier. PIRO-TAP measures how much and corrects Z once before a
print.

**Calibrate** (homed, nozzle over the middle of the bed, bed temperature fixed):

```
PIRO_TAP_THERMAL_CALIBRATE START=0 END=200 STEP=50
SAVE_CONFIG
```

| Parameter | Default | |
|---|---|---|
| `START` | 0 | First temperature. 0 = heater off: it waits until the nozzle stops cooling |
| `END` | 200 | Last temperature. Choose what you are comfortable with |
| `STEP` | 50 | Step between temperatures |
| `SETTLE` | 20 | Seconds to wait after each temperature is reached |
| `SAMPLES` | 3 | Touches averaged at each temperature |
| `LIFT` | 5 | mm the nozzle is raised while heating |

At each temperature: heat, wait `SETTLE`, touch `SAMPLES` times. A straight line through (temperature, Z) gives
the growth per °C, staged as `thermal_coeff` for `SAVE_CONFIG`. Static only: it does not measure how fast the
nozzle follows the heater. The heater goes back to its old target at the end, also after an error.

The **Probe** tab shows the measured points and the predicted line:

![Nozzle growth](images/ui-probe-thermal.png)

**Apply** in PRINT_START, after `G28` (and the mesh), before the first layer, with the slicer's first layer
nozzle temperature:

```
PIRO_TAP_THERMAL_APPLY TEMP={params.EXTRUDER_TEMP}
```

Offset = `thermal_coeff` × (TEMP − nozzle temperature at the last Z homing), applied as a G-code Z offset. It
replaces the offset from the last time, so nothing builds up from print to print, and it never changes during a
print. Home and mesh at the same nozzle temperature: PIRO-TAP warns if a mesh is probed more than 5 °C away from
the homing temperature. `PIRO_TAP_THERMAL_APPLY RESET=1` removes the offset.

## Settings

| Option | Default | What it does |
|---|---|---|
| `trigger_hz` | none | Pressure (Hz from the tare) that stops Z. Set by `MODE=THRESHOLD` |
| `force_limit_hz` | 2000 | Past this the probing move stops with an error |
| `pressure_sign` | auto | `up` / `down`: which way pressure moves the frequency. `auto` triggers on either direction |
| `pullback_distance` | 0.2 | mm lifted after each touch. Set by `MODE=TAP_PERFORMANCE` |
| `pullback_speed` | probe rate × 0.001 | mm/s (0.1 to 1.0) |
| `decompression_angle` | none | Angle of a clean release line. Set by `MODE=TAP_PERFORMANCE`; turns on the tap quality |
| `min_tap_quality` | 40 | % below which a tap is bad |
| `max_approach_force`, `max_baseline_force_delta`, `max_departure_force`, `max_dwell_force_drop` | 50, 25, 25, 75 | % of the press force where each quality term drops to 0 |
| `bad_probe_strategy` | retry | `fail`, `ignore` (use the stop position), `retry` (same spot) or `circle` (a hexagon around the spot) |
| `bad_probe_retries` | 6 | Bad taps allowed per point (up to 18 for `circle`) |
| `retry_speed` | `speed` | mm/s to the retry spot |
| `pattern_spacing` | 2 | mm between the `circle` spots |
| `nozzle_scrubber_gcode`, `scrubbing_frequency` | none, 0 | G-code run every N bad taps (it must return to the same position) |
| `speed` / `lift_speed` | 5 / speed | mm/s down / up (probe points; homing uses `[stepper_z]`'s speeds) |
| `samples`, `sample_retract_dist`, `samples_result`, `samples_tolerance`, `samples_tolerance_retries` | Klipper's | As for any Klipper probe |
| `z_offset` | 0 | As any probe's `z_offset` |
| `home_tolerance` | 0.01 | mm the two slow homing touches must agree within |
| `probe_rate` / `pa_rate` / `idle_rate` | 400 / 400 / 100 | Eddy samples per second while probing / in a PA test / for the live graph |
| `tare_time` | 0.1 | s of samples for each tare |
| `lowpass_hz`, `lowpass_order` | 25, 2 | Noise filter on the MCU before the trigger |
| `drift_filter_hz` | 0 | Slow high-pass against drift. Set by `MODE=DRIFT` |
| `max_probe_temp` | 0 | °C, refuse to probe hotter (0 = no limit; the thermal calibration ignores it) |
| `max_noise_hz` | 0 | Largest raw noise (SD) allowed in the tare, 0 = `trigger_hz` |
| `thermal_coeff` | 0 | mm per °C. Set by `PIRO_TAP_THERMAL_CALIBRATE` |
| `data_dir` | `~/printer_data/piro_tap` | Saved touches (`taps/`) and calibration results |

## Sample rate

The LDC1612 only changes rate while its stream is stopped, so the stream restarts for a moment when a job starts
or ends (the method of OznLab's PA Sensei). Probing uses `probe_rate`, a PA test `pa_rate`, the live graph
`idle_rate`. If another program reads the Eddy at the same time, the rate is left alone and `PIRO_TAP_STATUS`
says why. `PIRO_TAP_SET_RATE PROBE= PA= IDLE=` changes the rates until the next restart.

## Tap quality and bad taps

Kalico's classifier compares each tap with a clean one. Each term is a share of the press force:

| Term | Clean tap | Oozing or dirty nozzle |
|---|---|---|
| Approach | flat before contact | pressure rises early (soft blob) |
| Dwell drop | small | the plastic squeezes out: pressure sinks while pressed |
| Baseline | back to 0 after the release | shifted |
| Departure | flat after lift-off | still moving |
| Release angle | close to `decompression_angle` | a softer release |

Quality = 100 % × the product of (1 − each term). Below `min_tap_quality` the tap is bad. Without
`decompression_angle` the quality is not checked, only the shape.

A tap can also be refused by the analysis (Kalico's codes):

| Code | Meaning |
|---|---|
| `TAP_SHAPE_INVALID` | No clear press and release |
| `TAP_CHRONOLOGY` | The fitted points are out of order |
| `TAP_BREAK_CONTACT_TOO_EARLY` | Contact broke before the pullback started |
| `TAP_BREAK_CONTACT_TOO_LATE` | Still in contact at the end of the pullback |
| `TAP_PULLBACK_TOO_SHORT` | Contact broke in the last quarter of the pullback: raise `pullback_distance` |
| `LOW_COMPRESSION_FORCE` | Pressed less than `trigger_hz` |
| `LOW_TAP_QUALITY` | Quality under `min_tap_quality` |
| `INSUFFICIENT_Z_TRAVEL` | The probe slowed down before it triggered: lower `position_min` (stops at once) |

A bad tap is handled by `bad_probe_strategy`: by default it is touched again at the same spot, up to
`bad_probe_retries` times, then the command stops with an error.

![Bad tap](images/ui-probe-ooze.png)

### MODE=TAP_PERFORMANCE

Kalico's `LOAD_CELL_PROBE_CALIBRATE CALIBRATION=TAP_PERFORMANCE`. Homed, clean nozzle, `[bed_mesh]` configured:

```
PIRO_TAP_CALIBRATE MODE=TAP_PERFORMANCE
SAVE_CONFIG
```

It taps every mesh point with a 1 mm pullback (`PULLBACK_DISTANCE=`, 0.5 to 2) and measures how far Z lifts
while the pressure is released. `pullback_distance` = (mean + 3 × SD) × 2. Then `decompression_angle` = the mean
angle of the release lines, and every tap must pass the quality check with it.

## Commands

| Command | Does |
|---|---|
| `PIRO_TAP_STATUS` | Rate, trigger, pullback, thermal, errors and the last touch |
| `PIRO_TAP_CALIBRATE MODE=THRESHOLD [DURATION=3] [TAP=1]` | Tare, noise, `trigger_hz` = 3 × noise, then `pressure_sign` |
| `PIRO_TAP_CALIBRATE MODE=DRIFT [DURATION=10]` | Drift per second; suggests `drift_filter_hz` |
| `PIRO_TAP_CALIBRATE MODE=TAP_PERFORMANCE [PULLBACK_DISTANCE=1]` | Kalico: `pullback_distance` and `decompression_angle` from taps at the mesh points |
| `PIRO_TAP_THERMAL_CALIBRATE [START=0] [END=200] [STEP=50] [SETTLE=20] [SAMPLES=3] [LIFT=5]` | Nozzle growth per °C |
| `PIRO_TAP_THERMAL_APPLY TEMP= [REF=] [RESET=1]` | Thermal Z offset before a print |
| `PIRO_TAP_TEST [TAPS=3] [TIMEOUT=30]` | Press the nozzle up by hand; checks the trigger without moving |
| `NOZZLE_CLEAN_CHECK [CLEAN=3] [MAX_TAPS=12] [SPREAD=0.01]` | Touches until 3 good taps in a row agree; an error if the nozzle stays dirty |
| `PIRO_TAP_SET_RATE [PROBE=] [PA=] [IDLE=]` | Sample rates until restart |

`PROBE`, `PROBE_ACCURACY` and the mesh commands also take, for one run, `TRIGGER_HZ=`, `FORCE_LIMIT_HZ=`,
`PULLBACK_DISTANCE=`, `PULLBACK_SPEED=` and Kalico's `BAD_PROBE_STRATEGY=`, `BAD_PROBE_RETRIES=`, `RETRY_SPEED=`,
`PATTERN_SPACING=`, `SCRUBBING_FREQUENCY=`, `MIN_TAP_QUALITY=` and `DECOMPRESSION_ANGLE=`.

## Safety

| Guard | Where |
|---|---|
| `force_limit_hz` | On the MCU, only during the probing move: it stops the sample the pressure passes it |
| No Eddy samples during the move | On the MCU: the move stops after 3 missing samples |
| Already pressed / noisy tare | Before every touch |
| `max_probe_temp` | Before every touch |
| Homing touches disagree | Error after the extra pairs, Z is not set |
| Start-up | The Eddy starts only after Klipper is ready. A start failure is shown in `PIRO_TAP_STATUS` and on the page |
| Any error | Becomes a normal Klipper error: the move stops, the sample rate goes back to idle, Klipper keeps running |
