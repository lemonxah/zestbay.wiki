You can change how ZestBay looks with two settings: a theme mode (dark, light or follow the desktop) and a palette (the colours). Five palettes are built in, and you can add your own as small CSS files, written by hand or generated from your wallpaper by pywal, wallust, matugen and similar tools. Custom themes reload while ZestBay is open, so a new wallpaper restyles it straight away.

## Theme and palette

Both settings are in **Preferences › Appearance** and apply straight away, with no restart.

| Setting | Default | Choices |
|---------|---------|---------|
| **Theme** | System | **System**, **Dark** or **Light** |
| **Palette** | Zest | **Zest**, **Catppuccin**, **Gruvbox**, **Nord**, **Solarized**, then your own themes |

Every palette has a dark and a light version. **Theme** picks which one you see.

### How System decides

With **Theme** set to **System**, ZestBay asks, in this order:

1. The desktop's colour scheme setting, through the XDG desktop portal (`org.freedesktop.appearance` `color-scheme`). "Prefer dark" gives dark, "Prefer light" gives light.
2. If the portal has no preference, Qt's own idea of the colour scheme.
3. If that is unknown too, the brightness of your Qt window colour: a dark window colour gives dark.

ZestBay follows changes to the portal setting while it runs, so switching your desktop between light and dark switches ZestBay too.

If **System** picks the wrong one on your desktop, set **Theme** to **Dark** or **Light**.

### Built-in palettes

| Palette | Accent (dark / light) | Based on |
|---------|-----------------------|----------|
| **Zest** | Lime / olive | ZestBay's own colours |
| **Catppuccin** | Mauve | Mocha (dark) and Latte (light) |
| **Gruvbox** | Green | Gruvbox dark and light |
| **Nord** | Frost blue | Nord |
| **Solarized** | Yellow | Solarized dark and light |

## Custom themes

A custom theme is a `.css` file in ZestBay's themes folder. Each file shows up under **Preferences › Appearance › Palette**, after the built-in ones, named after the file: `wal.css` is listed as "wal".

To make one:

1. Open **Preferences › Appearance** and press **Open themes folder**. The folder is `~/.config/zestbay/themes/` (or `themes` inside the folder you gave `--config-dir`). ZestBay creates it when you open Preferences.
2. Create a file such as `mine.css` with the colours you want to change:

   ```css
   :root {
     --accent: #cba6f7;
     --bg-canvas: #11111b;
     --sig-audio: #89b4fa;
   }
   ```

3. Pick "mine" under **Palette**.
4. Edit and save the file. ZestBay restyles itself within about a second.

Anything your theme leaves out keeps its **Zest** colour for the current mode, so a theme can be as small as one line.

ZestBay checks the themes folder about once a second, while it runs. A new, changed, renamed or removed file is picked up without a restart. If you remove or rename the file you're using, ZestBay shows the Zest colours until you pick another palette or the file comes back.

### What ZestBay reads

ZestBay reads CSS custom properties (`--name: value;`) and nothing else. It is not a full CSS engine:

- Only colours are read. Other properties (fonts, sizes, `display` and so on) are ignored.
- Selectors don't matter, except for picking dark or light (see below). `:root`, `html` or `body` all work.
- `/* comments */` are skipped, and `!important` is ignored.
- Variable names are not case-sensitive: `--base0D` and `--base0d` are the same.

Colour values can be:

| Form | Examples |
|------|----------|
| Hex | `#abc`, `#abcd`, `#aabbcc`, `#aabbccdd` (the last two digits are the alpha) |
| `rgb()` and `rgba()` | `rgb(255, 0, 0)`, `rgba(0, 0, 255, 0.5)`, `rgb(0 0 255 / 50%)`, `rgb(100%, 50%, 0%)` |
| `var()` | `var(--other)`, or `var(--other, #123456)` with a fallback for when `--other` isn't set |

Colour names (`red`), `hsl()` and other colour functions are not understood; a variable with such a value is skipped as if it weren't there. `var()` can point at a variable that points at another one, up to eight steps deep, so you can keep your own colour names:

```css
:root {
  --my-pink: #f5c2e7;
  --accent: var(--my-pink);
  --sig-midi: var(--my-pink);
}
```

