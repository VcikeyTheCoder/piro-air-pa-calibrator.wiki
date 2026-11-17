# Reading a result

This page walks through the result of **Run 7** (Fibreel red PLA, 220 °C) as it appears in History. For the
reasoning behind each step see [How PIRO-EDGE works](How-PIRO-EDGE-works).

## Result

![Result card](images/ui-answer-area.png)

The label after *Pressure advance* says which rule gave the number: **PIRO-EDGE** (default), **PIRO-FALL** or
**PIRO-AREA**. With dual PA the big number is the **pull** value and the **push** value sits next to it with its
own ± and grade; the command becomes `SET_DUAL_PA PUSH=… PULL=…`. See [Dual PA](How-PIRO-EDGE-works#dual-pa).

![Push and pull](images/ui-answer-dual.png)

 The other rules' values on the same data are shown under the number. With `sensor: both` the
second sensor's own result is shown too, marked *compared, not applied*. The card above is Run 42 as PIRO-AREA; the tables below walk
through Run 7, an edge run.

![Result](images/ui-result.png)

| Item | Run 7 | Meaning |
|---|---|---|
| Pressure advance | **0.0878** | The value for Klipper's `pressure_advance` |
| ± | 0.0007 | Uncertainty: one standard error of the edge |
| Grade | good | From the uncertainty and the warnings (below) |
| Command | `SET_PRESSURE_ADVANCE ADVANCE=0.0878` | **Copy** puts it on the clipboard |
| Set as pick | | Stores the value as your pick for this run |

### Grade

| Grade | Uncertainty | Text | Action |
|---|---|---|---|
| good | ≤ 4 % of PA (min 0.0015) | Ready to use | Use the value |
| fair | ≤ 8 % of PA (min 0.003) | Verify with a print | Use it, check corners on a print |
| poor | above | Low confidence, repeat the test | Read the warnings, change settings, run again |

Each warning lowers the grade by one step.

![Grade scale](images/fig-grade.png)

### Warnings

| Warning | Cause | Fix |
|---|---|---|
| Weak signal (SNR …) | Step small compared to noise | Raise `fast_flow` or `cycles` |
| Baseline drift …% of step | Slow level moves during a pulse | Let the hotend settle; check the load cell mounting |
| One value above the edge; fit not verified | Only one dipping value near the edge | Run again; the search normally adds a second |
| Gap between clean … and dip … | Large gap around the edge | Run again, or lower `upper_step` |
| Rise edge … below the fall edge | Speed-up overshoot starts below the slow-down dip | Check pulse settings and `pressure_advance_smooth_time` |
| Area line not straight (R² …) | PIRO-AREA: the balances bend away from a line, by more than the pulse noise explains | Repeat; check for filament slip |
| One value moves the result by … | PIRO-AREA: leaving one value out moves the result a lot | Run again |
| Pressure still rising at PA 0 … | PIRO-AREA: the nozzle was still filling at the start | Set `prime_steady: 1` |
| Fewer than 2 values within 0.015 … the result | PIRO-AREA: the crossing is not surrounded by tested values | Raise `max_values`, or run again |
| Speed-up and slow-down areas disagree | PIRO-AREA: the two edges alone cross far apart | Check pulse settings and the load cell mounting |
| Push … is outside the tested values (extrapolated) | Dual PA, fall: the speed-up line crosses 0 past the tested values | Use it with care, or run in edge mode |
| Push below pull | Dual PA: the speed-up needs less PA than the slow-down | Check pulse settings; repeat the test |

Run 7 has no warnings.

## Run info

| Item | Run 7 |
|---|---|
| Nozzle | 220 °C at the start of the test |
| Fast flow | 12.0 mm³/s for 0.60 s |
| Slow flow | 1.80 mm³/s for 1.0 s |
| Cycles | 6 (1 skipped) |
| Prime | 20 mm at 12.0 mm³/s (with `prime_steady`: the length used and whether the pressure got steady) |
| Smooth time | 25 ms (`pressure_advance_smooth_time` of the extruder) |
| Duration | 1:05 |
| Filament | 159 mm |

## Analysis

![Analysis steps](images/ui-analysis-steps.png)

| Line | Run 7 | Meaning |
|---|---|---|
| Reference (PA 0) | Min 9 % above baseline | With no PA the force lags: it stays above the baseline after a slow-down. A dip here would be noise and would raise the limit (floor) |
| Upper limit | PA 0.1 dips 11 % | `pa_max` is too much PA: the answer is below 0.1 |
| Estimate | 0.0850 | First estimate from the depth of that dip |
| Refine | 0.0935 dip, 0.0765 clean, 0.078 clean, 0.0885 clean | Values tested around the estimate |
| Edge | Clean 0.0885, dip 0.0935. Line fit (3 values): 0.0884 | Where the dip reaches zero |
| Area line | Crosses 0 at … | PIRO-AREA: where the gap and the overshoot are equal, see below |
| Rise check | No overshoot in range | The speed-up edge gives no second estimate |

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

Each dot is one PA value in the order tested. PIRO-EDGE: teal clean, red dip beyond the noise limit. PIRO-AREA:
teal area below 0, red above 0. The grey band is the
range that can still hold the answer; it narrows with every value. Amber ticks are the estimates, the dashed line
is the result.

Read it left to right: PA 0, then 0.1 (dips), then one value above and one below the estimate, then values that
close the gap. A well-behaved run ends with a teal and a red dot close together around the dashed line.

## Pulse trace

![Pulse trace](images/ui-fig-pulse.png)

One pulse at the first dipping value (PA 0.0935, pulse 2), raw force in grams. Shaded areas are where the levels
are measured: the slow level before, the fast level, the slow level after. The dashed baseline joins the two slow
levels so slow drift cancels. After the slow-down the force goes 6 % of the step below the baseline: too much PA.

Look for a clean rectangle. Spikes, a sloped top or a missing step point to filament slip, a clog or a loose load
cell.

## Slow-down response

![Slow-down response](images/ui-fig-curves.png)

The force after the slow-down as a share of the step, median of all pulses, for the values near the edge. Above 0:
too little PA (the force still lags). Below the red dashed noise limit: too much PA.

In Run 7, 0.078 stays above 0, 0.0885 sits on 0, 0.0935 and 0.1 go below the limit.

## Dip vs PA

![Dip vs PA](images/ui-fig-dips.png)

The dip at every value with ±2 standard errors. The amber line is the weighted fit through the values next to the
edge; where it crosses 0 is the edge, 0.0884. The shaded band is the uncertainty. Values far from the edge are
not drawn ("3 out of view").

A good run has the points close to the line and short error bars.

## Push vs PA

![Push vs PA](images/ui-fig-push.png)

Dual PA only. Edge: the overshoot after the speed-up at every value, the line through the values just past the
corner and where the overshoot starts (the push value). Fall: the speed-up area and its line through 0. The grey
dashed line is the pull value. Hollow points are not in the line.

## All PA values

![All PA values](images/ui-thumbs.png)

One preview per value with its dip. Red border: dip. Click one to open the trace.

## Interpreting unusual results

| What you see | Meaning |
|---|---|
| PA 0 already dips | Noise or vibration; the floor is raised and the result is less sure |
| Upper limit climbs to `pa_limit` without a dip | Filament path problem or very soft filament ("No dip up to …") |
| Search path zig-zags, many values | Noisy dips; check the warnings and the pulse trace |
| Dips not getting deeper with PA | Pulses not reaching the nozzle (slip) |
| Grade poor with "Gap between …" | Run again; the edge was not narrowed enough |
