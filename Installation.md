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

The installer:

| Step | Result |
|---|---|
| Links the Klipper module | `~/klipper/klippy/extras/pa_loadcell` |
| Installs the config | `~/printer_data/config/pa_loadcell.cfg`, `[include pa_loadcell.cfg]` in `printer.cfg` |
| Installs the auto PA macro | `~/printer_data/config/pa_auto.cfg` (only when missing, never overwritten), `[include pa_auto.cfg]` |
| Detects the load cell | sets `load_cell:` to your `[load_cell]` / `[load_cell_probe]` section |
| Adds the page | **Load Cell** in the Mainsail sidebar, nginx route `/loadcell/` |
| Adds the update entry | Moonraker update manager (Machine page) |
| Restarts | Klipper, Moonraker, nginx |

An existing `pa_loadcell.cfg` keeps its values. New options are added, obsolete ones are commented out.
Backups: `*.bak-pa_loadcell`.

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

`pa_loadcell.cfg` and recorded runs (`~/printer_data/pa_loadcell`) are kept.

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
