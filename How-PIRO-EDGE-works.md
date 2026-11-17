# How PIRO-EDGE works

The PIRO-EDGE numbers on this page come from **Run 7** (Fibreel red PLA, 220 °C, smooth time 25 ms), the PIRO-AREA
numbers from **Run 42** (240 °C, 30 mm line), both through the plugin's analysis code. The run's load cell reads a push as a negative force; the graphs here show it inverted, so
a push points up.

![Overview](images/fig-overview.png)

- [The idea](#the-idea)
- [The pulses](#the-pulses)
- [The push method](#the-push-method)
- [Measuring one pulse](#measuring-one-pulse)
- [One number per PA value](#one-number-per-pa-value)
- [Clean or dip](#clean-or-dip)
- [The search](#the-search)
- [The edge](#the-edge)
- [PIRO-AREA](#piro-area)
- [No conversion](#no-conversion)
- [Klipper method](#klipper-method)
- [Speed-up check](#speed-up-check)
- [Dual PA](#dual-pa)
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

Two rules turn this into one number (`mode`):

| Mode | Result |
|---|---|
| **PIRO-AREA** (`area`, default) | The PA where the gap left after every speed change and the overshoot have the same area, see [PIRO-AREA](#piro-area) |
| **PIRO-EDGE** (`edge`) | The PA where the force starts to dip below the slow level after the slow-down |

Both are computed for every run; the result comes from the chosen one and the other is shown under it.

![Slow-down response](images/fig-fall-curves.png)

## The pulses

Each PA value is one recording: a slow lead-in, then `cycles` fast + slow pulses. Run 7 used the defaults:

![Pulse train](images/fig-pulse-train.png)

| Part | Run 7 | Purpose |
|---|---|---|
| Prime | 20 mm at 12 mm³/s, 1 s rest | Fills the nozzle before the first PA value. With `prime_steady: 1` it goes on until the pushing force stops rising, at most `prime_max` |
| Rest | 0.3 s | Before every PA value |
| Lead-in | 1.0 s slow | Sets the slow level |
| Fast leg | 12 mm³/s, 0.6 s | The pressure step |
| Slow leg | 1.8 mm³/s, 1.0 s | The edge that is measured |
| Pulses | 6, first skipped (default now 10) | The first pulse starts from rest and is not typical |
| Per PA value | 10.9 s | 6 × (0.6 + 1.0) + lead-in |

With the push method (default) all moves are extrude-only at the test position. The nozzle does not move, so the
force is not disturbed by motion.

## The push method

`method: push` (default) gives each PA value exactly what Klipper's own pressure advance gives a print move, with
no XY motion. Klipper applies its PA term only to moves with X or Y, so the test carries it in the extrude-only moves
itself:

| Part | What happens |
|---|---|
| Line it copies | Filament per mm from `line_length` (or from `max_extrude_cross_section`), toolhead accel `test_accel` (capped at `max_accel`): a 0.54 mm² line at 4000 mm/s² by default, the same line the [Klipper method](#klipper-method) runs |
| Target | Klipper's unsmoothed extruder position `x(t) + PA · v(t)` on that line |
| Constant speed | one move |
| Speed change | pieces of at most 1 ms through the ramp, each with its filament plus `PA · a · dt` (negative at a high PA after the slow-down: pulled back) |
| Smoothing | Klipper's PA is set to 0.000001 for the test, which keeps Klipper's own smoothing (`pressure_advance_smooth_time`) on. Klipper smooths the pieces exactly as it smooths a print move |
| Timing | Klipper starts and ends every extrude-only move at rest; each piece's speed is picked so it lasts exactly its time |
| Limits | While a train is queued: `max_extrude_only_velocity` / `_accel`, `max_accel` and `minimum_cruise_ratio` lifted (Klipper's planner caps extrude-only moves with them too). The motor only sees the smoothed motion. All put back right after each train |
| Markers | the middle of each ramp, as with the Klipper method |

Simulated with Klipper's extruder code (`kin_extruder.c`), the push and Klipper's own PA on an XY line give the
same motion and the same result at every acceleration and smooth time:

![Push and Klipper](images/fig-push-klipper.png)

The acceleration matters as it does in a print: a higher `test_accel` gives a shorter ramp. Auto PA uses the
slicer's outer wall acceleration for both methods.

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

### Steps, PIRO-FALL and PIRO-AREA

PIRO-FALL uses the fall area wherever the table says area balance.

| Step | Rule |
|---|---|
| 1. Reference | Measure PA 0, once. An empty nozzle is filled before it by `prime_steady` (on by default); if PA 0's pressure is still rising the result gets a warning |
| 2. Upper limit | Measure `pa_max`. Area balance still below 0: add `upper_step` and repeat. Past `pa_limit`: the test fails |
| 3. Estimate | A line through the area balances so far gives the crossing |
| 4. Beside it | Count tested values within 0.015 above and below the crossing. On the side with fewer (the higher side first) measure a value about 0.004 from the crossing for the first one on that side, about 0.010 for the second, never closer than 0.003 to a tested value. New crossing, repeat. The wide spread makes the line surer |
| 5. Stop | Two values on each side within 0.015, or `max_values` (7) different PA values tested |

### Steps, PIRO-EDGE

At most `max_values` (7) different PA values. A repeat of a value already tested does not count. Steps 3 to 5
only measure a new value while one more is left after it: the last one is kept for step 7.

| Step | Rule |
|---|---|
| 1. Reference | Measure PA 0. Repeat (up to 3 times) if the step size varies more than 35 % between pulses, which means the pressure has not settled. Sets the floor |
| 2. Upper limit | Measure `pa_max`. No dip: add `upper_step` and repeat. Past `pa_limit`: the test fails |
| 3. Estimate | Predict the edge from the dips so far (below). Measure estimate + d, then estimate − d, with d = max(0.004, 10 % of the estimate). Up to 3 rounds; stops when the open range is narrower than max(0.006, 12 % of the estimate) |
| 4. Refine | If the open range is wider than 0.003: measure at 2/3, then 1/3 of it |
| 5. Confirm | The edge fit needs two dipping values near the edge. If there is only one, measure one more above it |
| 6. Repeat | Values whose dip is within ±50 % of the limit are measured again (up to two) and pooled |
| 7. Close | Make sure a clean value sits close below the edge: within max(0.004, 10 % of the first dip). A clean value far below the edge lies on the flat part and would pull the fitted line low |

Values are rounded to 0.0005 and never measured twice by accident (within 0.0012 counts as tested). The search
stops at `max_values` PA values, and after 14 measurements in all (repeats included).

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

## PIRO-FALL

PIRO-FALL is the default mode (`mode: fall`). It uses the same pulses, the same per-pulse areas and the same
search and line as PIRO-AREA below, with one difference: each pulse's value is its **fall** area alone, the area
after the slow-down. Too little PA leaves the force above its new slow level for a while (a lag, negative);
too much makes it dip below (positive). The answer is where the line through the fall areas crosses 0.

Every run also computes PIRO-AREA (rise + fall) and PIRO-EDGE on the same data; History shows them under
*Other rules, same data*. On the recorded runs the fall result had the smallest ± and sat 0.001 to 0.002 below
PIRO-AREA.

## PIRO-AREA

PIRO-AREA (`mode: area`). After a speed change the force should step straight to its new
level. Too little PA leaves a **gap**: the force arrives late. Too much PA makes it **overshoot**. PIRO-AREA picks
the PA where the two are equal, after the speed-up and after the slow-down together.

![The rule](images/fig-area-rule.png)

**Per pulse** (every pulse except the first), from that pulse's own levels so slow creep and drift cancel:

| Value | Rule |
|---|---|
| Slow level before | median of the 250 ms before the speed-up, ending 20 ms before it |
| Fast level | median of the last min(200 ms, 35 % of the fast leg), ending 20 ms before the slow-down |
| Slow level after | median of the last 250 ms of the next slow leg |
| Step | fast level − mean of the two slow levels |
| Rise | area between the force and the fast level over `area_window` (0.15 s, at most 60 % of the leg) after the speed-up, in ms of the full step. Below the level: negative |
| Fall | area between the new slow level and the force after the slow-down, the same way. Above the level: negative |
| Balance | rise + fall |

**Per PA value:** the mean balance of its pulses. Repeats are pooled.

**The ±.** Two estimates, the larger is used (at least 0.0003):

| Estimate | How |
|---|---|
| From the line | How far the line could move, given how noisy one value's mean is: the pulse noise of all values pooled, or how far the points miss the line when that is larger. Every value counts the same |
| Bootstrap | The pulses of every value drawn again at random 500 times; the spread of the crossings |

Leaving one value out at a time (jackknife) is not used for the ±: with four values, one noisy value tilts a line through the other three a lot. It is kept as a warning instead (below).

**Result:** near the answer the balance grows in a straight line with PA. A least squares line through the values
tested beside the answer crosses 0 at the result. The two aiming values, PA 0 and `pa_max` (plus any upper steps),
are left out unless one lies within 0.015 of the crossing: far from the answer the balance bends. With fewer than
three values left, and on runs without stored search stages, every value except PA 0 is used.

![Area line](images/fig-area-line.png)

| | Run 42 |
|---|---|
| Values in the line | 0.055, 0.059, 0.063, 0.067, 0.073 (0 and 0.1 left out) |
| Line | R² 0.985 |
| **Crossing** | **0.0659** |
| From the line and the pulse noise | 0.00088 |
| Bootstrap over pulses (500) | 0.00096 |
| **±** | the larger, at least 0.0003: **0.0010** |
| Grade | 0.0010 ≤ max(0.0015, 4 % of 0.0659): **good** |

**Why the aiming values are left out.** At a high wall flow the overshoot grows more slowly at high PA, so the
balance bends away from the line far from the answer. Run 61 (19.8 mm³/s): with PA 0.1 in the line the result was
0.0545 ± 0.0028 (poor, line not straight). Through the four values beside the answer: **0.0542 ± 0.0004**, good.
At 12 mm³/s the balance stays straight and the result hardly changes (Run 47: 0.0650 → 0.0651).

**Warnings** (each one moves the grade one step down):

| Warning | When |
|---|---|
| Area line not straight | R² below 0.95 **and** the points miss the line by more than their own pulse noise explains (χ² above its 99 % limit). A couple of noisy pulses alone do not trigger it |
| One value moves the result by … | leaving a single value out moves the result by more than 2 × ± and more than the good limit: one value decides the answer |
| Pressure still rising at PA 0 | PA 0's pressure step grew more than 35 % across its pulses: the nozzle was still filling. Use `prime_steady` |
| Fewer than 2 values within 0.015 above / below the result | the crossing is not surrounded by tested values |
| Speed-up and slow-down areas disagree | the crossings of the rise alone and the fall alone differ by more than max(0.006, 10 %) |

**No result** with fewer than three PA values, a line that does not rise, or a crossing more than max(0.003, 5 %)
outside the tested values.

**Tolerance narrowing.** The page shows the result and its ± after 2, 3, 4 … values in the order they were tested.
Faded: steps where PA 0 and `pa_max` were still needed for the line:

![Tolerance narrowing](images/fig-area-narrow.png)

| Run | Material | Method | PIRO-EDGE | PIRO-AREA |
|---|---|---|---|---|
| 7 | Fibreel red 220 °C | older push | 0.0884 | 0.0979 |
| 13 | Fibreel red 230 °C | older push | 0.0744 | 0.0863 |
| 14 | Fibreel red 230 °C | Klipper 5000 | 0.0783 | 0.0856 |
| 16 | Fibreel red 230 °C | Klipper 5000 | 0.0816 | 0.0879 |
| 22 | second material | Klipper 2000 | 0.0733 | 0.0794 |
| 23 | second material | Klipper 8000 | 0.0740 | 0.0816 |
| 24 | second material | Klipper 3000 | 0.0745 | 0.0801 |
| 42 | test 240 °C | Klipper 3000 | 0.0596 | **0.0659** |
| 47 | Fibreel silk+ 240 °C | push 3000, 12 mm³/s | 0.0507 | **0.0651** |
| 61 | Fibreel silk+ 240 °C | push 3000, 19.8 mm³/s | 0.0468 | **0.0542** |
| 62 | Fibreel silk+ 240 °C | push 3000, 19.8 mm³/s | 0.0466 | **0.0554** |

Runs 7 to 42 used the edge search, so most have few values above the area crossing; re-analysed as area they get
the warning and a lower grade. A run with `mode: area` places its values around the crossing.

`mode: edge` (Settings → Mode and method → **Mode**) makes PIRO-EDGE the result; the other value is always shown
under the result. **Re-analyse** in History can switch an existing run. Runs made before the mode setting keep the
edge until re-analysed.

## No conversion

Results are reported as measured, for both methods and both modes. The push copies Klipper's own pressure
advance, so its number is Klipper's number.

## Klipper method

`method: klipper` (Settings → Mode and method → **Method**) lets Klipper's own pressure advance act on a real line.
`method: push` (default) gives the same motion to the extruder without XY.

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

The rest is the same: pulses, search, analysis and grade. The turns of the line sit inside the slow legs; the
push has none.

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

## Dual PA

With `dual: 1` (the default) the run gives two values for [dual_pa](https://github.com/VcikeyTheCoder/dual_pa): **pull**, the PA for the
slow-down, and **push**, the PA for the speed-up. The search only aims at the pull value. The push value comes
from the pulses already measured; no PA values are added.

| Mode | Pull | Push |
|---|---|---|
| edge | the edge (no dip after the slow-down) | where the overshoot after the speed-up starts: the [speed-up check](#speed-up-check) edge |
| fall | slow-down area 0 | speed-up area 0: a line through the speed-up area of the values the fall line used |
| area | the balance of both | none: PIRO-AREA averages the two, one value |

Run 117 (Bambu ASA-CF, 280 °C), edge: pull **0.0493**, push **0.0578**.

![Push and pull](images/ui-answer-dual.png)

![Push vs PA](images/ui-fig-push.png)

The push value gets its own ± and grade, with the same limits as the result. It is not used, and push = pull,
when:

- there is no overshoot (edge) or no speed-up area line (fall)
- it is at or below 0, or more than twice or less than half the pull value
- fall: the line crosses 0 more than 0.02 beyond the tested values (closer than that it is used, marked
  *extrapolated*, with a wider ±)

Auto PA (`APPLY=1`) sets push and pull with `SET_DUAL_PA` when `[dual_pa]` is installed and the push grade is
good or fair. Without `[dual_pa]` it sets the pull value with `SET_PRESSURE_ADVANCE` and names the push value in
the console. A test on a printer with `[dual_pa]` puts its push and pull back afterwards (during the test
`SET_PRESSURE_ADVANCE` sets both to the test value, so the pulses see Klipper's own PA).

In fall mode the warning *Speed-up and slow-down areas disagree* is not given: fall judges the slow-down alone,
and a speed-up that needs another PA is what dual PA measures.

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
| Result | PIRO-EDGE 0.0884 ± 0.0008 (Run 7 has no mode stored, so its result stays the edge) |
| Grade | 0.0007 ≤ 0.0035, no warnings → good |

Re-analysing a run (**Re-analyse** in History) repeats every step after the samples, using the stored recordings.
Importing a run re-analyses it with the installed version.

## Limits

| Limit | Effect |
|---|---|
| Area window | 150 ms after each change, at most 60 % of the leg; much shorter fast or slow times shrink it |
| Minimum PA | The test cannot resolve PA below half the smooth time (12.5 ms → 0.0125, 40 ms → 0.02). Results there read close to 0 |
| Noise limit 3 % | Dips smaller than 3 % of the step never count |
| Search budget | `max_values` (7) PA values in every mode; edge: up to 14 measurements with repeats |
| Temperature | The result is valid for the tested filament and nozzle temperature |

## Credits

The pulse timing, the drift-cancelling baseline and the PA 0 floor rule come from
[OznLab sensor](https://github.com/ozancs/oznlab-sensor). Parts of the pulse idea come from
[KAPAT](https://github.com/vzagranichnyy/KAPAT). Both are GPL-3.0.
