# Themes

Themes change colours and layout only. Every feature works the same in each one. Pick a theme in
**Settings → Appearance**. The choice is stored per browser.

## Built-in themes

| Theme | Layout | Modes |
|---|---|---|
| **PIRO** | Graphite and amber, tabs under the header. Default | Dark, Light |
| **Mainsail** | Sidebar with printer status, like Mainsail | Dark |
| **Fluidd** | Icon rail, like Fluidd | Dark |
| **RatOS** | Zinc and lime, numbered steps, tabs in the header | Dark |
| **Cat** | Catppuccin colours, rounded, a cat on the result | Mocha (dark), Latte (light) |
| **Terminal** | tmux bar, run tree, LazyVim-style dashboard, pixel numbers, status line, Terminus font with glow | Dark (crimson) |

### PIRO

![PIRO dark](images/theme-piro.png)

![PIRO light](images/theme-piro-light.png)

### Mainsail

![Mainsail](images/theme-mainsail.png)

### Fluidd

![Fluidd](images/theme-fluidd.png)

### RatOS

![RatOS](images/theme-ratos.png)

### Cat

![Cat Mocha](images/theme-cat.png)

![Cat Latte](images/theme-cat-light.png)

In the Cat theme the grades read *good kitty*, *okay* and *try again*.

### Terminal

![Terminal](images/theme-terminal.png)

![Terminal, History](images/theme-terminal-history.png)

Built like a tmux + Neovim screen:

| Part | Contents |
|---|---|
| Top bar | Tabs as tmux windows (`1:live 2:pa test …`), clock, printer status |
| Tree | `~/printer_data/prio_edge/pa_auto`: runs with their result (✗ = failed), recordings, themes, config. Click a run to open it |
| Dashboard | Pixel **PIRO-EDGE** logo, menu with keys, last result |
| Windows | Thin borders with the title in the border |
| Results | PA shown in large pixel digits |
| Status line | Mode (IDLE, TESTING, HISTORY …), current path, flows, smooth time, last result |

Keys (outside text fields):

| Key | Action |
|---|---|
| `1` – `5` | Live, PA test, History, Compare, Settings |
| `s` | Start test (asks to confirm) |
| `l` `h` `c` `,` | Live, History, Compare, Settings |
| `t` | Tare (asks to confirm) |
| `q` | Back to Mainsail |

The font is **Terminus** ("Terminus (TTF)" or "Terminess Nerd Font"), then Departure Mono, then any monospace font.
Install Terminus on the computer that opens the page for the full look. The tree is hidden on narrow screens.

## Choosing a theme by URL

```
http://<printer>/loadcell/?theme=mainsail
http://<printer>/loadcell/?theme=cat&mode=light
```

`theme`: `piro`, `mainsail`, `fluidd`, `ratos`, `cat`, `terminal` or a custom theme id. `mode`: `dark` or `light`.

## Custom themes

![Appearance](images/ui-settings.png)

1. Select the theme to start from.
2. **Export current theme** downloads its colours as a `.json` file.
3. Edit the file.
4. **Import theme** loads it. It is stored on the printer and appears under **Custom themes** in every browser.

Custom themes are stored in `~/printer_data/prio_edge/pa_auto/themes/<id>.json`. Files can also be copied there
directly; they appear after a page reload.

### File format

```json
{
  "format": "piro_edge_theme",
  "version": 1,
  "name": "Ocean",
  "author": "vivek",
  "base": "fluidd",
  "mode": "dark",
  "tokens": {
    "accent": "#ff6f61",
    "trace": "#4dd0e1",
    "bg": "#0d1117"
  }
}
```

| Key | Description |
|---|---|
| `format` | Always `piro_edge_theme` |
| `version` | 1 |
| `name` | Shown on the card, max 40 characters. The id is made from it |
| `author` | Optional |
| `base` | Layout: `piro`, `mainsail`, `fluidd`, `ratos`, `cat`, `terminal` |
| `mode` | `dark` or `light` |
| `tokens` | Colours to change. Missing tokens come from the base |

### Tokens

| Token | Used for |
|---|---|
| `bg` | Page background |
| `panel`, `panel2` | Cards, inputs |
| `head` | Header background |
| `ph` | Panel heading background |
| `rule` | Borders, dividers |
| `text`, `dim` | Main and secondary text |
| `accent` | Buttons, selected tab, result value |
| `onaccent` | Text on accent buttons |
| `trace` | Force trace, clean values |
| `fast`, `slow` | Fast and slow phase bands |
| `cmd` | Command line on graphs |
| `good`, `fair`, `bad` | Grades, dips, errors |
| `grid` | Graph grid |
| `radius` | Corner radius, e.g. `8px` |
| `font` | Font list, e.g. `Inter, sans-serif` |

Values may only be colours, sizes and font names. `url(...)` and scripts are refused. Files are limited to 16 KB.

### Messages

| Message | Fix |
|---|---|
| Not a PIRO-EDGE theme file | `format` must be `piro_edge_theme` |
| Theme name missing | Add `name` |
| base must be one of: … | Use a built-in layout name |
| Unknown token '…' | Check the token list above |
| Token '…' value not allowed | Use a colour, size or font name |

A custom theme with the same name as a built-in one gets `-custom` added to its id. **Delete** on its card removes
it from the printer.