### Dark and light

Everything in a plain block such as `:root` applies to both modes. These blocks apply to one mode only, matching the **Theme** setting:

| Dark only | Light only |
|-----------|------------|
| `@media (prefers-color-scheme: dark) { … }` | `@media (prefers-color-scheme: light) { … }` |
| A selector with `.dark`, such as `:root.dark` | A selector with `.light`, such as `:root.light` |
| A selector with `[data-theme="dark"]` | A selector with `[data-theme="light"]` |

Values for one mode win over the plain ones, wherever they are in the file:

```css
:root {
  --accent: #cba6f7;
  --bg-canvas: #11111b;
}
@media (prefers-color-scheme: light) {
  :root {
    --accent: #8839ef;
    --bg-canvas: #dce0e8;
  }
}
```

Here dark mode gets the first two colours, light mode the second two. A theme with no mode blocks looks the same in both modes, so it's a good idea to give at least the backgrounds and text a light version, or keep **Theme** on the mode the file was made for.

### Colour variables

These are all the names ZestBay understands. Each one lists the main places it shows up.

#### Surfaces

| Variable | Colours |
|----------|---------|
| `--bg-canvas` | The graph background, and the dimming behind dialogs |
| `--bg-panel` | Windows and dialogs, the toolbar, the status bar, the graph's side panels and the mixer, the plugin parameter panel |
| `--bg-surface` | Node cards on the graph, and cards in lists and dialogs |
| `--bg-menu` | Menus and pop-ups (light mode tooltips too) |
| `--bg-raised` | Buttons and the view tool buttons |
| `--bg-inset` | Text, search and number fields, and the segmented switches |
| `--bg-hover` | What you hover over: buttons, menu items, list rows, the volume row on a node (dark mode tooltips too) |
| `--bg-subtle` | Buttons in a node's footer, scroll bars, count pills, the track behind level meters |

#### Borders

| Variable | Colours |
|----------|---------|
| `--border-strong` | Most outlines: node cards, buttons, fields, menus, dialogs, sliders, the volume bar track on nodes (dark mode menu separators too) |
| `--border-hairline` | Thin lines inside node cards, and thin dividers (light mode menu separators too) |
| `--border-panel` | The edges of the toolbar and the status bar |
| `--grid-dot` | The dots of the graph grid |

#### Text

| Variable | Colours |
|----------|---------|
| `--text-primary` | Most text, node titles |
| `--text-strong` | The session title in the toolbar |
| `--text-secondary` | Port names on nodes, secondary text in the mixer and parameter lists |
| `--text-icon` | Icons and glyphs |
| `--text-muted` | Labels, hints, descriptions, section titles |
| `--text-disabled` | Disabled items, muted volume bars |
| `--text-on-accent` | Text and icons on accent-coloured buttons, switches and selected items |
| `--text-destructive` | Errors, delete buttons, block rules and blocked wires, the mute icon when muted, the clip colour of level meters |

#### Accent

| Variable | Colours |
|----------|---------|
| `--accent` | Primary buttons, switches that are on, slider fills, focus rings, the outline of a selected or hovered node, highlighted wires, volume bars on nodes and in the mixer |
| `--accent-hover` | Primary buttons while hovered or pressed, links |
| `--accent-alt` | Hardware volume bars on nodes and in the mixer. When not set, it takes the `--cat-hardware` colour |

The faint accent fill behind hovered nodes and the focus ring around fields are made from `--accent` automatically.

#### Wires and pins

| Variable | Colours |
|----------|---------|
| `--sig-audio` | Audio wires and pins, and the Audio dot in the status bar legend |
| `--sig-midi` | MIDI wires and pins, and the MIDI dot in the legend |
| `--sig-video` | Video wires and pins, and the Video dot in the legend |

#### Node kinds

These colour the icon chip in each node's header and the swatches in a node's colour menu, so nodes you coloured by hand follow the palette too. Four of them also tint the format badges in plugin lists: `--cat-virtual` for LV2, `--cat-hardware` for CLAP, `--cat-app` for VST2 and VST3, `--cat-plugin` for LADSPA.

