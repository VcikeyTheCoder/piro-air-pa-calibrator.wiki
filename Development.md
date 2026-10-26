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

run = json.load(open('Run_7.palc.json'))
res = analysis.piro_pick(run['meta']['segments'], run['meta']['smooth_time'])
print(res['pa'], res['unc'], res['grade'])      # 0.0878 0.0007 good
```
