# Configuration

All options live in `[pa_loadcell]` in `pa_loadcell.cfg`. Options marked **page** can also be edited in
**Settings** on the Load Cell page. Options marked **run** can be overridden per test with `PA_LOADCELL_TEST`
parameters (upper case, e.g. `FAST_FLOW=10`).

## Search

| Option | Default | Edit | Description |
|---|---|---|---|
| `pa_max` | 0.10 | page, run | First upper PA value. Must make the force dip. |
| `upper_step` | 0.02 | page, run | Added to `pa_max` until the force dips. |
| `pa_limit` | 0.20 | page, run | The test fails if there is no dip up to this value. |

## Pulses

| Option | Default | Edit | Description |
|---|---|---|---|
| `cycles` | 6 | page, run | Fast + slow pulses per PA value. Minimum 2. |
| `fast_flow` | 12 | page, run | Fast leg, mm³/s. |
| `fast_time` | 0.6 | page, run | Fast leg, s. Minimum 0.15. |
| `slow_flow` | 1.8 | page, run | Slow leg, mm³/s. Must be below `fast_flow`. |
| `slow_time` | 1.0 | page, run | Slow leg, s. Minimum 0.15. |
| `skip_first_pulse` | 1 | page, run (`SKIP_FIRST`) | 1 ignores the first pulse of each PA value. |
| `rest_time` | 0.3 | page, run | Pause before each PA value, s. |
| `prime_length` | 20 | page, run | Filament pushed before the first PA value, mm. 0 disables. |
| `prime_flow` | 12 | page, run | Prime flow, mm³/s. |
| `prime_rest` | 1 | page, run | Pause after the prime, s. |
| `max_filament` | 400 | page, run | Filament limit per test, mm. A test that could exceed it is refused. |

![Pulse diagram in Settings](images/ui-settings-defaults.png)

## Mode and method

Two independent choices:

- **Mode** is the algorithm that judges the force curve.
- **Method** is how each PA value is applied to the extruder.

| Option | Default | Edit | Description |
|---|---|---|---|
| `mode` | fit | page, run (`MODE`) | `fit`: PIRO-FIT, the PA closest to a square-wave response. `edge`: PIRO-EDGE, the highest PA without a dip after the slow-down |
| `method` | klipper | page, run (`METHOD`) | `klipper`: Klipper's own PA and smoothing on a short back-and-forth XY line. `push`: pulses with no XY motion, Klipper's PA held at 0, the test adds the PA push |
| `move_axis` | Y | page, run | Line axis for the klipper method |
| `test_accel` | 5000 | page, run | Toolhead accel for the klipper method, mm/s². Capped at `max_accel` |
| `line_length` | 0 | page, run | Klipper method line length, mm. 0 = automatic (85 % of `max_extrude_cross_section`, about 16.5 mm); a length sets the filament per mm instead |
| `line_dir` | 0 | page, run | 0 = line centred on the test position. 1 / -1 = starts at the test position and runs towards + / − |
| `smooth_time` | 0 | page, run | 0 uses the extruder's `pressure_advance_smooth_time`; 0.01 to 0.1 s sets it for this test only |

![Method settings](images/ui-settings-method.png)

See [PIRO-FIT](How-PIRO-EDGE-works#piro-fit) and [Klipper method](How-PIRO-EDGE-works#klipper-method).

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

`[extruder]` needs no changes. The pulses are extrude-only, so `max_extrude_cross_section` does not apply.
Two values must stay under `max_extrude_only_velocity`:

| Move | Speed | Run 7 |
|---|---|---|
| Fast leg | `fast_flow` / filament area | 12 / 2.405 = 5.0 mm/s |
| PA push | (PA × Δspeed + normal flow) / smooth time | 18 mm/s at PA 0.0885 |

The page and the test check both before starting. See [How PIRO-EDGE works](How-PIRO-EDGE-works#the-pulses).

## Choosing values

| Situation | Change |
|---|---|
| Grade *poor*, warning "Weak signal" | Raise `fast_flow` (bigger step) or `cycles` (more pulses) |
| "No dip up to PA 0.200" with soft filament | Raise `pa_limit` |
| Higher PA expected (long filament path) | Raise `pa_max` and `pa_limit`. The page warns if the push exceeds `max_extrude_only_velocity` |
| Long tests | Lower `cycles` to 4 or `fast_time` to 0.4 |
| Hotend cannot melt 12 mm³/s | Lower `fast_flow` to 8 |

Defaults use the pulse timing from [OznLab sensor](https://github.com/ozancs/oznlab-sensor) with a faster fast leg.
