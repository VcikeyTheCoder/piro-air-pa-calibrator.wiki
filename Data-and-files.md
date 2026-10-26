# Data and files

## Storage

```
~/printer_data/pa_loadcell/
  run_0007/
    meta.json        settings, result, search steps, tags
    seg_000.json     one recording per PA value: times, forces, markers
    seg_001.json
    ...
  themes/
    ocean.json       custom themes
```

| File | Contents |
|---|---|
| `meta.json` | Filament, nozzle temperature, settings, smooth time, per-PA scores, search steps, result, pick, notes |
| `seg_NNN.json` | `t` (s), `f` (g or counts), sample rate, `markers` (slow / fast phases), PA, stage |

Runs from older versions are re-analysed with PIRO-EDGE when first opened.

## Export and import

**Export run** in History downloads one `.palc.json` file with all samples, settings and notes. Run 7 is 358 KB.
**Import run** loads it on any printer with the plugin; it is re-analysed with the installed version and added as
a new run marked *(imported)*.

```json
{
  "format": "pa_loadcell_run",
  "version": 1,
  "exported": "2026-10-26 14:48:43",
  "meta": { "filament": "fibreel(red) PLA", "nozzle_temp": 220.1, "settings": { … }, … },
  "segments": [ { "pa": 0, "stage": "reference", "rate": 323.4, "t": [ … ], "f": [ … ], "markers": [ … ] }, … ]
}
```

Share `.palc.json` files when asking for help: they contain everything needed to see what the test measured.

**Export CSV** in the trace viewer saves one PA value as `time,force`.

## Webhooks

Moonraker JSON-RPC methods, `printer.pa_loadcell.<name>`:

| Name | Use |
|---|---|
| `live` | Live samples and status |
| `info` | Load cell source and state |
| `defaults` | Config values, limits, extruder data |
| `runs` | Run list |
| `run` | One run with analysis |
| `segment` | Samples of one PA value |
| `tag` | Set pick, name, notes |
| `delete` | Delete a run |
| `record_start`, `record_stop`, `mark` | Manual recordings |
| `cancel` | Stop a running test |
| `export` | Run as `.palc.json` data |
| `reanalyze` | Analyse a run again |
| `import_begin`, `import_chunk`, `import_end` | Upload a run in parts |
| `config_save` | Write Settings to `pa_loadcell.cfg` |
| `theme_list`, `theme_save`, `theme_delete` | Custom themes |
