# Mainsail mini window

A small read-only monitor of the PA test that sits on the Mainsail dashboard.

![Mini window](images/ui-mini.png)

## Add it

In Mainsail: **Settings → Webcams → Add webcam**

| Field | Value |
|---|---|
| Name | PA test |
| URL Stream | `/loadcell/mini.html` |
| Service | HTML Iframe |

Then place the webcam panel on the dashboard. To see it next to your chamber camera, pick **ALL** in the
Webcam panel's camera menu.

In a small tile (up to about 380 px tall, like a 4:3 tile beside another camera) the page switches to a
compact layout: the steps become dots (names on hover), the numbers sit in one row and the graph takes the
rest. Opened in its own browser tab it uses the full layout.

## What it shows

| Part | Meaning |
|---|---|
| State | Idle, Priming, Measuring 3/7, Analysing, Done, or the last test's failure |
| Bar and steps | Prime, PA 0, Upper, Near values, Result |
| PA now, Value, Estimate | The PA value being measured, its number, the current estimate of the answer |
| Last result | The last finished test: PA ± and grade |
| Graph | The sensor (solid), the extruder command (dotted), PA changes (dashed). **3 s / 5 s / 10 s** sets the window; the choice is remembered in this browser |
| Smoothing | **Raw**, 10, 20 or 40 ms: a moving average on this graph only (tests and probing use the raw samples). Remembered in this browser |

## While probing

With `[piro_tap]`, the window switches to the probe while a probe command runs (and for 15 s after): the tap
number, the last Z, its quality, the Eddy rate and why a tap was repeated. The graph shows the Eddy live.

![Mini window while probing](images/ui-mini-probe.png)

It only reads: nothing on it starts, changes or cancels a test. Mainsail's own **Cancel** waits until
`PA_AUTO` finishes (Klipper runs it as one command); cancel from the PIRO-EDGE page instead.

Mainsail's status line also shows the test (`PA test 3/7: PA 0.0665`) and is cleared when it ends. The print's
progress bar is not touched.

If Moonraker asks for a login, the mini window says so: add your network to `trusted_clients` in
`moonraker.conf`, as for the PIRO-EDGE page.
