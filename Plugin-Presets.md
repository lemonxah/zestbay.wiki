A preset is a named snapshot of one plugin's settings. Set a plugin up once, save it as a preset, and from then on every other instance of that plugin, in this session or a later one, can get the same settings from a dropdown instead of you dialling every value in again. Typical uses: several LSP mixers or compressors that should start the same, a favourite EQ curve, or a few alternative setups of one plugin to switch between.

<p align="center">
  <img src="https://raw.githubusercontent.com/lemonxah/zestbay/main/docs/screenshots/presets.png" alt="A plugin card with its preset menu open" width="45%">
</p>

## The preset row

Every plugin card has a preset row above the **On**, **Bypass**, **UI** and **Params** buttons: a dropdown and a **Save** button.

The dropdown shows:

| Label | Meaning |
|---|---|
| *Preset name* | The preset selected on this plugin |
| `★` before the name | That preset is the plugin's [default](#default-preset) |
| `*` after the name | The plugin's settings no longer match the preset. See [Changed settings](#changed-settings) |
| **Preset…** | The plugin has presets, but none is selected on this instance |
| **No presets** | No presets have been saved for this plugin yet |

## Saving a preset

1. Set the plugin up the way you want it, in its own window or in **Params**.
2. Press **Save** on the plugin card. The **Save preset** dialog opens.
3. Type a name in **New preset name**.
4. Press **Save as new preset**, or **Enter**.

The new preset is now selected on that plugin.

In the **Save preset** dialog:

- Typing the name of an existing preset replaces it. The button then reads **Replace preset**, and the dialog says the preset's values will be replaced with the current settings.
- When a preset is already selected, **Update "*name*" with the current settings** overwrites that preset directly, without typing its name.
- Names are trimmed of spaces at the start and end. **Cancel** closes the dialog without saving.

## Applying a preset

1. Add another instance of the plugin, or pick one you already have.
2. Click its preset dropdown.
3. Pick the preset.

All the values are applied at once, and the preset is selected on that plugin. A tick marks the selected preset in the list.

Values are matched to parameters by their symbol where the plugin gives one, and kept inside each parameter's range. Parameters the preset doesn't know keep their current value.

## The dropdown menu

| Entry | What it does |
|---|---|
| *Preset names* | Applies that preset to this plugin. The default has a `★`, the selected one a tick |
| **No presets saved yet** | Shown, greyed out, when the plugin has no presets |
| **New preset (reset to defaults)** | Puts the plugin back to its own defaults, including its saved state, and deselects the preset. Set it up again and press **Save** to make a new one |
| **Changed: …** | Greyed out. Shown when the plugin no longer matches the selected preset. See [Changed settings](#changed-settings) |
| **Set "*name*" as default** | Makes the selected preset the plugin's [default](#default-preset) |
| **Clear default** | Removes the default, so new instances start from the plugin's own defaults again |
| **Delete "*name*"** | Deletes the selected preset straight away, for every instance of the plugin |

## Changed settings

A `*` after the preset name on the card means the plugin's settings no longer match the preset, because you changed a value, moved a mapped MIDI control, or renamed a port.

Open the dropdown to see what changed. The greyed-out **Changed:** line names the first change, and how many more there are, for example **Changed: Channel 1 gain (+2 more)**. Changes to an LV2 plugin's state show as *Plugin state (e.g. channel names)*, and renamed ports as *Port names*.

Then either:

- Press **Save** and pick **Update "*name*" with the current settings** to keep the changes in the preset.
- Pick the preset in the dropdown again to go back to it.

To update every changed preset at once, press **Ctrl+S**. It saves each plugin's current settings into its selected preset, and tells you how many it saved, or *No modified presets to save*.

## Default preset

**Set "*name*" as default** makes a preset the plugin's default. Every new instance of that plugin then starts from it right away, and has it selected. The default is marked with a `★` in the list and on the card.

- **Clear default** undoes it.
- Deleting the default preset also clears the default.
- Plugins restored when ZestBay starts keep their own saved settings, not the default. The default only applies to plugins you add.

## What a preset contains

- All the plugin's parameter values.
- For LV2 plugins, the plugin's saved state too. That is where things that aren't ordinary parameters live, such as the **LSP Mixer's channel names**. Applying a preset whose state differs re-creates the plugin in place (same name, same links), with a brief audio gap.
- For LV2 plugins, files the plugin keeps for its state (written through the LV2 state path features). They are copied into the preset, and into the plugin when the preset is applied.
- The plugin's [port names](Renaming-Nodes-and-Ports).

CLAP, VST3, VST2 and LADSPA presets hold parameter values and port names only, not the plugin's own saved state.

On, Bypass, connections, MIDI mappings and key bindings are not part of a preset.

## Where presets are kept

Presets are kept per plugin, so a preset made for one plugin never shows up on another, and every instance of that plugin shares the same list. They are shared by every [session](Sessions).

| Path | Contents |
|---|---|
| `~/.config/zestbay/presets.json` | All presets, the default of each plugin, and which preset is selected on which plugin |
| `~/.config/zestbay/preset-files/` | State files of LV2 presets |

To use your presets on another machine, copy both. See [Configuration Files](Configuration-Files).

The state files each plugin instance keeps live in its session, under `~/.config/zestbay/sessions/<name>/plugin-state/`. They are not deleted when you remove a plugin.

## From the command line

`zbctl preset` lists a plugin's presets, loads one, or saves the current settings:

```sh
zbctl preset "LSP Mixer x4 Stereo"                     # list its presets
zbctl preset "LSP Mixer x4 Stereo" "Stream mix"        # load one
zbctl preset "LSP Mixer x4 Stereo" "Stream mix" --save # save the current settings as this preset
```

The plugin has to be running. `zbctl plugin show` also lists the presets. See [zbctl](zbctl).
