ZestBay keeps everything in one folder, `~/.config/zestbay/` (more exactly `$XDG_CONFIG_HOME/zestbay/`). Settings and libraries that every setup uses sit in that folder. Each [session](Sessions) has its own folder under `sessions/<name>/` with everything that makes up that setup. Almost every file is plain JSON you can read in a text editor.

To use another folder, start ZestBay with `--config-dir /path/to/folder`, or set `ZESTBAY_CONFIG_DIR=/path/to/folder`. Everything below then lives in that folder instead.

## The folder at a glance

```text
~/.config/zestbay/
├── preferences.json
├── window.json
├── presets.json
├── preset-files/
├── key_bindings.json
├── hw_volume.json
├── themes/
├── subgraph_templates/
├── extensions/
├── extension-data/
├── extensions.json
├── current_session
└── sessions/
    ├── default/
    │   ├── plugins.json
    │   ├── plugin-state/
    │   ├── links.json
    │   ├── rules.json
    │   ├── rule_backups/
    │   └── …
    └── studio/
        └── …
```

A file only appears once there is something to save in it, so a new setup has fewer files.

## Shared by every session

These sit directly in `~/.config/zestbay/`.

| File | What it holds |
|------|---------------|
| `preferences.json` | Every setting in [Preferences](Preferences): OSC, theme and palette, wire style, timing, plugin folders, **Exclusive mode**, auto-learn and the rest |
| `window.json` | The main window's position and size |
| `presets.json` | Your [plugin presets](Plugin-Presets) (with port names), and which preset each plugin has selected |
| `preset-files/` | The state files that presets hold, one folder per plugin and preset |
| `key_bindings.json` | Keys bound to plugin parameters (see [MIDI and Keyboard Control](MIDI-and-Keyboard-Control)) |
| `hw_volume.json` | The hardware volume levels remembered per device, when **Remember hardware volume** is on (see [Volume Control](Volume-Control)) |
| `themes/` | Your [custom themes](Themes#custom-themes), one `.css` file each |
| `subgraph_templates/` | Saved [subgraph templates](Subgraphs-and-Virtual-Devices#duplicate-a-subgraph-or-save-it-as-a-template), one `.json` file each |
| `extensions/` | Installed [extensions](Extensions), one folder each with an `extension.json` |
| `extension-data/` | Settings and data that extensions keep, one folder per extension (for example the device triggers' `triggers.json`) |
| `extensions.json` | Which extensions are switched on |
| `current_session` | The name of the session that opens when ZestBay starts (see [Sessions](Sessions#which-session-opens-at-start)) |
| `sessions/` | One folder per session |

## In each session folder

These sit in `~/.config/zestbay/sessions/<name>/`, or in the folder you gave with `--session-path`, or in the folder a [session manager](Sessions#session-managers-raysession-nsm-agordejo) gave ZestBay.

| File | What it holds |
|------|---------------|
| `plugins.json` | The plugins you host (LV2, LADSPA, VST2, VST3, CLAP): which plugin, its name, format, parameter values, saved state, port names and whether it is on or bypassed |
| `plugin-state/` | Files that plugins save for themselves, one folder per plugin and instance |
| `links.json` | Saved wires that involve a plugin, a subgraph or a virtual device, and MIDI wires. ZestBay reconnects these when the nodes come back |
| `rules.json` | [Patchbay rules](Patchbay-Rules): connect and block rules, with their patterns, types, port mappings and on/off state |
| `rule_backups/` | [Rule backups](Patchbay-Rules#backups), one `.json` file each, named `<date>_<time>_<name>.json` |
| `default_node.txt` | The [default node](Patchbay-Rules#the-default-node), as its type and name, for example `Sink:Speakers` |
| `subgraphs.json` | [Subgraphs](Subgraphs-and-Virtual-Devices): name, channels, MIDI and device options, member plugins, parent subgraph, whether it is bypassed, and the zoom and position inside each one |
| `virtual_devices.json` | [Virtual devices](Subgraphs-and-Virtual-Devices#virtual-devices): name, type and channels |
| `midi_mappings.json` | MIDI CC and note mappings to plugin parameters |
| `volume.json` | Plugin parameters used as volumes, the master volume node, the nodes with a tray volume icon, and each icon's style, colour and letter |
| `tempo.json` | The [plugin tempo](Plugin-Tempo): BPM, time signature and whether it follows the PipeWire graph |
| `layout.json` | Node positions on the main graph and inside subgraphs |
| `pinned.json` | Pinned nodes |
| `hidden.json` | Hidden nodes |
| `node-style.json` | Per-node colours and the **Connected ports only** setting |
| `docked-meters.json` | Level meters snapped onto a port, and to which side |
| `viewport.json` | Pan and zoom of the main graph |
| `nsm.json` | Whether the window was shown, only when a session manager runs ZestBay |

## Other files you may find

| File | Why it is there |
|------|-----------------|
| `<file>.corrupt-<date>_<time>` | A copy of a file ZestBay couldn't read. See [When a file can't be read](#when-a-file-cant-be-read) |
| `subgraphs.json.pre-upgrade`, `virtual_devices.json.pre-upgrade` | The file as an older ZestBay version wrote it, kept when ZestBay upgraded it. Made once; you can delete it when all is well |
| `plugin-state.moved-<id>` (in the main folder) | Plugin state an older version saved outside the session. It has already been copied into the open session; you can delete it when all is well |
| `.<file>.tmp-<number>` | A file being written. It is renamed into place a moment later |

## How ZestBay saves

- Most changes are saved as you make them, some after a short pause: parameter values wait for **Parameter save debounce** in **Preferences › Timing** (1 second by default), and wires for a couple of seconds after the last change.
- Plugin state is saved about once a minute, and also when you switch sessions, when you quit ZestBay with **Quit** (or **Ctrl+Q**) and when a session manager saves.
- Every file is written to a temporary file first and then renamed into place. A crash or power cut in the middle of a save leaves the old file intact rather than half a file.
- With `--no-save` (or `--read-only`), ZestBay saves nothing during that run. Changes still work, and are gone the next time you start it.

## When a file can't be read

If a file isn't valid JSON (a bad hand edit, say), ZestBay:

1. copies it to `<file>.corrupt-<date>_<time>` in the same folder (the time is UTC),
2. tells you which file it was and where the copy is,
3. starts without what that file held, for example without rules,
4. doesn't save an empty file over the broken one. The first real change you make in that part, such as a new rule, is saved over it.

If it can't even make the copy, it doesn't write that file at all during that run, so the original stays as it is. A file it can't open for another reason (permissions, for example) is also left alone for that run.

To get your data back, fix the JSON in the `.corrupt-…` copy and put it back under the original name while ZestBay isn't running. For rules you can also restore a [backup](Patchbay-Rules#backups).

## Back up your setup

1. Quit ZestBay with **Quit** in the menu or the tray, so plugin state is saved.
2. Copy the whole `~/.config/zestbay/` folder somewhere safe.

To restore it, quit ZestBay, put the folder back, and start ZestBay.

To back up only your rules from inside ZestBay, use **Save backup** in the Patchbay Rules window (see [Patchbay Rules](Patchbay-Rules#backups)).

## Move your setup to another computer

1. Quit ZestBay on both computers.
2. Copy `~/.config/zestbay/` from the old computer to the same place on the new one.
3. Install the same plugins on the new computer.
4. Start ZestBay.

Rules, the default node and saved wires refer to nodes by name. Devices with other names on the new computer won't match; rewire them once and the rules learn the new names. Plugin folders you set in **Preferences › Plugin folders** are in `preferences.json`, so check they exist on the new computer.

## Copy or share one session

A session is self-contained in its folder. Copy `sessions/<name>/` into another computer's `sessions/` folder, or next to itself under another name, and it shows up in the session list. Presets, preferences, themes and templates are not part of it; copy `presets.json` and `preset-files/` or `subgraph_templates/` too if the session needs them. See [Sessions](Sessions#copy-back-up-or-share-a-session).

## Edit files by hand

Quit ZestBay first. While it runs, it keeps its own copy in memory and saves it over your edits. Keep the JSON valid; if it isn't, ZestBay sets the file aside as described above.

## Start clean, or try something safely

| Command | What it does |
|---------|--------------|
| `zestbay --config-dir /tmp/zb-test` | Runs with an empty, separate configuration folder. Your real setup isn't touched |
| `zestbay --no-save` | Runs with your setup, but saves nothing |
| `zestbay --safe-mode` | Starts without loading your saved plugins. They stay in `plugins.json` |
| `zestbay --no-rules` | Starts with patchbay rules off for this run |

See [Troubleshooting](Troubleshooting) for more.
