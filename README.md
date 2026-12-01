# Lookiyam themes for Obsidian

My [Omarchy](https://omarchy.org/) themes as an Obsidian plugin. Pick one in the plugin settings and the vault uses that palette. This is for a computer that does not run Omarchy, such as a Windows work laptop, where nothing else switches the theme for you.

The colours come from the same `colors.toml` files as [omarchy-lookiyam-themes](https://github.com/lookiyam-94/omarchy-lookiyam-themes), and the four main roles are mapped the same way as [vivaldi-lookiyam-themes](https://github.com/lookiyam-94/vivaldi-lookiyam-themes):

| Obsidian | Omarchy key | Vivaldi field |
| --- | --- | --- |
| Main background | `background` | Background (`colorBg`) |
| Tab bar, title bar, ribbon, status bar | `dark_background` | Tab bar and window (`colorAccentBg`, `colorWindowBg`) |
| Text | `foreground` | Foreground (`colorFg`) |
| Accent, links, focus, text selection | `accent` | Highlight (`colorHighlightBg`) |

Headings, code, borders, and the other interface colours use further keys from that same file (`darker_background`, `lighter_background`, `selection`, `muted`, `blue`, `green`, and the rest). The plugin does not invent new hex values.

## Install

Copy three files into the vault. The folder name has to be `lookiyam-themes`.

1. Open the vault folder in File Explorer.
2. Open `.obsidian`, then `plugins`. Create `plugins` if it is not there.
3. Create a folder named `lookiyam-themes`.
4. Copy `main.js`, `manifest.json`, and `styles.css` from this repository into that folder.
5. In Obsidian, open Settings → Community plugins. Turn Restricted mode off if it is on. Click the reload button, then turn on **Lookiyam Themes**.

`main.js` in this repository is already built, so you do not need Node to install it.

## Use

Open Settings → Lookiyam Themes and pick a theme. Obsidian updates immediately. The choice is still selected after you quit and open Obsidian again.

Every Lookiyam theme is dark, so Obsidian switches to dark mode while one is selected. While a theme is selected, an appearance theme you had installed under Settings → Appearance is turned off, so it does not paint over these colours. It comes back when you pick **None / off**. That option also restores the light or dark mode you were using before.

The status bar shows the theme name while one is selected.

## Themes

Nine dark themes.

| Theme | Accent | Background | Motif |
| --- | --- | --- | --- |
| Bramble | `#c791a9` berry | `#140d12` | Thorned cane with one blackberry |
| Carbon | `#ff861a` vivid orange | `#151719` | Steel hexagons with one hot point |
| Graphite | `#8fbfff` blue | `#191919` | Open "G" ring, honeycomb, night landscapes |
| Harbor | `#d9bd83` pale gold | `#131f33` | Open breakwaters and one harbor light |
| Meridian | `#7cc8ff` sky blue | `#101216` | Triangles with a light at the apex |
| Northline | `#6ee7b7` mint | `#0c1013` | Vertical lines of light, aurora |
| Strata | `#e6b072` amber | `#14120f` | Stacked horizontal layers |
| Umbra | `#a8c8ff` ice blue | `#0d0f14` | Eclipses: crescents, corona, diamond ring |
| Vesper | `#b6a0d6` twilight violet | `#100d15` | Evening star over a setting sun |

## Regenerate

`palettes/<theme-id>/colors.toml` is the input. The generator writes `src/themes.generated.json`, which the plugin bundles, and `styles.css`, which Obsidian loads.

```bash
python3 scripts/generate.py
npm run build
```

Check the result against the Vivaldi theme zips:

```bash
python3 scripts/check_colors.py
```

To build from an Omarchy install instead of the bundled palettes:

```bash
python3 scripts/generate.py --themes ~/.config/omarchy/themes
```

A folder is included when it contains `colors.toml`. To add a theme, put `palettes/<theme-id>/colors.toml` in place and run the generator again. Pass `--themes` more than once to combine directories. `--only umbra graphite` limits the run. `--check` exits with an error if the generated file is out of date.

## Plan

This version:

- Bundles the nine Lookiyam themes above.
- Adds a settings tab with those themes and **None / off**.
- Applies the choice immediately and stores it.
- Sets Obsidian's dark mode from the palette.
- Generates the theme data from `colors.toml`.
- Checks those colours against the Vivaldi themes.
- Builds the plugin on pull requests.

Next:

- A GitHub Actions release workflow that attaches `main.js`, `manifest.json`, and `styles.css` to a release. That is the zip the community plugin list installs.
- Submit the plugin to the Obsidian community plugin directory.
- Rebuild `palettes/` when the themes repository adds or changes a theme.

The palettes belong to the themes repository. This repository repackages them for Obsidian. The plugin and the generator are MIT licensed. Unofficial, and not affiliated with Omarchy or Obsidian.
