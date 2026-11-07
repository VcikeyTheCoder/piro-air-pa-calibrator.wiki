# BTT Eddy as a pressure sensor

PIRO-EDGE can read nozzle pressure from a BTT Eddy (LDC1612 over I2C) instead of, or next to, the load cell.
The Eddy measures distance, not force: mount its coil so the gap to a metal target changes when the nozzle
pressure pushes on the hotend, for example on a flexure. PIRO-EDGE uses the raw frequency in Hz.

## Setup

1. Add the Eddy's I2C section to `pa_loadcell.cfg` (below `[pa_loadcell]`):

   ```
   [pa_eddy]
   i2c_mcu: eddy        # BTT Eddy USB: its own MCU; Eddy Coil: your toolboard
   i2c_bus: i2c0f
   ```

2. Pick the sensor in `[pa_loadcell]`:

   ```
   sensor: eddy         # or both
   primary: load_cell   # with both: whose result is applied
   ```

3. Restart Klipper, then run `LDC_CALIBRATE_DRIVE_CURRENT CHIP=pa_eddy` once and `SAVE_CONFIG`.

`[pa_eddy]` starts Klipper's own LDC1612 driver; it does not make the Eddy a probe. To also probe the bed with
the nozzle, use `[piro_tap]` instead (same I2C options, `eddy: piro_tap`): see [PIRO-TAP probe](PIRO-TAP-probe).
If the same Eddy already is a Klipper eddy probe (`[probe_eddy_current NAME]`), add neither; set
`eddy: probe_eddy_current NAME`. Klipper refuses two of these sections on one chip.

## Sample rate

Klipper reads the LDC1612 at 400 samples per second. `[pa_eddy]` and `[piro_tap]` change the rate per job:

| Job | Option | Default |
|---|---|---|
| PA test | `pa_rate` | 400 |
| Live graph only | `idle_rate` | 100 |
| Probing (`[piro_tap]`) | `probe_rate` | 400 |

A lower rate gives finer steps and less noise per sample (about 6 Hz steps at 100/s, 23 Hz at 400/s), a higher
rate shows faster changes. The chip only changes rate while it is stopped, so the stream restarts for a moment
when a test or a probe starts and ends. The Eddy is only started after Klipper is ready.

## What the plugin does with the reading

| Step | Rule |
|---|---|
| Zero | The value is the change in Hz from a zero point: **Tare** on the Live tab, or the first sample after a restart |
| Sign | During the prime the plugin checks that pushing reads higher than rest. If it reads lower, it flips the sign, says so in the console and remembers it in `sensor_state.json` |
| Too small | If pushing barely changes the reading (less than 3 × the noise or 0.5 Hz), the test stops: check the mount and the target |
| Errors | Samples the chip flags as errors are dropped. More than 5 % missing in one PA value stops the test |

The analysis divides every pulse by its own step, so Hz and grams give the same PA.

## Both sensors

With `sensor: both` every PA value is recorded by both sensors on the same clock. The test is judged and its
search steered by `primary`; the other sensor gets its own full analysis. History shows it under the result:

```
Eddy (compared, not applied): 0.0662 ± 0.0008 good
```

The Live graph draws the second sensor in amber, scaled onto the first one (only for looking at the shapes).

## Things to know

- Eddy frequency drifts with coil temperature. Each pulse is measured against its own slow and fast levels, so
  slow drift cancels; keep the coil out of direct hotend heat.
- A soft mount adds springiness between the nozzle and the sensor. Results stay comparable as long as the
  mount is stiff.
