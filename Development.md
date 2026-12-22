# Development

## Layout

```
klipper/pa_loadcell/   Klipper module
  __init__.py          commands, webhooks
  testrun.py           test sequence and search
  analysis.py          PIRO-EDGE analysis (no Klipper imports)
  feed.py              load cell stream
  recorder.py          manual recordings
  storage.py           runs, export, import
  settings.py          options and checks
  cfgfile.py           Settings → pa_loadcell.cfg
  themes.py            custom themes
klipper/pa_loadcell.cfg  default config
ui/index.html          the page (single file)
install.sh             installer
tests/                 tests and the offline page
```

## Tests

```bash
python3 tests/test_backend.py                             # module, search, analysis
python3 tests/test_ui_backend.py                          # Settings and theme backend
KLIPPER_DIR=~/klipper python3 tests/test_real_klipper.py  # against Klipper's load cell code
python3 tests/test_safety_eddy.py                         # Eddy path, crash safety
KLIPPER_DIR=~/klipper python3 piro_tap/tests/test_piro_tap.py   # PIRO-TAP: filters, fit, hub, homing, thermal
```

## Offline page

```bash
pip install websockets
python3 tests/harness.py
```

Open `http://127.0.0.1:8080/?ws=127.0.0.1:8765`. The harness runs the real module on a simulated printer with a
melt lag of 0.045 s, so a test there returns about 0.045. `REAL_RUNS=<folder with run_000N>` adds recorded runs
to History.

## Analysing a run in Python

```python
import json, sys
sys.path.insert(0, 'klipper')
from pa_loadcell import analysis

run = json.load(open('Run_215.palc.json'))
m = run['meta']
segs = []                                       # score every PA value from its raw samples
for i, s in enumerate(run['segments']):
    sc = analysis.edge_score(s['t'], s['f'], s['markers'], m.get('smooth_time') or 0.04)
    if sc:
        segs.append({'idx': i, 'pa': s['pa'], 'piro': sc})
res = analysis.run_result(segs, 'edge')         # or 'fall', 'area'
print(res['pa'], res['unc'], res['grade'])      # 0.053 0.0004 good
```