| Variable | Colours |
|----------|---------|
| `--cat-hardware` | Hardware devices (and video devices) |
| `--cat-virtual` | Virtual devices |
| `--cat-app` | App streams |
| `--cat-plugin` | Plugins |
| `--cat-midi` | MIDI nodes |
| `--cat-subgraph` | Subgraphs and their input and output nodes |

### What a theme can't change

Some colours are fixed and don't come from the palette:

- The orange of bypassed plugins.
- The green and yellow parts of level meters (the clip colour is `--text-destructive`, the track is `--bg-subtle`).
- The line colours in the CPU usage graph.
- The text of format badges (LV2, CLAP and so on).
- The ZestBay logo.
- Shadows, and the placeholder text in empty fields.

Fonts, sizes, spacing and corner rounding are not themeable. Plugin windows draw themselves and are not affected by ZestBay's theme.

## Using your desktop's generated colours

A theme file doesn't have to use ZestBay's names. If it defines a terminal-style colour set, ZestBay builds the whole palette from it. Two sets are understood:

- **pywal-style**: `--background`, `--foreground` and `--color0` to `--color15`. This is what pywal writes to `~/.cache/wal/colors.css`, and what wallust can write with a template.
- **base16**: `--base00` to `--base0F`.

A pywal-style set needs a background (`--background`, or else `--color0`) and a foreground (`--foreground`, or else `--color7`, or else `--color15`). A base16 set needs `--base00` and `--base05`. If a file has both sets, base16 is used.

Any of ZestBay's own names in the same file still win over what is built, so you can take a generated set and correct one or two colours:

```css
:root {
  --background: #1d1f21;
  --foreground: #c5c8c6;
  --color1: #cc6666;
  --color2: #b5bd68;
  --color3: #f0c674;
  --color4: #81a2be;
  --color5: #b294bb;
  --color6: #8abeb7;
  --accent: #f0c674;
}
```

### How the palette is built

First the basic colours are picked from the set:

| Colour | pywal-style | base16 |
|--------|-------------|--------|
| Background | `--background` (or `--color0`) | `--base00` |
| Foreground | `--foreground` (or `--color7`, or `--color15`) | `--base05` |
| Red | `--color1` | `--base08` |
| Orange | Halfway between `--color1` and `--color3` | `--base09` (or red) |
| Yellow | `--color3` | `--base0A` |
| Green | `--color2` | `--base0B` |
| Cyan | `--color6` | `--base0C` |
| Blue | `--color4` | `--base0D` |
| Magenta | `--color5` | `--base0E` |

A missing colour takes the foreground. Other entries (`--color8` to `--color14`, `--base01` to `--base04`, `--base06`, `--base07`, `--base0F`) are not used.

Then every ZestBay colour is made from those:

| ZestBay colours | Made from |
|-----------------|-----------|
| `--bg-canvas`, `--bg-inset`, `--text-on-accent` | The background |
| `--bg-panel` | 3% of the way from background to foreground |
| `--bg-surface` | 6% |
| `--bg-menu`, `--bg-raised` | 8% |
| `--bg-hover`, `--border-panel` | 10% |
| `--bg-subtle`, `--border-hairline` | 12% |
| `--border-strong` | 18% |
| `--grid-dot` | 24% |
| `--text-disabled` | 40% |
| `--text-muted` | 58% |
| `--text-secondary` | 72% |
| `--text-icon` | 85% |
| `--text-primary` | The foreground |
| `--text-strong` | The foreground, 30% of the way to white on a dark background or to black on a light one |
| `--text-destructive` | Red |
| `--accent` | Blue |
| `--accent-hover` | Blue, 25% of the way to the foreground |
| `--accent-alt`, `--sig-midi`, `--cat-midi` | Magenta |
| `--sig-audio`, `--cat-hardware` | Cyan |
| `--sig-video`, `--cat-app` | Orange |
| `--cat-virtual` | Blue |
| `--cat-plugin` | Yellow |
| `--cat-subgraph` | Green |

