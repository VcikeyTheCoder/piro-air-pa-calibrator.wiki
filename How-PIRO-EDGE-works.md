# How PIRO-EDGE works

Every number on this page comes from **Run 7** (Fibreel red PLA, 220 °C, smooth time 25 ms) and from the
plugin's analysis code. The run's load cell reads a push as a negative force; the graphs here show it inverted, so
a push points up.

![Overview](images/fig-overview.png)

- [The idea](#the-idea)
- [The pulses](#the-pulses)
- [Artificial pressure advance](#artificial-pressure-advance)
- [Measuring one pulse](#measuring-one-pulse)
- [One number per PA value](#one-number-per-pa-value)
- [Clean or dip](#clean-or-dip)
- [The search](#the-search)
- [The edge](#the-edge)
- [PIRO-FIT](#piro-fit)
- [Smooth time (no conversion)](#smooth-time-no-conversion)
- [Klipper method](#klipper-method)
- [Speed-up check](#speed-up-check)
- [Uncertainty and grade](#uncertainty-and-grade)
- [How a value travels through the analysis](#how-a-value-travels-through-the-analysis)
- [Limits](#limits)

## The idea

Molten plastic in the nozzle is compressed when the extruder pushes. When the extruder speed changes, the flow
at the nozzle follows with a delay. Pressure advance adds extra filament movement at each speed change to cancel
that delay.

The load cell measures the force of the extruder pushing the filament, which follows the nozzle pressure. After a
**slow-down**:

| PA | Force after the slow-down |
|---|---|
| Too low | Falls slowly, stays **above** the new slow level (lag) |
| Right | Drops straight to the new slow level |
| Too high | Drops **below** the new slow level, then recovers (the pull-back was too large) |

PIRO-EDGE finds the PA where the force starts to dip below the slow level. That is the point where the
compensation stops lagging and starts overshooting.

![Slow-down response](images/fig-fall-curves.png)

## The pulses

Each PA value is one recording: a slow lead-in, then `cycles` fast + slow pulses. Run 7 used the defaults:

![Pulse train](images/fig-pulse-train.png)

| Part | Run 7 | Purpose |
|---|---|---|
| Prime | 20 mm at 12 mm³/s, 1 s rest | Fills the nozzle before the first PA value |
| Rest | 0.3 s | Before every PA value |
| Lead-in | 1.0 s slow | Sets the slow level |
| Fast leg | 12 mm³/s, 0.6 s | The pressure step |
| Slow leg | 1.8 mm³/s, 1.0 s | The edge that is measured |
| Pulses | 6, first skipped | The first pulse starts from rest and is not typical |
| Per PA value | 10.9 s | 6 × (0.6 + 1.0) + lead-in |

All moves are extrude-only at the test position. The nozzle does not move, so the force is not disturbed by
motion. Klipper's own pressure advance does not act on extrude-only moves and is set to 0 during the test.

## Artificial pressure advance

Because Klipper does not apply PA to these moves, the test adds it in the G-code. At every speed-up the extruder
moves an extra `PA × Δspeed` mm; at every slow-down it pulls the same amount back. Each push is spread over the
smooth time and centred on the speed change.

![Artificial PA](images/fig-artificial-pa.png)

| Quantity | Run 7 |
|---|---|
| Filament area | 2.405 mm² (1.75 mm) |
| Slow speed | 1.8 / 2.405 = 0.75 mm/s |
| Fast speed | 12 / 2.405 = 4.99 mm/s |
| Δspeed | 4.24 mm/s |
| Push at PA 0.0885 | 0.0885 × 4.24 = 0.375 mm in 25 ms |
| Push speed | 18 mm/s (must stay under `max_extrude_only_velocity`) |

The push is spread over a window, while Klipper smooths both the speed step and the PA term. This needs a slightly
higher PA for the same effect, see [Smooth time](#smooth-time-no-conversion).

## Measuring one pulse

For every pulse except the first, the force is measured in three windows:

![One pulse](images/fig-one-pulse.png)

| Window | Run 7 timing | Result (PA 0.1, pulse 2) |
|---|---|---|
| Slow level before | 0.30 s to 0.03 s before the speed-up | 220 g |
| Fast level | second part of the fast leg | 774 g |
| Slow level after | second half of the following slow leg | 211 g |

- **Baseline:** a straight line from the slow level before to the slow level after. Slow load cell drift moves
  both ends and cancels.
- **Step:** fast level − slow level after = 564 g. A pulse whose step is below 5 × the noise is ignored.
- **Response:** from 5 ms after the PA window to 300 ms after the slow-down, `(force − baseline) / step`.
- **Dip:** the lowest **40 ms moving mean** of the response. Negative = below the baseline.

The 40 ms mean filters sample noise (13 samples at 323 Hz) while keeping the short dip.

## One number per PA value

The five usable pulses are combined:

| Value | How | Run 7, PA 0.1 |
|---|---|---|
| Response curve | Point-by-point **median** of the five pulses | one curve |
| Dip | Deepest 40 ms of the median curve | −10.8 % |
| Standard error | Spread of the five per-pulse dips / √5 | 0.86 % |
| Noise σ | Detrended noise on the slow level | 4.6 g |
| Signal to noise | Step / σ | 122 |
| Drift | (slow after − slow before) / step | 1 % |

The median keeps one bad pulse from moving the result.

![Pulse dips](images/fig-pulse-dips.png)

Values measured twice are pooled: the dips are averaged weighted by pulse count, the standard errors are combined
and the limit shrinks by √2.

### Noise limit

A dip only counts when it is deeper than the noise could produce:

```
limit = max(3 %, 4 × σ / √(samples in 40 ms × pulses) / step)
```

Run 7 at PA 0.1: `4 × 4.6 / √(13 × 5) / 561 = 0.41 %`. The 3 % minimum applies. Sensors with more noise or
smaller steps get a higher limit automatically.

## Clean or dip

```
dip beyond the limit:  −dip > max(limit, floor)
```

The **floor** comes from PA 0. Without compensation the force cannot overshoot, so a dip at PA 0 is noise from
this printer. If PA 0 dips, `floor = 1.3 × |dip at PA 0| + 1 %`. Run 7's PA 0 stayed 9 % above the line, so the
floor is 0.

| PA | Dip | Verdict |
|---|---|---|
| 0 | +9.2 % | clean (reference) |
| 0.0765 | +2.1 % | clean |
| 0.078 | +2.2 % | clean |
| 0.0885 | +0.2 % | clean |
| 0.0935 | −5.5 % | **dip** |
| 0.1 | −10.8 % | **dip** |

## The search

The test does not sweep a fixed list. It picks each next value from what it has measured so far.

![Search](images/fig-search.png)

### Steps

| Step | Rule |
|---|---|
| 1. Reference | Measure PA 0. Repeat (up to 3 times) if the step size varies more than 35 % between pulses, which means the pressure has not settled. Sets the floor |
| 2. Upper limit | Measure `pa_max`. No dip: add `upper_step` and repeat. Past `pa_limit`: the test fails |
| 3. Estimate | Predict the edge from the dips so far (below). Measure estimate + d, then estimate − d, with d = max(0.004, 10 % of the estimate). Up to 3 rounds; stops when the open range is narrower than max(0.006, 12 % of the estimate) |
| 4. Refine | If the open range is wider than 0.003: measure at 2/3, then 1/3 of it |
| 5. Confirm | The edge fit needs two dipping values near the edge. If there is only one, measure one more above it |
| 6. Repeat | Values whose dip is within ±50 % of the limit are measured again (up to two) and pooled |
| 7. Close | Make sure a clean value sits close below the edge: within max(0.004, 10 % of the first dip). A clean value far below the edge lies on the flat part and would pull the fitted line low |
| 8. Fit | `mode: fit` only: up to two more values so the PIRO-FIT minimum has a tested value on both sides within 0.015 |

Values are rounded to 0.0005 and never measured twice by accident (within 0.0012 counts as tested). The search
stops after 14 PA values.

### Estimate

With one dipping value the edge is estimated with a typical slope of 10 (dip change per 1.0 PA). With two, a line
through the two lowest dips is used (slope accepted between 3 and 40). The estimate is kept at least 15 % inside the
open range.

![Estimate](images/fig-estimate.png)

### Run 7, step by step

| # | Stage | PA | Dip | Open range after | Why this value |
|---|---|---|---|---|---|
| 1 | reference | 0 | +9.2 % | — | Always first |
| 2 | upper | 0.1 | −10.8 % | 0 – 0.1 | `pa_max`; it dips, so no step up |
| 3 | estimate | 0.0935 | −5.5 % | 0 – 0.0935 | Estimate 0.0892, kept inside the range: 0.085. 0.085 + 0.0085 |
| 4 | estimate | 0.0765 | +2.1 % | 0.0765 – 0.0935 | 0.085 − 0.0085 |
| 5 | estimate | 0.078 | +2.2 % | 0.078 – 0.0935 | New estimate 0.0867 from two dips. 0.0867 + 0.0087 = 0.0954 is outside the range, so only 0.0867 − 0.0087 = 0.078 |
| 6 | refine | 0.0885 | +0.2 % | 0.0885 – 0.0935 | Range 0.0155 wide: 2/3 point = 0.0885. The 1/3 point (0.083) is now below the range and skipped |

After step 6 the range is 0.005 wide, two values dip near the edge and no value is a close call, so the search
ends: **6 values, 1:05, 159 mm of filament**.

## The edge

The edge is the first value that dips **with the next one also dipping**. One dip followed by a clean value is
treated as noise.

![Edge](images/fig-edge.png)

| Part | Rule | Run 7 |
|---|---|---|
| Last clean | Value just below the edge | 0.0885 |
| First dip | | 0.0935 |
| Gap | | 0.005 |
| Values in the fit | Last clean + up to 3 dips within first dip + max(0.012, 2 × gap) | 0.0885, 0.0935, 0.1 |
| Weights | 1 / SE², SE at least 0.008 | 15625, 15625, 13521 |
| Line | Weighted least squares | dip = 0.8433 − 9.540 × PA |
| Edge | Where the line crosses 0 | **0.08839** |

Values far above the edge are left out because the response bends there and a straight line would miss the
corner.

### Uncertainty of the edge

The standard error of the zero crossing follows from the fit:

```
var(edge) = (var(a) + edge² · var(b) + 2 · edge · cov(a, b)) / b²
```

| Step | Rule | Run 7 |
|---|---|---|
| From the fit | formula above | 0.000755 |
| Scatter | × χ²/dof when above 1 | χ²/dof = 0.92, unchanged |
| Minimum | max(15 % of the gap, 0.0002) | 0.00075 |
| Range | edge kept between last clean − gap and first dip | inside |
| **Result** | | **± 0.00075** |

## PIRO-FIT

PIRO-FIT is the default mode (`mode: fit`). PIRO-EDGE answers "where does the dip start"; PIRO-FIT answers
"which PA makes the response closest to a perfect square wave". It accepts a little overshoot when that removes
more lag than it adds.

**Shape error.** For every pulse, the settled fast level and the settled slow levels before and after it are taken
from the pulse itself (so slow drift cancels). After the speed-up the force should sit at the fast level, after the
slow-down at the new slow level. The difference, as a fraction of the step, is squared and averaged over 350 ms
after each change. Scoring starts at half the smooth time + 5 ms: inside the smoothing window the speed is still
changing and no PA can make it square.

| PA | Shape error comes from |
|---|---|
| too low | lag: the force arrives late after the speed-up and keeps flowing after the slow-down |
| right | a small, short over- and undershoot balanced against a small slow tail |
| too high | overshoot after the speed-up, a dip after the slow-down |

**Parabola.** The force responds linearly to PA, so the mean square error is exactly a parabola in PA. A parabola
is fitted through every tested PA value (PA 0 left out when three or more others exist) and its lowest point is the
result. One noisy value does not move it much: all values share the fit.

**Search.** After the edge is found, up to two more values are tested so the minimum has a tested value on both
sides within 0.015 (stage *fit* in the search path).

**Uncertainty.** Jackknife: the fit is repeated with each PA value left out once, and the spread of those minima
gives the ±. Grade limits are the same as for the edge.

**No result** when the parabola has no minimum, or when the minimum lies beyond the tested values; the
analysis says which.

Run 42 (240 °C, Klipper method, 30 mm line): edge 0.0596, PIRO-FIT 0.0625.

![PIRO-FIT](images/fig-piro-fit.png)

On a nozzle with one delay (simulation), PIRO-FIT gives exactly the delay with the Klipper method and sits next to
the edge with the push. On real hotends it reads above the edge: they have a fast main delay and a slow tail, and
the fit trades a little overshoot for less tail.

| Run | Material | Method | PIRO-EDGE | PIRO-FIT |
|---|---|---|---|---|
| 13 | Fibreel red 230 °C | push | 0.0744 | 0.0818 |
| 14 | Fibreel red 230 °C | Klipper | 0.0783 | 0.0808 |
| 16 | Fibreel red 230 °C | Klipper | 0.0816 | 0.0832 |
| 22 | second material | Klipper 2000 | 0.0733 | 0.0751 |
| 23 | second material | Klipper 8000 | 0.0740 | 0.0774 |
| 24 | second material | Klipper 3000 | 0.0745 | 0.0760 |
| 42 | test 240 °C | Klipper | 0.0596 | 0.0625 |

With PIRO-FIT the push and the Klipper method agree on the Fibreel (0.0818 between 0.0808 and 0.0832).

`mode: edge` (Settings → Mode and method → **Mode**) makes PIRO-EDGE the result; the other value is always shown below the
result. **Re-analyse** in History can switch an existing run. Runs made before PIRO-FIT keep the edge until
re-analysed.

## Smooth time (no conversion)

Results are reported as measured. Earlier versions converted a push result to Klipper's smoothed PA with the
formula below; with PIRO-FIT the push and the Klipper method agree without it, so it was removed. The section
explains why a push edge reads slightly higher.

The test's push is a block over the smooth time, added on top of an instant speed step. Klipper smooths the speed
step and the PA term with the same window. For a nozzle that responds with a delay τ, the two optimum values are:

```
Klipper:    K = τ
Test:       K_test = τ · x · coth(x),   x = (smooth_time / 2) / τ
```

The plugin solves this for τ and reports K = τ. The uncertainty is scaled by K / K_test.

Why the test needs a bigger number for the same nozzle: Klipper smooths the speed change and the pull-back
together, the test drops the speed in one step and pulls back as one block.

![What the extruder is told](images/fig-push-shapes.png)

The dip starts at a slightly higher number with the test's push:

![Same nozzle, two ways to add PA](images/fig-same-nozzle.png)

Checked against Klipper's own PA code (`kin_extruder.c`, compiled and driven with the test's moves) on a nozzle
with a known delay: the formula turns the push number into exactly the delay.

| Smooth time | Nozzle delay | Test push, raw | Converted | Klipper method |
|---|---|---|---|---|
| 25 ms | 0.0300 | 0.0317 | 0.0300 | 0.0300 |
| 25 ms | 0.0878 | 0.0884 | 0.0878 | 0.0878 |
| 40 ms | 0.0300 | 0.0343 | 0.0300 | 0.0300 |
| 40 ms | 0.0878 | 0.0893 | 0.0878 | 0.0878 |

![Smooth time](images/fig-smooth.png)

| | Run 7 |
|---|---|
| Smooth time | 25 ms (from `[extruder]`) |
| Edge as tested | 0.08839 |
| x | 0.0125 / 0.0878 = 0.142 |
| x · coth(x) | 1.0068 |
| **Klipper PA** | 0.08839 / 1.0068 = **0.0878** |
| Uncertainty | 0.00075 × 0.993 = **0.0007** |

The difference is small at typical values and grows at low PA and long smooth times.

## Klipper method

`method: klipper` (the default; Settings → Mode and method → **Method**) lets Klipper's own pressure advance and
smoothing act. `method: push` applies the PA with the test's own push and no XY motion.

Klipper only applies PA to moves with X/Y motion. The nozzle therefore runs back and forth on a short line along
`move_axis`, centred on the test position:

| | Default (1.75 mm filament) |
|---|---|
| Filament per mm of line | constant, 85 % of `max_extrude_cross_section` (capped at the 0.4 mm nozzle default): 0.226 mm |
| Fast / slow | toolhead speed 22.1 / 3.3 mm/s → 12 / 1.8 mm³/s |
| Line | 16.5 mm: 13.2 mm fast, 3.3 mm slow. `line_length` sets another length (the filament per mm follows), `line_dir` starts it at the test position instead of centring it |
| PA | `SET_PRESSURE_ADVANCE ADVANCE=<value>` before each PA value |
| Speed change | at `test_accel` (5000, capped at `max_accel`) with `MINIMUM_CRUISE_RATIO=0`: a 4 ms ramp |
| Turn of the line | inside the slow leg, 0.4 s after the slow-down: after the dip window, before the slow level is measured |

The filament per mm stays constant because Klipper slows the toolhead when it changes (`instantaneous_corner_velocity`).
Fast and slow come from the toolhead speed, as in a print.

Move times are calculated from the planned trapezoids; the queue is not flushed during a train. Checked against
Klipper's planner (`toolhead.py` lookahead): the times agree within 0.002 ms at 1500 to 5000 mm/s².

Before the first PA value one empty pass checks the load cell noise while moving. Above 2× the still noise the
console shows a warning.

Acceleration, cruise ratio, PA and smooth time are restored after the test.

The rest is the same: pulses, search, dip measurement, edge and grade. Simulated with the same nozzle, both methods
agree:

| Smooth time | Test push (with the old conversion) | Klipper method |
|---|---|---|
| 25 ms | 0.0450 | 0.0448 |
| 40 ms | 0.0451 | 0.0448 |

True value 0.045, mean of 5 runs each.

## Speed-up check

The speed-up edge is measured the same way: too much PA makes the force overshoot the fast level. Its edge is found
with the same rules and compared with the slow-down edge:

| Check | Meaning |
|---|---|
| agrees | Within 2 standard errors |
| higher | Overshoot starts at a higher PA. Normal: the speed-up is less sensitive |
| lower | Overshoot starts below the slow-down edge. Warning, uncertainty widened |
| none | No overshoot in the tested range |

The check never changes the result itself. In Run 7 no value overshoots, so the check is *none*:

![Rise](images/fig-rise.png)

## Uncertainty and grade

```
good:  ± ≤ max(0.0015, 4 % of PA)
fair:  ± ≤ max(0.003,  8 % of PA)
poor:  above
```

Each warning moves the grade one step down.

![Grade](images/fig-grade.png)

Run 7: ± 0.00075 against a good limit of 0.0035, no warnings: **good**.

## How a value travels through the analysis

| Stage | Run 7, around the edge |
|---|---|
| Samples | about 3,550 per PA value at 323 Hz |
| Per pulse | 5 responses → 5 dips (PA 0.0935: −4.6 to −6.3 %) |
| Per PA value | median dip −5.5 % ± 0.29 % |
| Verdict | −5.5 % beyond 3 % → dip |
| Search | 6 values, open range 0.0885 – 0.0935 |
| Fit | 3 values, line crosses 0 at 0.08839 ± 0.00075 |
| Result | PIRO-EDGE 0.0884 ± 0.0008 (Run 7 is from before PIRO-FIT; a new run adds the fit step) |
| Grade | 0.0007 ≤ 0.0035, no warnings → good |

Re-analysing a run (**Re-analyse** in History) repeats every step after the samples, using the stored recordings.
Importing a run re-analyses it with the installed version.

## Limits

| Limit | Effect |
|---|---|
| Shape window | PIRO-FIT scores 350 ms after each speed change; much shorter fast or slow times shrink it |
| Minimum PA | The test cannot resolve PA below half the smooth time (12.5 ms → 0.0125, 40 ms → 0.02). Results there read close to 0 |
| Noise limit 3 % | Dips smaller than 3 % of the step never count |
| Search budget | 14 PA values |
| Temperature | The result is valid for the tested filament and nozzle temperature |

## Credits

The pulse timing, the drift-cancelling baseline and the PA 0 floor rule come from
[OznLab sensor](https://github.com/ozancs/oznlab-sensor). Parts of the pulse idea come from
[KAPAT](https://github.com/vzagranichnyy/KAPAT). Both are GPL-3.0.
