# Venetian Blinds Card

A **tilt-focused** custom card for Home Assistant, designed for venetian (horizontal) blinds. Instead of fiddly sliders, users tap **preset buttons** to snap the slats to common angles.

[![HACS Custom](https://img.shields.io/badge/HACS-Custom-orange.svg)](https://github.com/hacs/integration)
[![Release](https://img.shields.io/github/v/release/Thoky81/ha-venetian-blinds-card)](https://github.com/Thoky81/ha-venetian-blinds-card/releases)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Buy me a beer](https://img.shields.io/badge/Buy%20me%20a%20beer-Ko--fi-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/T6Y62BTXSZ)

[![Open in HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=Thoky81&repository=ha-venetian-blinds-card&category=plugin)

![The three layouts (cards, list, segmented) in a light and a dark theme](images/preview.png)

## Features

- **Three layouts** — pick whichever matches your dashboard style
  - **Cards** — one block per blind, icon + row of preset buttons (premium look)
  - **List** — compact rows with round chip buttons (great for many blinds)
  - **Segmented** — iOS-style segmented control bar (cleanest for 2–4 blinds)
- **Multiple blinds per card** — group all the windows of one room together
- **Configurable presets** — name, count (1–6), and tilt % all editable in the GUI
- **5 customizable colors** — accent / active text / inactive bg / inactive text / title. Accepts hex, rgb, named, or `var(--theme-token)`
- **Responsive** — uses CSS container queries; labels collapse to icons on narrow cards (sidebar dashboards, mobile)
- **Visual editor** — full GUI configuration, no YAML required
- **Tilt-only** — no slider, no open/close noise; just the angles you actually use

## Installation

### Marketplace (Home Assistant 2026.11 and later)

1. **Settings → Marketplace → Add from link** (needs a GitHub account connected in the Marketplace)
2. Paste `https://github.com/Thoky81/ha-venetian-blinds-card` and install **Venetian Blinds Card**
3. Reload the browser page

### HACS (Home Assistant 2026.10 and older)

1. Click **Open in HACS** above, or in HACS → ⋮ → **Custom repositories** add this repository URL with type **Dashboard** (older HACS: **Lovelace**)
2. Install **Venetian Blinds Card**
3. Reload the browser page

### Manual

1. Download `dist/venetian-blinds-card.js`
2. Place it in `<config>/www/community/venetian-blinds-card/`
3. In **Settings → Dashboards → Resources**, add:
   - URL: `/local/community/venetian-blinds-card/venetian-blinds-card.js`
   - Type: **JavaScript Module**

## Requirements

Each blind entity must be a `cover.*` that supports either:
- **`set_cover_tilt_position`** with `current_tilt_position` attribute (most KNX, Shelly 2.5, Zigbee/Z-Wave Venetian motors), **or**
- **`set_cover_position`** with `current_position` attribute (common for ESPHome, MQTT covers, and some local integrations where slat tilt is the only motion and is mapped onto the position axis)

The card auto-detects which one to use. You can override the choice in the editor (Service mode: Auto / Tilt / Position) if needed.

## Configuration

The card has a full visual editor — no YAML needed. For reference, the YAML schema is:

```yaml
type: custom:venetian-blinds-card
title: Living Room                # optional
layout: cards                     # cards | list | segmented (default: cards)
service: auto                     # auto | tilt | position (default: auto)
responsive_breakpoint: 320        # px width below which labels collapse to icons. 0 disables.

# colors — all optional, blank means HA theme. Hex / rgb / named / var() all accepted.
accent_color: ""                  # active button bg, dot, pill (default: var(--primary-color))
active_text_color: ""             # text/icon on the active button (default: var(--text-primary-color))
inactive_background: ""           # inactive button / segmented bar bg (default: var(--secondary-background-color))
inactive_text_color: ""           # inactive button text & status lines (default: var(--secondary-text-color))
title_color: ""                   # card header title (default: var(--ha-card-header-color))
blinds:
  - entity: cover.living_left
    name: Window Left             # optional, falls back to friendly_name
  - entity: cover.living_center
  - entity: cover.living_right
presets:                          # optional, defaults to 4 standard presets. Max 6.
  - name: Up
    tilt: 100
  - name: Open
    tilt: 50
  - name: Shade
    tilt: 25
  - name: Down
    tilt: 0
```

### Position / tilt convention

Both `position` and `tilt_position` in HA use `0–100`. The card treats them as monotonic openness:

| Value | Meaning                       |
|------:|-------------------------------|
|   100 | Up / Open (max light)         |
|    50 | Half open                     |
|    25 | Shaded (most light blocked, slats not fully closed) |
|     0 | Down / Closed                 |

Some hardware inverts this — just set the preset values to whatever matches yours.

### Responsive breakpoint

The card uses **container queries**, not viewport media queries — it responds to its own width. This is critical in dashboards with grid columns, sidebars, or section views, where viewport-based responsive design fails. Below the configured threshold:

- **List**: chips wrap below the blind name
- **Cards**: preset labels disappear, leaving icon-only buttons
- **Segmented**: labels disappear; at very narrow widths the name and status pill stack


## Support
If this saves you time or you just like it, you can buy me a beer 🍺 Thank you!

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/T6Y62BTXSZ)

## License

[MIT](LICENSE)
