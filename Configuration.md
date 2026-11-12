# Configuration

All options live in `[pa_loadcell]` in `pa_loadcell.cfg`. Options marked **page** can also be edited in
**Settings** on the Load Cell page. Options marked **run** can be overridden per test with `PA_LOADCELL_TEST`
parameters (upper case, e.g. `FAST_FLOW=10`).

## Sensor

| Option | Default | Edit | Description |
|---|---|---|---|
| `sensor` | load_cell | file | `load_cell`, `eddy` (a BTT Eddy reading nozzle pressure) or `both` (record both in every run and compare). Restart Klipper after a change |
| `primary` | load_cell | file | With `sensor: both`: the sensor whose result is used and applied. The other one's result is shown next to it, never applied |
| `load_cell` | load_cell_probe | file | Your `[load_cell]` or `[load_cell_probe]` section |
| `eddy` | pa_eddy | file | `piro_tap` (the Eddy is also your nozzle probe, see [PIRO-TAP probe](PIRO-TAP-probe)), `pa_eddy` (the `[pa_eddy]` section below), or `probe_eddy_current NAME` if the Eddy is already a Klipper eddy probe. When the named section is missing, `piro_tap` and then `pa_eddy` are tried |

See [BTT Eddy as a pressure sensor](BTT-Eddy) for wiring, mounting and the `[pa_eddy]` section, and
[PIRO-TAP probe](PIRO-TAP-probe) for `[piro_tap]`.

## Search

| Option | Default | Edit | Description |
|---|---|---|---|
| `pa_max` | 0.10 | page, run | First upper PA value. Must make the force dip. |
| `upper_step` | 0.02 | page, run | Added to `pa_max` until the force dips. |
| `pa_limit` | 0.20 | page, run | The test fails if there is no dip up to this value. |

## Pulses

| Option | Default | Edit | Description |
|---|---|---|---|
| `cycles` | 10 | page, run | Fast + slow pulses per PA value, the first one skipped. Minimum 2. |
| `fast_flow` | 12 | page, run | Fast leg, mm³/s. |
| `fast_time` | 0.6 | page, run | Fast leg, s. Minimum 0.15. |
| `slow_flow` | 1.8 | page, run | Slow leg, mm³/s. Must be below `fast_flow`. |
| `slow_time` | 1.0 | page, run | Slow leg, s. Minimum 0.15. |
| `skip_first_pulse` | 1 | page, run (`SKIP_FIRST`) | 1 ignores the first pulse of each PA value. |
| `rest_time` | 0.3 | page, run | Pause before each PA value, s. |
| `prime_length` | 20 | page, run | Filament pushed before the first PA value, mm. 0 disables. |
| `prime_flow` | 12 | page, run | Prime flow, mm³/s. |
| `prime_rest` | 1 | page, run | Pause after the prime, s. |
| `prime_steady` | 1 | page, run | 1 = after `prime_length` keep priming in 1 s pieces while the load cell watches the pushing force, until it stops rising (two pieces in a row within 3 %). For a nozzle that starts empty. |
| `prime_max` | 100 | page, run | With `prime_steady: 1`: most filament the whole prime may use, mm. Counts toward `max_filament`. |
| `max_filament` | 550 | page, run | Filament limit per test, mm. A test that could exceed it is refused. The default fits edge with `max_values: 7` (7 values, up to 4 repeats, the prime). `install.sh` moves an untouched 400 to 550. |

![Pulse diagram in Settings](images/ui-settings-defaults.png)

## Mode and method

Two independent choices:

- **Mode** is the rule that judges the force curve.
- **Method** is how each PA value is applied to the extruder.

