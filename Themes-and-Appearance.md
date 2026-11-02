![Settings → Appearance](images/settings-appearance.png)

## Theme

A theme is a set of 14 colors. Settings → Appearance → Theme shows the main themes as cards; Browse more themes lists every built-in theme, split into Dark and Light, with a search field.

| Theme | Colors |
| --- | --- |
| System (`system`, default) | The colors of the Serpantinum desktop, read from `~/.local/state/serpantinum/qs_colors.json` or `~/.config/serpantinum/qs_colors.json`. Without that file: the Dark palette. |
| A built-in theme | Fixed colors, from `assets/themes/<id>.json`, compiled into Ski |
| A custom theme (`custom:<id>`) | Your own colors, from `~/.local/state/ski/themes/<id>.json` |

### Built-in themes

The value of `theme` in `settings.json` is in backticks.

**Dark:** Andromeda `andromeda`, Ayu Dark `ayu-dark`, Ayu Mirage `ayu-mirage`, Carbonfox `carbonfox`, Catppuccin Frappé `catppuccin-frappe`, Catppuccin Macchiato `catppuccin-macchiato`, Catppuccin Mocha `catppuccin`, Cobalt2 `cobalt2`, Cyberdream `cyberdream`, Dark `dark`, Doom One `doom-one`, Dracula `dracula`, Duskfox `duskfox`, Edge Dark `edge-dark`, Everblush `everblush`, Everforest `everforest`, Flexoki Dark `flexoki-dark`, GitHub Dark `github-dark`, GitHub Dimmed `github-dimmed`, Gruvbox `gruvbox`, Gruvbox Material `gruvbox-material`, Horizon `horizon`, Iceberg `iceberg`, Kanagawa Dragon `kanagawa-dragon`, Kanagawa `kanagawa`, Material Darker `material-darker`, Material Ocean `material-ocean`, Melange `melange-dark`, Mellow `mellow`, Midnight `midnight`, Monokai `monokai`, Monokai Pro `monokai-pro`, Moonfly `moonfly`, Nightfly `nightfly`, Nightfox `nightfox`, Night Owl `night-owl`, Nordfox `nordfox`, Nord `nord`, Ocean `base16-ocean`, Oceanic Next `oceanic-next`, One Dark `onedark`, Oxocarbon `oxocarbon`, Palenight `palenight`, Poimandres `poimandres`, Rosé Pine Moon `rosepine-moon`, Rosé Pine `rosepine`, Solarized Dark `solarized-dark`, Sonokai `sonokai`, Spaceduck `spaceduck`, Synthwave '84 `synthwave84`, Terafox `terafox`, Tokyo Night Moon `tokyonight-moon`, Tokyo Night Storm `tokyonight-storm`, Tokyo Night `tokyonight`, Tomorrow Night `tomorrow-night`, Vesper `vesper`, Zenburn `zenburn`.

**Light:** Ayu Light `ayu-light`, Catppuccin Latte `latte`, Dayfox `dayfox`, Everforest Light `everforest-light`, Flexoki Light `flexoki-light`, GitHub Light `github-light`, Gruvbox Light `gruvbox-light`, Kanagawa Lotus `kanagawa-lotus`, Light `light`, Light Owl `light-owl`, Material Lighter `material-lighter`, Melange Light `melange-light`, Nord Light `nord-light`, One Light `one-light`, PaperColor `papercolor`, Rosé Pine Dawn `rosepine-dawn`, Solarized Light `solarized-light`, Tokyo Night Day `tokyonight-day`, Tomorrow `tomorrow`.

![Several built-in themes](images/themes.png)

## Custom themes

The **+** card (New theme) in Settings → Appearance opens the theme editor:

1. Give the theme a name.
2. Pick a built-in theme to start from, or start from the current colors.
3. Set each color with the picker or as a hex code.
4. Save.

Custom themes are listed after a divider, each with an edit button. Each is one JSON file in `~/.local/state/ski/themes/`, named after the theme: `mine.json` is selected by `"theme": "custom:mine"`.

### Theme file

```json
{
  "name": "Mine", "light": false,
  "base": "#0f0d13", "mantle": "#1c1b20", "crust": "#141318",
  "text": "#e6e1e9", "subtext0": "#cac4cf", "subtext1": "#938f99",
  "surface0": "#201f24", "surface1": "#2b292f", "surface2": "#36343a",
  "accent": "#ccbeff", "peach": "#eeb8cb", "green": "#cac3dc", "red": "#ffb4ab", "yellow": "#f5d76e"
}
```

| Key | Used for |
| --- | --- |
| `name` | The name shown in Settings |
| `light` | `true` for a light theme. Decides the Dark or Light list and text contrast. |
| `base` | Background of the listing |
| `mantle` | Background of the sidebar and header |
| `crust` | Deepest background: borders, shadows |
| `surface0`, `surface1`, `surface2` | Fields, cards, hovered and selected rows, from lowest to highest |
| `text` | Main text |
| `subtext0`, `subtext1` | Secondary text and hints |
| `accent` | Selection, switches, focus ring, folder icons |
| `peach`, `green`, `red`, `yellow` | Status colors: file type icons, Git badges, warnings, errors |

A color that is missing or not in `#rrggbb` form takes the Dark palette's color. A custom theme is drawn exactly as written; built-in themes get their text contrast raised where it is too low.

### Generated themes

Ski watches `~/.local/state/ski/themes/` while it runs. A color generator (matugen, wallust, pywal and others) can write a theme file from a template, and the open windows change colors when the file changes.

## Accent color

Settings → Appearance → Accent color replaces the theme's accent. Theme default keeps the theme's own; the chips offer preset colors; Custom hex color takes any `#rrggbb`. Stored as `accent`.

## Icon style

Settings → Appearance → Icon style decides how folders, file icons and glyphs are drawn: Classic (default), Halloween, Winter, Pixel, Sketch, Glossy, Clay, Origami. Show all icons opens a gallery of every icon in the current style.

## Transparency

Settings → Appearance → Opacity sets how opaque the window is, from 1 to 100 percent. It takes effect where the compositor supports transparent windows.

## Interface size and corners

| Setting | Options |
| --- | --- |
| Size | Compact (85%), Default (100%), Large (115%), Larger (130%). Scales the whole interface, text included. |
| Corners | Square, Soft, Default, Round. The radius of corners of cards, buttons and dialogs. |
| Animations | Off disables transitions and motion. |

## Font

Settings → Appearance → Font lists the installed fonts, with a search field. The default is Adwaita Sans, bundled with Ski. Icons always use the bundled Symbols Nerd Font.

## Language

Settings → General → Language: System default (the language of the desktop, from `LC_ALL`, `LC_MESSAGES` or `LANG`; English when unknown), English, Русский, Deutsch, Español, Français, Tiếng Việt. The interface changes at once.
