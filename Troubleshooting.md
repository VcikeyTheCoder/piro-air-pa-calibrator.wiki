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
| No Eddy sensor found | `sensor: eddy` or `both` without a `[piro_tap]` or `[pa_eddy]` section, or `eddy:` names the wrong section | Add `[piro_tap]` ([PIRO-TAP](PIRO-TAP-probe)) or `[pa_eddy]` ([BTT Eddy](BTT-Eddy)), or set `eddy: probe_eddy_current NAME` |
| Klipper is still starting: the sensor starts once it is ready | The page asked for data before Klipper finished starting | Nothing: the stream starts by itself once Klipper is ready |
| Eddy (piro_tap) did not start: Invalid ldc1612 id | Wiring, I2C bus name or a dead chip | Check `i2c_mcu`, `i2c_bus` and the cable, then `FIRMWARE_RESTART` |
| the firmware on MCU 'EBB' has no LDC1612 trigger support | The toolboard runs an older Klipper | Update Klipper and flash the toolboard |
| rate stays 400: another program is reading piro_tap | Something else streams the Eddy (e.g. a `dump_ldc1612` client) | Close it; the rate follows the job again |
| piro_tap: no contact found down to Z=… | `trigger_hz` too high or `position_min` too high | Run `PIRO_TAP_CALIBRATE MODE=THRESHOLD`; set `position_min: -2` |
| piro_tap: the pressure passed force_limit_hz | Crash, or the trigger is too slow for the speed | Lower `speed`, check `trigger_hz`, raise `force_limit_hz` only if the mount takes it |
| Bad probe detected. Retrying (1/6)... | Kalico's analysis turned the tap down (the line above it names the code); see the Probe tab | Clean the nozzle hot; `NOZZLE_CLEAN_CHECK` |
| TAP_PULLBACK_TOO_SHORT | Contact broke late in the pullback | `PIRO_TAP_CALIBRATE MODE=TAP_PERFORMANCE`, or raise `pullback_distance` |
| Move out of range: … 416.5 during G28 Z | Fixed in PIRO-TAP of 2026-11-08: the first homing pullback went above `position_max` | Update (`git pull`, `bash install.sh`) and restart |
| INSUFFICIENT_Z_TRAVEL | The probe slowed down before it triggered | Lower `position_min` in `[stepper_z]` (e.g. -2) |
| Probing failed after 7 bad probes | Every retry was bad | Clean the nozzle; check the Probe tab; try `bad_probe_strategy: circle` |
| [piro_tap] needs numpy in Klipper's Python | numpy missing in `~/klippy-env` | `~/klippy-env/bin/pip install numpy` (the installer does this) |
| piro_tap: Z homing: no two touches agreed within 0.010 mm | The slow homing touches scatter | Clean the nozzle, check the mount; `home_tolerance` can be raised |
| SAVE_CONFIG section 'piro_tap' option 'trigger_hz' conflicts with included value | The value (or `pullback_distance`, `decompression_angle` …) is set in `piro_tap.cfg` | Comment it out in `piro_tap.cfg`, then `SAVE_CONFIG` |
| piro_tap: Z was not homed with PIRO-TAP since the restart | `PIRO_TAP_THERMAL_APPLY` before `G28` | Put it after `G28` in PRINT_START |
| [piro_tap] is active in your config: comment it out first | `install.sh --pa` or `--uninstall` with the probe still configured | Comment out `[piro_tap]` and restore your Z endstop first |
| Invalid ldc1612 id | Klipper cannot talk to the chip | Check `i2c_mcu`, `i2c_bus` and the wiring |
| [pa_eddy] and [piro_tap] use the same Eddy chip | Two sections drive one chip | Keep one: `[piro_tap]` (probe and PA) or `[pa_eddy]` (PA only) |
| Eddy reading barely changes when pushing | The coil-to-target gap does not change with nozzle pressure | Check the mount, the target and its distance |
| Eddy reads lower with pressure, sign flipped | Normal on the first run; remembered after | Nothing |
| ... dropped N % of its samples | The sensor's data did not arrive (USB / CAN load, wiring) | Check the connection; a short gap is fine, more than 5 % in one PA value stops the test |

## Asking for help

Export the run (**Export run** in History) and attach the `.palc.json` file. Include the output of
`PA_LOADCELL_DIAG` and the `[pa_loadcell]` section.
