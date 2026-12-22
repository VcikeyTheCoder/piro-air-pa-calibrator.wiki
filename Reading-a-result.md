# Reading a result

This page walks through the result of **Run 215** (Fibreel PLA, 225 °C, PIRO-EDGE balanced) as it appears in
History. For the
reasoning behind each step see [How PIRO-EDGE works](How-PIRO-EDGE-works).

## Result

![Result card](images/ui-answer-area.png)

The label after *Pressure advance* says which rule gave the number: **PIRO-EDGE** (balanced, default),
**PIRO-FALL** or **PIRO-AREA**. The other rules' values on the same data are shown under the number. With `sensor: both` the
second sensor's own result is shown too, marked *compared, not applied*. The card above is Run 42 as PIRO-AREA; the tables below walk
through Run 215.

![Result](images/ui-result.png)

| Item | Run 215 | Meaning |
|---|---|---|
| Pressure advance | **0.053** | The value for Klipper's `pressure_advance` |
| ± | 0.0004 | Uncertainty: one standard deviation of the result over 500 redraws of the pulses |
| Under it | Fall 0.0548 · Area 0.058 | The other rules on the same data |
| Grade | good | From the uncertainty and the warnings (below) |
| Command | `SET_PRESSURE_ADVANCE ADVANCE=0.053` | **Copy** puts it on the clipboard |
| Set as pick | | Stores the value as your pick for this run |

### Grade

| Grade | Uncertainty | Text | Action |
|---|---|---|---|
| good | ≤ 4 % of PA (min 0.0015) | Ready to use | Use the value |
| fair | ≤ 8 % of PA (min 0.003) | Verify with a print | Use it, check corners on a print |
| poor | above | Low confidence, repeat the test | Read the warnings, change settings, run again |

Each warning lowers the grade by one step. Notes are shown but do not.

![Grade scale](images/fig-grade.png)

### Warnings

| Warning | Cause | Fix |
|---|---|---|
| Weak signal (SNR …) | Step small compared to noise | Raise `fast_flow` or `cycles` |
| Baseline drift …% of step | Slow level moves during a pulse | Let the hotend settle; check the load cell mounting |
| Rise edge not found: the result is the fall edge | PIRO-EDGE: fewer than two values overshoot, or none is flat | Run again; raise `max_values` or `pa_max` |
| Fall edge not found: the result is the rise edge | PIRO-EDGE: no clean value, or no dipping value | Run again; check the pulse trace |
| No clean value near the fall edge; line extended | PIRO-EDGE: no value with dip < 0 within 0.012 of the fall edge | Run again |
| Overshoot starts below the dip (note) | PIRO-EDGE: the rise edge is more than 0.003 below the fall edge. Seen with a long smooth time | Nothing; the result is still halfway |
| Area line not straight (R² …) | PIRO-AREA: the balances bend away from a line, by more than the pulse noise explains | Repeat; check for filament slip |
| One value moves the result by … | PIRO-AREA: leaving one value out moves the result a lot | Run again |
| Pressure still rising at PA 0 … (note) | PIRO-FALL / PIRO-AREA: the nozzle was still filling at the start | Set `prime_steady: 1` |
| Fewer than 2 values within 0.015 … the result | PIRO-AREA: the crossing is not surrounded by tested values | Raise `max_values`, or run again |
| Speed-up and slow-down areas disagree (note) | PIRO-AREA: the two areas alone cross far apart | Check pulse settings and the load cell mounting |

Run 215 has no warnings.

## Run info

| Item | Run 215 |
|---|---|
| Nozzle | 225 °C at the start of the test |
| Fast flow | 18.3 mm³/s for 0.60 s |
| Slow flow | 1.80 mm³/s for 1.0 s |
| Cycles | 7 (1 skipped) |
| Prime | 100 mm, steady |
| Smooth time | 20 ms · push |
| Duration | 2:04 |
| Filament | 480 mm |

## Analysis

