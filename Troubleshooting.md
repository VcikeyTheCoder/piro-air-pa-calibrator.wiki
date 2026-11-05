# Troubleshooting

## Install and page

| Problem | Fix |
|---|---|
| No **Load Cell** in the sidebar | Refresh Mainsail with Ctrl+F5 |
| Page shows "Moonraker disconnected" | Check Moonraker is running; the page reconnects by itself |
| Unknown config section `pa_loadcell` | Run `bash install.sh` again, then restart Klipper |
| `Klipper extras folder not found` | Set `KLIPPER_DIR`, see [Installation](Installation#options) |
| Values in counts, not grams | Run `LOAD_CELL_CALIBRATE`, then **Tare** |
| Pushes show as negative force | Normal for some load cells. Use **Inverted** on the graphs; the analysis is not affected |

## Before the test

| Message | Fix |
|---|---|
| `Load cell not found. Check load_cell: in [pa_loadcell]` | Set `load_cell:` to your section name |
| `Must home all axes first` | `G28` |
| `Z must be at required_z …` | Move to `required_z` (default 20 mm) |
| `Extruder … below min_temp …` | Heat the nozzle |
| `Test needs up to … mm of filament, MAX_FILAMENT is …` | Lower `cycles`, `fast_time` or `fast_flow`, or raise `max_filament` |
| `… needs … mm/s, above max_extrude_only_velocity …` | Lower `fast_flow` |
| `Push: a speed change at TEST_ACCEL … takes … ms, too long …` | Raise `test_accel` or shorten `line_length` |
| `Area balance below 0 up to PA …` | The force still lags at `pa_limit`: check the filament path, or raise `pa_limit` |
| `… position outside axis limits` | Fix `test_x/test_y` or `park_x/park_y` |
| `Klipper method needs … mm/s toolhead speed, above max_velocity …` | Lower `fast_flow`, or use the push method |
| `Klipper method line (… mm along …) does not fit around the test position` | Move `test_x/test_y` away from the edge, or change `move_axis` or `line_dir` |
| `LINE_LENGTH … mm is too short: …` | Use at least the length in the message, or 0 for automatic |
| `Test already running` | Wait or press **Cancel test** |

## During the test

| Message | Cause | Fix |
|---|---|---|
| `No pressure step at PA …` | No force change between fast and slow | Filament loaded? Nozzle hot? Extruder gears gripping? |
| `No dip up to PA …` | Even `pa_limit` does not overshoot | Check for slip or a partial clog. Soft filament: raise `pa_limit` |
| `Load cell data timed out` | Samples stopped arriving | Run `PA_LOADCELL_DIAG`; check wiring |
| `Stopped at MAX_FILAMENT …` | Search needed more values than planned | Raise `max_filament` |
| `search limit reached (14 PA values)` | Noisy dips kept the search going | See the warnings; check the pulse trace |
| `pressure step not settled, repeating reference` (edge mode) or the warning *Pressure still rising at PA 0* (area mode) | The pushing force is still growing at PA 0: the nozzle was not full (after an unload, a long retract or a filament change) | Keep `prime_steady: 1` (the default) |
| `prime … PRIME_MAX reached, pressure still rising` | The prime used `prime_max` and the force was still growing | Raise `prime_max`; check the extruder grips the filament |
| `load cell noise while moving is …x the still noise` | Klipper method: frame or belt vibration reaches the load cell | Lower `test_accel`, try the other `move_axis`, or use the push method |

## Results

| What you see | Fix |
|---|---|
| Grade *poor* | Read the warnings. Raise `cycles` or `fast_flow` |
| Weak signal | Raise `fast_flow`; check the load cell mounting |
| Baseline drift | Let the hotend settle for a minute; tighten the load cell |
| Different results for the same filament | Compare in [Compare](Using-the-page#compare). Changes of more than the ± usually mean a temperature or hardware change |
| Result close to 0 | See [Limits](How-PIRO-EDGE-works#limits) |

## Eddy sensor

| Message | Cause | Fix |
|---|---|---|
| No Eddy sensor found | `sensor: eddy` or `both` without a `[pa_eddy]` section, or `eddy:` names the wrong section | Add `[pa_eddy]` ([BTT Eddy](BTT-Eddy)) or set `eddy: probe_eddy_current NAME` |
| Invalid ldc1612 id | Klipper cannot talk to the chip | Check `i2c_mcu`, `i2c_bus` and the wiring |
| [pa_eddy] uses the same Eddy chip as [probe_eddy_current ...] | Two sections drive one chip | Remove `[pa_eddy]`, set `eddy: probe_eddy_current NAME` |
| Eddy reading barely changes when pushing | The coil-to-target gap does not change with nozzle pressure | Check the mount, the target and its distance |
| Eddy reads lower with pressure, sign flipped | Normal on the first run; remembered after | Nothing |
| ... dropped N % of its samples | The sensor's data did not arrive (USB / CAN load, wiring) | Check the connection; a short gap is fine, more than 5 % in one PA value stops the test |

## Asking for help

Export the run (**Export run** in History) and attach the `.palc.json` file. Include the output of
`PA_LOADCELL_DIAG` and the `[pa_loadcell]` section.
