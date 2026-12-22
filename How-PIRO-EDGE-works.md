# How PIRO-EDGE works

The PIRO-EDGE numbers on this page come from **Run 215** (Fibreel PLA, 225 °C, push, 18.3 mm³/s, accel 10000,
smooth time 20 ms), the PIRO-AREA numbers from **Run 42** (240 °C, 30 mm line), both through the plugin's analysis
code (v0.9.1). The run's load cell reads a push as a negative force; the graphs here show it inverted, so
a push points up.

![Overview](images/fig-overview.png)

- [The idea](#the-idea)
- [The pulses](#the-pulses)
- [The push method](#the-push-method)
- [Measuring one pulse](#measuring-one-pulse)
- [One pair per PA value](#one-pair-per-pa-value)
- [The search](#the-search)
- [The two edges](#the-two-edges)
- [The balanced result and its ±](#the-balanced-result-and-its-)
- [PIRO-FALL](#piro-fall)
- [PIRO-AREA](#piro-area)
- [No conversion](#no-conversion)
- [Klipper method](#klipper-method)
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

After a **speed-up** it is the same the other way round: too little PA and the force arrives late, too much and it
overshoots the fast level.

Three rules turn this into one number (`mode`):

| Mode | Result |
|---|---|
| **PIRO-EDGE balanced** (`edge`, default) | Halfway between the PA where the force starts to dip after the slow-down (fall edge) and where it starts to overshoot after the speed-up (rise edge) |
| **PIRO-FALL** (`fall`) | The PA where the area after the slow-down is 0, see [PIRO-FALL](#piro-fall) |
| **PIRO-AREA** (`area`) | The PA where the gap left after every speed change and the overshoot have the same area, see [PIRO-AREA](#piro-area) |

All three are computed for every run; the result comes from the chosen one and the others are shown under it.

Why both edges: pushing and slowing down do not want exactly the same PA. On Run 215 the dip after the slow-down
starts at 0.0500, the overshoot after the speed-up at 0.0561. Halfway, 0.0530, the PA is as much too high for
slowing down as it is too low for speeding up.

![Slow-down response](images/fig-fall-curves.png)

## The pulses

Each PA value is one recording: a slow lead-in, then `cycles` fast + slow pulses. Run 7 (an older run) used the defaults of its time:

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

For every pulse except the first, on the force smoothed with a **10 ms** moving mean (about 3 samples at 326 Hz):

| Value | Where | How |
|---|---|---|
| Fast level H | 200 to 20 ms before the slow-down | median |
| Slow level before Lp | 250 to 20 ms before the speed-up | median |
| Slow level after Ln | the last 250 to 20 ms of the next slow leg | median |
| Step S | | H − (Lp + Ln) / 2. Its sign also undoes a load cell that reads a push as negative |
| **Dip** | 150 ms after the slow-down | −min(force − Ln) / S. + = the force goes below the slow level (too much PA); − = it is still above it at the end (too little) |
| **Overshoot** | 150 ms after the speed-up | max(force − H) / S. + = it goes above the fast level (too much PA) |

Noise alone makes a min a little low and a max a little high. So the same min and max are also taken on a settled
stretch of the same length (the end of the slow leg, the end of the fast leg) and taken away from the dip and the
overshoot. A noisier sensor then does not pull the edges low.

10 ms, not more: a longer smoothing fills in the start of the dip and the overshoot and moves both edges up
(without the noise correction, 40 ms moved Run 215's fall edge from 0.0491 to 0.0502 and the rise edge from 0.0558
to 0.0566), and it did not make the ± smaller.

## One pair per PA value

The pulses of one PA value give a mean dip and a mean overshoot, each with a standard error from the
pulse-to-pulse spread. Repeats of a value are pooled. Run 215:

| PA | Dip | Overshoot | Pulses |
|---|---|---|---|
| 0 | −16.7 % | −6.9 % | 6 |
| 0.0465 | −5.2 % | −2.3 % | 6 |
| 0.05 | 0.0 % | −2.0 % | 6 |
| 0.053 | +4.7 % | −1.9 % | 12 |
| 0.055 | +6.9 % | −1.9 % | 6 |
| 0.057 | +11.4 % | −1.0 % | 6 |
| 0.059 | +13.4 % | +1.1 % | 6 |
| 0.0725 | +26.0 % | +20.3 % | 6 |
| 0.1 | +48.1 % | +53.6 % | 6 |

The dip grows in a straight line through 0. The overshoot stays flat (about −2 %, the force still arrives a little
late) until about 0.056, then grows.

## The search

The test does not sweep a fixed list. It picks each next value from what it has measured so far.

![Search](https://github.com/VcikeyTheCoder/piro-air-pa-calibrator/raw/main/docs/images/fig-edge-search.png)

*A new-style search on the test printer of the development harness.*

### Steps, PIRO-EDGE balanced

| Step | Rule |
|---|---|
| 1. Reference | Measure PA 0, once. An empty nozzle is filled before it by `prime_steady` (on by default) |
| 2. Upper limit | Measure `pa_max`. Until the force both dips (dip > 0) and overshoots (overshoot > 0.5 %): add `upper_step` and repeat. Past `pa_limit`: the test fails |
| 3. Estimate | Fall edge: the dip line so far. Before there is one: one dipping value stepped back along a typical slope (15 per 1.0 PA), or with only `pa_max`, the fall area crossing − 0.006. Rise edge: the overshoot knee so far, else fall edge + 0.004 |
| 4. Beside the edges | The most needed value first: a dipping value about 0.004 above the fall edge; a clean one about 0.003 below; two that overshoot, 0.003 and 0.007 above the rise edge; a second clean value about 0.006 below and a second dipping one about 0.008 above the fall edge; one flat value below the rise edge. Never closer than 0.003 to a tested value. New estimates, repeat |
| 5. Stop | Nothing missing, or `max_values` (7) PA values tested |

Values are rounded to 0.0005. If every value above 0 dips, the test stops: "Dip already at PA …".

### Steps, PIRO-FALL and PIRO-AREA

PIRO-FALL uses the fall area wherever the table says area balance.

| Step | Rule |
|---|---|
| 1. Reference | Measure PA 0, once. If PA 0's pressure is still rising the result gets a note |
| 2. Upper limit | Measure `pa_max`. Area balance still below 0: add `upper_step` and repeat. Past `pa_limit`: the test fails |
| 3. Estimate | A line through the area balances so far gives the crossing |
| 4. Beside it | Count tested values within 0.015 above and below the crossing. On the side with fewer (the higher side first) measure a value about 0.004 from the crossing for the first one on that side, about 0.010 for the second, never closer than 0.003 to a tested value. New crossing, repeat |
| 5. Stop | Two values on each side within 0.015, or `max_values` (7) different PA values tested |

### Run 215 with the new search

Run 215 was made with the older EDGE search (10 values). Replayed 8 times on its measured curves with pulse noise
added, the new search tests PA 0, 0.1 and five values beside the edges (7 in all) and gives 0.0523 to 0.0534
against the 10-value answer 0.0530. Values below 0.0465 were never measured in Run 215 and are read off a curve
there, so this is a simulation.

## The two edges

![Edge balance](https://github.com/VcikeyTheCoder/piro-air-pa-calibrator/raw/main/docs/images/fig-edge-balanced.png)

**Fall edge.** A straight line through the dips of the values within **0.012** of the edge; the edge is where it
crosses 0. Further out the dip curve bends (it flattens towards PA 0's value below, and grows more slowly above),
so those values are left out. It needs one clean value (dip < 0) and one dipping value. Run 215: values 0.0465 to
0.059, line dip = −0.7535 + 15.08 × PA, **fall edge 0.0500**.

**Rise edge.** The overshoot is flat below the edge and grows in a straight line above it. The fit tries every
knee position (0.0002 apart, then 0.00002 around the best) and keeps the one with the smallest squared error: a
flat level below, a line above. It needs two values that overshoot (> 0.5 %) and one that does not. Run 215: flat
at −2.0 %, then 12.8 % of the step per 0.01 PA, **rise edge 0.0561**.

## The balanced result and its ±

```
result = (fall edge + rise edge) / 2
```

Run 215: (0.0500 + 0.0561) / 2 = **0.0530**.

**±**: every PA value's pulses are drawn again with replacement, 500 times; both edges are fitted on each draw and
the spread of the halfway points is the ±. Run 215: fall edge ± 0.0002, rise edge ± 0.0007, **result ± 0.0004**.

The rise edge is the less sure one: the first small overshoots vary from pulse to pulse and grow slowly. Across 34
recorded runs that have both edges the typical ± was 0.0006 for the fall edge, 0.0026 for the rise edge and 0.0014
for the result. A third value above the rise edge did not help (median ± 0.0007 → 0.0006 in an earlier check on four
runs); more pulses per value would.

| Case | Result |
|---|---|
| Both edges | halfway |
| No rise edge (nothing overshoots in range) | the fall edge, warning "Rise edge not found", grade one step down |
| No fall edge | the rise edge, warning |
| Rise edge more than 0.003 below the fall edge | halfway, a note (it happens with a long smooth time), grade unchanged |
| Neither | no result |

Runs analysed before v0.9.1 are re-scored once when opened (the raw samples are not changed), so their EDGE value
is the balanced one.

## PIRO-FALL

PIRO-FALL (`mode: fall`, the default before v0.9.1) uses the same pulses, the same per-pulse areas and the same
search and line as PIRO-AREA below, with one difference: each pulse's value is its **fall** area alone, the area
after the slow-down. Too little PA leaves the force above its new slow level for a while (a lag, negative);
too much makes it dip below (positive). The answer is where the line through the fall areas crosses 0.

Every run also computes PIRO-AREA (rise + fall) and PIRO-EDGE balanced on the same data; History shows them under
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

| Run | Material | Method | old PIRO-EDGE (v0.9) | PIRO-AREA |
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

`mode: area` or `mode: fall` (Settings → Mode and method → **Mode**) makes that rule the result instead of PIRO-EDGE
balanced; the other values are always shown under the result. **Re-analyse** in History can switch an existing run.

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

## Uncertainty and grade

```
good:  ± ≤ max(0.0015, 4 % of PA)
fair:  ± ≤ max(0.003,  8 % of PA)
poor:  above
```

Each warning moves the grade one step down (notes do not).

![Grade](images/fig-grade.png)

Run 215: ± 0.0004 against a good limit of max(0.0015, 4 % of 0.053) = 0.0021, no warnings: **good**.

## How a value travels through the analysis

| Stage | Run 215, PA 0.053 |
|---|---|
| Samples | 4,068 at 326 Hz |
| Per pulse | 6 pulses (two runs of 0.053 pooled: 12): dips +2.3 to +6.0 %, overshoots −3.2 to −1.1 % |
| Per PA value | dip +4.7 % ± 0.5 %, overshoot −1.9 % ± 0.3 % |
| Search | older EDGE search, 10 values |
| Fall edge | 6 values within 0.012, line crosses 0 at 0.0500 ± 0.0002 |
| Rise edge | knee at 0.0561 ± 0.0007 |
| Result | PIRO-EDGE 0.0530 ± 0.0004 |
| Grade | 0.0004 ≤ 0.0021, no warnings → good |

Re-analysing a run (**Re-analyse** in History) repeats every step after the samples, using the stored recordings.
Importing a run re-analyses it with the installed version.

## Limits

| Limit | Effect |
|---|---|
| Area window | 150 ms after each change, at most 60 % of the leg; much shorter fast or slow times shrink it |
| Minimum PA | The test cannot resolve PA below half the smooth time (12.5 ms → 0.0125, 40 ms → 0.02). Results there read close to 0 |
| Legs | PIRO-EDGE needs a fast leg of at least 0.25 s and a slow leg of at least 0.3 s (defaults 0.6 and 1.0 s) |
| Search budget | `max_values` (7) PA values, every mode |
| Temperature | The result is valid for the tested filament and nozzle temperature |

## Credits

The pulse timing and the drift-cancelling baseline come from
[OznLab sensor](https://github.com/ozancs/oznlab-sensor). Parts of the pulse idea come from
[KAPAT](https://github.com/vzagranichnyy/KAPAT). Both are GPL-3.0.