| Line | Run 215 | Meaning |
|---|---|---|
| Search | 10 values (older PIRO-EDGE search) | A new run lists reference, upper limit and the values beside the edges, each with its dip and overshoot |
| Method | Push, as on a 0.43 mm² line at 10000 mm/s² | How each PA value was applied |
| Fall edge | 0.0500 ± 0.0002, line through 6 values | Where the dip after the slow-down reaches 0 |
| Rise edge | 0.0561 ± 0.0007 | Where the overshoot after the speed-up starts |
| Balanced | 0.053 ± 0.0004 | Halfway: the result |
| Area line | crosses 0 at 0.0580 | PIRO-AREA on the same data, not used |
| Other rules | fall 0.0548, area 0.058 | Not used |

## Edge balance vs PA

![Edge balance](https://github.com/VcikeyTheCoder/piro-air-pa-calibrator/raw/main/docs/images/fig-edge-balanced.png)

Teal dots: the dip after the slow-down at every value, red dots: the overshoot after the speed-up, both in % of the
pressure step with ±2 standard errors (+ = too much PA). The teal line goes through the dips of the values within
0.012 of the fall edge (filled dots); hollow dots are left out. The red line is the overshoot fit: flat, then rising
from the rise edge. Dashed: the two edges. Amber: the result, halfway, with its ± band.

A good run has dips on both sides of 0 close to the teal line, and two or more red dots clearly above the flat part.

## Area balance vs PA

![Area balance](images/ui-fig-area.png)

Each dot is one PA value: the gap (below 0) or overshoot (above 0) after both speed changes, in ms of the full
step, ±2 standard errors. The amber line goes through the values beside the answer (PA 0 and PA max hollow: left out); where it crosses 0 is
the PIRO-AREA result, with its ± band. The teal dashed line is the no-dip edge. Dots close to the line on both sides
of the crossing make a trustworthy result.

## Pulse at the result

![Pulse at the result](images/ui-fig-pulse-area.png)

The speed-up (amber) and slow-down (teal) of the tested value nearest the result, all pulses overlaid, both drawn
from 0 (level before) to 1 (level after). Shaded over the area window: what is summed. The caption gives both areas
and their balance.

## Tolerance narrowing

![Tolerance narrowing](images/ui-fig-narrow.png)

The PIRO-AREA result and its ± after 2, 3, 4 … PA values, in the order tested. It settles as values are added
beside the crossing; the last one (amber) is the result.

## Search path

![Search path](images/ui-fig-path.png)

Each dot is one PA value in the order tested. PIRO-EDGE: teal no dip, red dips after the slow-down. PIRO-AREA:
teal area below 0, red above 0. Amber ticks are the estimate before each value (PIRO-EDGE: halfway between the two
edges so far), the dashed line is the result.

Read it left to right: PA 0, then 0.1, then values beside the edges. A well-behaved run ends with teal and red dots
close together around the dashed line.

## Pulse trace

![Pulse trace](images/ui-fig-pulse.png)

One pulse (pulse 2) of a value near the result, raw force in grams. Shaded areas are where the levels are
measured: the slow level before, the fast level, the slow level after. The dashed baseline joins the two slow
levels so slow drift cancels.

Look for a clean rectangle. Spikes, a sloped top or a missing step point to filament slip, a clog or a loose load
cell.

## All PA values

![All PA values](images/ui-thumbs.png)

One preview per value with its dip and overshoot. Red border: it dips. Click one to open the trace.

## Interpreting unusual results

| What you see | Meaning |
|---|---|
| Every value above 0 dips | "Dip already at PA …": check the load cell and the nozzle |
| Upper limit climbs to `pa_limit` | Filament path problem or very soft filament ("No dip and overshoot up to …") |
| Search path zig-zags, many values | Noisy dips; check the warnings and the pulse trace |
| Dips not getting deeper with PA | Pulses not reaching the nozzle (slip) |
| Grade lower with "Rise edge not found" | Nothing overshoots in range: raise `max_values` or `pa_max` |
