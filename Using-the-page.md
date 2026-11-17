# Using the page

Open **Load Cell** in the Mainsail sidebar, or `http://<printer>/loadcell/`.

## Header

![Header](images/ui-header.png)

| Item | Shows |
|---|---|
| `load_cell_probe` | Load cell section in use. Green dot: streaming |
| `320 Hz` | Measured sample rate |
| Extruder | Actual / target temperature |
| Z | Current Z height |
| Mainsail | Back to Mainsail |
| Settings | [Settings](#settings) tab |

The same status is shown in every theme. Graphs are dragged to pan and scrolled to zoom everywhere on the page.

## Live

![Live](images/ui-live.png)

Load cell force over the last 10 minutes. The large number is the current force; Min, Max, Mean and Noise σ cover
the part of the graph in view.

| Control | Action |
|---|---|
| ⏮ ◀ ▶ ⏭ | Start, back, forward, back to live |
| **Live** | Follow new samples |
| Time window, Y axis | Zoom presets |
| **Command** | Dashed line: commanded flow, scaled to force |
| **PA push** | Commanded flow including the PA push and pull-back |
| Raw / Adjusted | Command at recorded times, or shifted by the measured sensor delay |
| **Inverted** | Flip the graph. Use it when the load cell reads pushes as negative, as on Run 7 |
| **Record** | Save a recording (named with the field next to it) |
| **Mark** | Add a note to the recording |
| **Tare** | Zero the load cell (`LOAD_CELL_TARE`) |
| **Smoothing** | Off, 10, 20, 40 or 80 ms moving average on the graph only. Min, Max, Mean, Noise σ, recordings, tests and probing keep the raw samples. Remembered in this browser |

![Smoothing](images/ui-live-smoothing.png)

## Probe

Shown when `[piro_tap]` is configured (with the probe-only install it is the only tab). The last 200 touches of
the PIRO-TAP probe: position, Z, quality, nozzle temperature and why a touch was not used. Pick one to see its
pressure curve with the fitted lines (approach, press, release, free air) and where the contact broke.
**Newest** follows new touches during a mesh. **Nozzle growth** shows the thermal calibration: measured points
and the predicted line, the coefficient in use, the last homing temperature and the offset applied. See
[PIRO-TAP probe](PIRO-TAP-probe).

## PA test

![PA test](images/ui-test.png)

| Area | Contents |
|---|---|
| Step bar | Reference, Upper limit, Estimate, Refine, Result. The current step is highlighted during a test |
| Live load cell | The pulses as they are extruded |
| Search | Every value tested so far, as on the result page |
| Filament | Name stored with the run |
| PA max | First upper value for this test |
| Last result | The latest test with its `SET_PRESSURE_ADVANCE` command |
| Summary | Expected PA values, duration, filament and fast pulse |
| Requires | Temperature, homing and Z checked before the test |

![Step bar](images/ui-test-steps.png)

![Summary](images/ui-test-summary.png)

The summary turns red when a value cannot work on this printer, for example a fast flow above
`max_extrude_only_velocity`. **Start test** is refused until it is fixed. All other values are in
**Settings → Test defaults**.

## History

![History](images/ui-history.png)

The selected run's result and analysis sit at the top; the run list is below. History opens on the newest run.
Click a run in the list to show it on top; **Collapse** folds the top panel when you only want to browse.
Each part of the analysis is explained in [Reading a result](Reading-a-result).

![Run list](images/ui-history-list.png)

**All / Tests / Recordings** filters the list; the search field matches name, filament and notes.
**Import run** loads a `.palc.json` file and shows it on top. A run cut off by a power loss or restart shows
**Interrupted**.

![All PA values](images/ui-thumbs.png)

Click a value to open its full trace:

![Trace viewer](images/ui-viewer.png)

| Control | Action |
|---|---|
| Full trace / Edges | The whole recording, or every edge overlaid |
| Export CSV | Samples of this PA value as CSV |
| Teal / amber bands | Slow / fast phases |

![Run actions](images/ui-run-actions.png)

| Control | Action |
|---|---|
| Pick | Your own PA choice, shown in the list |
| Name, Notes | Saved with **Save** |
| First pulse | Skip or Use, then **Re-analyse** |
| Export run | Download as `.palc.json` |
| Delete run | Remove from the printer |

## Compare

Press **+** on PA values in History to add them here. Values from different runs can be mixed.

![Compare, rising](images/ui-compare.png)

| Control | Shows |
|---|---|
| Edge response | Average of all edges, scaled 0 to 1 |
| Rising / Falling | Speed-up or slow-down edges |
| Raw trace | The recordings overlaid, aligned at the segment start |
| Clear | Remove all |

The table lists the 10 to 90 % time, the overshoot (rising) or dip (falling), the signal to noise ratio and the
number of edges for each curve.

![Compare, falling](images/ui-compare-falling.png)

In Run 7 the falling edges show the effect PIRO-EDGE measures: at PA 0.1 the force goes 12 % past its final
level before settling (the dip), at 0.0885 it settles without overshooting, at 0.078 it is still lagging.

![Compare, raw](images/ui-compare-raw.png)

## Settings

![Settings](images/ui-settings.png)

| Section | Contents | Stored |
|---|---|---|
| Appearance | Theme, custom themes | Theme per browser; custom themes on the printer |
| Test defaults | Pulses, prime, search limits, method, max filament, PA max | `pa_loadcell.cfg` |
| Positions | Test and park position | `pa_loadcell.cfg` |
| Graphs | Command line colour | Per browser |
| Safety | `min_temp`, `required_z`, `z_tolerance`, `sample_timeout` | Read only |

![Test defaults](images/ui-settings-defaults.png)

**Save** writes changed values to `[pa_loadcell]`. Comments and other sections are kept; the previous file is
saved as `pa_loadcell.cfg.bak-pa_loadcell-ui`. Values are validated first and saving is blocked during a test.
The next test uses the new values without a restart. **Reset** discards unsaved edits.

**Mode and method**: *Mode* picks the algorithm that judges the curve (Edge, the default, Fall or Area); *Dual PA*
also gives the push value from the same pulses (edge and fall); *Max values* limits the PA values of a search in
every mode; *Area window* belongs to fall and area. *Method* picks how each PA value is applied: Push (Klipper's PA without XY, the
default) or Klipper (Klipper's PA on a short XY line). Below the fields: the line the push copies (thickness, accel,
length of a speed change) or, for the Klipper method, the line's length, speeds and thickness. History shows the method of each run
next to the smooth time; **Re-analyse** can switch a run's mode.

![Method](images/ui-settings-method.png)

![Positions](images/ui-settings-positions.png)

![Safety](images/ui-settings-safety.png)

## Phone

<img src="I/ui-phone.png" alt="Phone" width="320">

The page works at phone width. In the RatOS, Cat and Terminal themes the tab row scrolls sideways.