| Option | Default | Edit | Description |
|---|---|---|---|
| `mode` | edge | page, run (`MODE`) | `edge`: PIRO-EDGE, the highest PA without a dip after the slow-down. `fall`: PIRO-FALL, the PA where the area after the slow-down is 0 (no lag, no dip). `area`: PIRO-AREA, the PA where the gap after every speed change and the overshoot have the same area, speed-up and slow-down together. Every run computes all three; the mode picks the one that is used |
| `dual` | 1 | page, run (`DUAL`) | 1 = the run also gives the speed-up (push) PA, next to the slow-down (pull) PA, from the same pulses. No extra PA values. Edge and fall only: area averages both and gives one value. See [Dual PA](How-PIRO-EDGE-works#dual-pa) |
| `area_window` | 0.15 | page, run | Fall and area: seconds of force summed after every speed change |
| `max_values` | 7 | page, run | Most PA values one search tests, every mode (3 to 14). A repeat of a value already tested does not count. Edge keeps the last value for a clean value close below the corner |
| `method` | push | page, run (`METHOD`) | `push`: no XY motion; extrude-only moves follow exactly what Klipper's own PA does on a line with the same filament per mm and `test_accel`, with Klipper's smoothing. `klipper`: Klipper's own PA on a short back-and-forth XY line |
| `move_axis` | Y | page, run | Line axis for the klipper method |
| `test_accel` | 5000 | page, run | Toolhead accel, mm/s², capped at `max_accel`. Klipper method: the line's accel. Push: the accel of the line it copies |
| `line_length` | 0 | page, run | Line length, mm. 0 = automatic (85 % of `max_extrude_cross_section`, about 16.5 mm); a length sets the filament per mm instead. Used by both methods |
| `line_dir` | 0 | page, run | 0 = line centred on the test position. 1 / -1 = starts at the test position and runs towards + / − |
| `smooth_time` | 0 | page, run | 0 uses the extruder's `pressure_advance_smooth_time`; 0.01 to 0.1 s sets it for this test only |

![Method settings](images/ui-settings-method.png)

See [PIRO-FALL](How-PIRO-EDGE-works#piro-fall), [PIRO-AREA](How-PIRO-EDGE-works#piro-area),
[The push method](How-PIRO-EDGE-works#the-push-method) and [Klipper method](How-PIRO-EDGE-works#klipper-method).
`install.sh` moves an untouched `mode: fit`, `mode: area` or `mode: fall` (earlier defaults) to `edge`, also in
`pa_auto.cfg`, and an untouched `method: klipper` to `push`. It adds `dual: 1`. Your other values stay.

Older files with `pa_method:` or `pick:` are renamed by `install.sh`; the command parameters `PA_METHOD` and
`PICK` still work.

## Auto PA

| Option | Default | Edit | Description |
|---|---|---|---|
| `fail_pa` | 0.02 | file, run (`FAIL_PA`) | Set by `APPLY=1` when there is no usable result |
| `reuse_hours` | 0 | file, run (`REUSE_HOURS`) | `APPLY=1`: reuse a matching recent auto result, 0 = always test |

`PA_AUTO` passes its own values from `pa_auto.cfg`. See [Auto PA before every print](Auto-PA).

## Positions

| Option | Default | Edit | Description |
|---|---|---|---|
| `test_x`, `test_y` | none | page, run | Extrusion position. Required. |
| `park_x`, `park_y` | none | page, run | Park position after the test. Required. |
| `filament` | empty | run | Name stored with each run. Also set on the PA test tab. |

## Safety

Read only on the page.

| Option | Default | Description |
|---|---|---|
| `min_temp` | 200 | Minimum extruder temperature, °C. |
| `required_z` | 20 | Z height at test start, mm. |
| `z_tolerance` | 0.5 | Allowed difference from `required_z`, mm. |
| `sample_timeout` | 3 | Seconds without load cell data before the test aborts. |

## Load cell and storage

| Option | Default | Description |
|---|---|---|
| `load_cell` | load_cell_probe | `[load_cell]` or `[load_cell_probe]` section name. |
| `data_dir` | ~/printer_data/pa_loadcell | Run and theme storage. |
| `ring_size` | 60000 | Live buffer, samples (about 3 min at 320 Hz). |
| `live_idle` | 15 | Streaming stops this long after the last viewer, s. |
| `max_record_seconds` | 300 | Manual recording limit, s. |
| `config_path` | pa_loadcell.cfg next to printer.cfg | File the Settings page saves to. |

## Printer limits

`[extruder]` needs no changes. With the push method the pulses are extrude-only, so `max_extrude_cross_section`
does not apply. The fast and prime flows must stay under `max_extrude_only_velocity`:

| Move | Speed | Default |
|---|---|---|
| Fast leg | `fast_flow` / filament area | 12 / 2.405 = 5.0 mm/s |

The PA part of the push is spread by Klipper's smoothing, as in a print. The extrude-only limits, `max_accel`
and `minimum_cruise_ratio` are lifted only while a push train is queued (no XY motion then) and put back after.
The page and the test check the flows, and that a speed change at `test_accel` is short next to the legs. See [How PIRO-EDGE works](How-PIRO-EDGE-works#the-pulses).

## Choosing values

| Situation | Change |
|---|---|
| Grade *poor*, warning "Weak signal" | Raise `fast_flow` (bigger step) or `cycles` (more pulses) |
| "No dip up to PA 0.200" with soft filament | Raise `pa_limit` |
| Higher PA expected (long filament path) | Raise `pa_max` and `pa_limit` |
| PIRO-AREA warning "Fewer than 2 values …" | Raise `max_values` |
| Long tests | Lower `cycles` to 4 or `fast_time` to 0.4 |
| Hotend cannot melt 12 mm³/s | Lower `fast_flow` to 8 |

Defaults use the pulse timing from [OznLab sensor](https://github.com/ozancs/oznlab-sensor) with a faster fast leg.