A generated set gives one palette, used in both modes, unless the file has [dark and light blocks](#dark-and-light). Set **Theme** to match it: **Dark** for a dark wallpaper scheme, **Light** for a light one.

### pywal

pywal writes `~/.cache/wal/colors.css` each time it runs. Link it into the themes folder:

```sh
mkdir -p ~/.config/zestbay/themes
ln -s ~/.cache/wal/colors.css ~/.config/zestbay/themes/wal.css
```

Pick "wal" under **Palette**. Every `wal` run restyles ZestBay while it's open.

### wallust

Give wallust a template that writes a pywal-style set into the themes folder. Save this as `~/.config/wallust/templates/zestbay.css`:

```css
:root {
  --background: {{background}};
  --foreground: {{foreground}};
  --color0: {{color0}};
  --color1: {{color1}};
  --color2: {{color2}};
  --color3: {{color3}};
  --color4: {{color4}};
  --color5: {{color5}};
  --color6: {{color6}};
  --color7: {{color7}};
}
```

Add it to the `[templates]` section of `~/.config/wallust/wallust.toml`:

```toml
[templates]
zestbay = { template = "zestbay.css", target = "~/.config/zestbay/themes/wallust.css" }
```

Run wallust once, then pick "wallust" under **Palette**.

### matugen

matugen gives each colour in a dark and a light version, so one template can fill both modes. Save this as `~/.config/matugen/templates/zestbay.css`:

```css
@media (prefers-color-scheme: dark) {
  :root {
    --background: {{colors.surface.dark.hex}};
    --foreground: {{colors.on_surface.dark.hex}};
    --color1: {{colors.error.dark.hex}};
    --color2: {{colors.secondary.dark.hex}};
    --color3: {{colors.tertiary.dark.hex}};
    --color4: {{colors.primary.dark.hex}};
    --color5: {{colors.tertiary.dark.hex}};
    --color6: {{colors.primary.dark.hex}};
  }
}
@media (prefers-color-scheme: light) {
  :root {
    --background: {{colors.surface.light.hex}};
    --foreground: {{colors.on_surface.light.hex}};
    --color1: {{colors.error.light.hex}};
    --color2: {{colors.secondary.light.hex}};
    --color3: {{colors.tertiary.light.hex}};
    --color4: {{colors.primary.light.hex}};
    --color5: {{colors.tertiary.light.hex}};
    --color6: {{colors.primary.light.hex}};
  }
}
```

Add it to `~/.config/matugen/config.toml`:

```toml
[templates.zestbay]
input_path = '~/.config/matugen/templates/zestbay.css'
output_path = '~/.config/zestbay/themes/matugen.css'
```

Run matugen once and pick "matugen" under **Palette**. Every later run restyles ZestBay while it's open, and **Theme** set to **System** picks the matching half.

### base16 tools, stylix and others

Any tool that fills in a template can write a theme. Have it write a `.css` file into the themes folder with either ZestBay's own names, a pywal-style set, or a base16 set. A base16 template looks like this, with the placeholder syntax your tool uses (this is the common base16 one, which leaves out the `#`):

```css
:root {
  --base00: #{{base00-hex}};
  --base05: #{{base05-hex}};
  --base08: #{{base08-hex}};
  --base09: #{{base09-hex}};
  --base0A: #{{base0A-hex}};
  --base0B: #{{base0B-hex}};
  --base0C: #{{base0C-hex}};
  --base0D: #{{base0D-hex}};
  --base0E: #{{base0E-hex}};
}
```

## Limits and troubleshooting

- **The file doesn't show up.** It has to end in `.css` and sit directly in the themes folder, not in a subfolder. Names starting with a dot are skipped. Files larger than 256 KB are skipped, with a warning in the log.
- **A colour doesn't change.** Check the spelling of the variable name and that the value is a hex, `rgb()`, `rgba()` or `var()` colour. A value ZestBay can't read is skipped, and that colour stays at the Zest value (or the generated one).
- **Light mode looks wrong.** Your theme probably only has dark colours. Add a light block, or set **Theme** to **Dark**.
- **Another config folder.** A ZestBay started with `--config-dir DIR` reads its themes from `DIR/themes`.
- **Where it's saved.** The chosen **Theme** and **Palette** are saved with your other [preferences](Preferences); see [Configuration Files](Configuration-Files).
