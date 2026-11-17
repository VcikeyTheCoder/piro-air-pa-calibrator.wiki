# Installation

## Requirements

| | |
|---|---|
| Klipper | with `[load_cell]` or `[load_cell_probe]` configured |
| Moonraker + Mainsail | standard KIAUH or MainsailOS install |
| Load cell | calibrated (`LOAD_CELL_CALIBRATE`) |

## Install

```bash
cd ~
git clone https://github.com/VcikeyTheCoder/piro-air-pa-calibrator.git
cd piro-air-pa-calibrator && bash install.sh
```

The repository has two parts. The installer asks the first time which to install, and later runs (updates)
keep the choice:

| Command | Installs |
|---|---|
| `bash install.sh --pa` | PA calibrator (PIRO-EDGE) |
| `bash install.sh --probe` | [PIRO-TAP probe](PIRO-TAP-probe) only |
| `bash install.sh --both` | Both |

The choice is stored in `.install_mode` in the repo folder. Running with another option switches: the part you
leave out is unlinked and its include removed (not while its section is still active in your config).

The installer:

| Step | Result |
|---|---|
| Links the Klipper modules | `~/klipper/klippy/extras/piro_eddy.py` (shared Eddy hub), plus `pa_loadcell` and `pa_eddy.py` (PA) and/or `piro_tap` (probe) |
| PIRO-TAP config | `~/printer_data/config/piro_tap.cfg` with `[piro_tap]` commented out, `[include piro_tap.cfg]` |
| Installs the config | `~/printer_data/config/pa_loadcell.cfg`, `[include pa_loadcell.cfg]` in `printer.cfg` |
| Installs the auto PA macro | `~/printer_data/config/pa_auto.cfg` (only when missing, never overwritten), `[include pa_auto.cfg]` |
| Detects the load cell | sets `load_cell:` to your `[load_cell]` / `[load_cell_probe]` section |
| Adds the page | **Load Cell** (or **PIRO-TAP** for the probe only) in the Mainsail sidebar, nginx route `/loadcell/` |
| Adds the update entry | Moonraker update manager (Machine page) |
| Restarts | Klipper, Moonraker, nginx |

An existing `pa_loadcell.cfg` keeps its values. New options are added, obsolete ones are commented out.
Backups: `~/printer_data/prio_edge/backups/` (newest 10 of each file). Add `--lc` for [PIRO-LC load cell homing](PIRO-LC-load-cell-homing).

## First setup

1. Open `pa_loadcell.cfg` and set the positions:
   ```
   test_x: 150
   test_y: 10
   park_x: 10
   park_y: 10
   ```
   `test_x/test_y` is where the nozzle extrudes into the air. Leave room below the nozzle for the strand.
2. Refresh Mainsail (Ctrl+F5). **Load Cell** appears in the sidebar.
3. Run `PA_LOADCELL_DIAG` once. Expect about 320 samples/s.
4. Heat the nozzle, home, move to `required_z` (default 20 mm) and press **Start test** on the PA test tab.

## Update

```bash
cd ~/piro-air-pa-calibrator && git pull && bash install.sh
```

Or press **Update** for `piro-air-pa-calibrator` on Mainsail's Machine page.

## Uninstall

```bash
cd ~/piro-air-pa-calibrator && bash install.sh --uninstall
```

`pa_loadcell.cfg` and recorded runs (`~/printer_data/prio_edge`) are kept.

## Options

Environment variables for non-standard setups, e.g. `KLIPPER_DIR=~/klipper2 bash install.sh`:

| Variable | Default |
|---|---|
| `KLIPPER_DIR` | `~/klipper` |
| `CONFIG_DIR` | `~/printer_data/config` |
| `UI_DIR` | `~/pa_loadcell_ui` (link to the page) |
| `NGINX_SITE` | `/etc/nginx/sites-available/mainsail` |
| `KLIPPER_SERVICE` | detected |
| `MOONRAKER_CONF` | `$CONFIG_DIR/moonraker.conf` |
| `NO_RESTART` | `1` skips service restarts |

The module and the page are symlinks into the repo folder. Keep the folder where it is; `git pull` updates both.
