Open Preferences with the settings button in the toolbar (its tooltip says **Preferences**), or **Preferences…** in the [tray menu](System-Tray). Changes apply straight away (two Advanced settings need a restart); there is no Apply or OK button. Sliders take effect when you let go, and number fields when you press Enter or click elsewhere. Press **Escape** to close the window.

Type in **Search settings** at the top (or press **Ctrl+F**) to show only the settings whose name or description contains every word you type. Escape clears the search first, then closes the window.

Preferences are shared by every [session](Sessions) and saved in `preferences.json` in ZestBay's configuration folder (`~/.config/zestbay/` unless you start ZestBay with `--config-dir` or set `ZESTBAY_CONFIG_DIR`). See [Configuration Files](Configuration-Files).

If you started ZestBay with `--no-save` (or `--read-only`), the bottom of the window says so: changes still apply, but they are not saved and are gone the next time you start ZestBay.

The sections below follow the order of the window.

## Session

**Switching saves this session and loads the other.**

This section is a list rather than settings. It works like the session dropdown in the toolbar; see [Sessions](Sessions) for what a session holds.

| Control | What it does |
|---------|--------------|
| **Current:** | The open session and its folder. It reads **Current: opened from a folder** when you started ZestBay with `--session-path`. |
| Switch button (on each other session) | Saves the open session and loads that one. Audio through ZestBay's plugins stops for a few seconds while it switches. |
| Dustbin button (on each other session) | Deletes that session after you confirm. Everything saved in it (plugins, links, rules, layout) is gone for good; presets and preferences are kept. The open session can't be deleted. |
| **New session name** and **Create** | Creates a new, empty session. It does not switch to it; use its switch button for that. |

Good to know:

- When a session manager such as RaySession or NSM runs ZestBay, switching is refused here; switch sessions in the session manager instead. See [Sessions](Sessions#session-managers-raysession-nsm-agordejo).
- On the command line, `--session <name>` (or `--profile`) opens a session for one run, and `--list-sessions` prints them.

## General

| Setting | Default | What it does |
|---------|---------|--------------|
| **Start minimized to tray** | Off | Starts ZestBay with the window hidden. Show it from the tray icon. |
| **Close to tray** | Off | The window's close button hides ZestBay instead of quitting. Quit from the tray menu. |
| **Auto-learn patchbay rules** | On | Creates or updates a [patchbay rule](Patchbay-Rules) whenever you connect or disconnect two ports by hand, so your routing comes back the same next time. Off, rules only change when you edit them yourself. |
| **When a plugin keeps crashing** | Stay silent | What happens to audio routed into a plugin that crashed twice within 30 seconds and is no longer restarted. Choices: **Stay silent**, **Bypass**, **Direct**. |

**When a plugin keeps crashing** in more detail:

- **Stay silent** mutes the audio until the plugin runs again.
- **Bypass** starts the plugin once more with its processing switched off, so audio passes through its node unchanged.
- **Direct** leaves the plugin stopped and connects whatever fed it straight to where its output went, following your patchbay rules.

Bypass and Direct let unprocessed audio through. Keep **Stay silent** when a limiter, gate, noise suppressor or gain plugin is what protects your ears or your stream. See [Plugin Hosting](Plugin-Hosting) for how crash protection works.

Command-line overrides for one run:

- `--hidden` (or `--daemon`) starts with the window hidden, and `--show` starts with it showing, whatever **Start minimized to tray** says.
- `--no-tray` runs without a tray icon. **Start minimized to tray** and **Close to tray** then do nothing, and closing the window quits.
- `--no-rules` starts with the patchbay rules turned off.
- When a session manager runs ZestBay, it decides whether the window starts hidden, and closing the window always hides it.

## Plugin folders

**LV2, CLAP, VST3, VST2 and LADSPA search paths. Changes rescan right away.**

Each plugin format has its own block. While ZestBay rescans, the top of the section shows its progress.

| Setting | Default | What it does |
|---------|---------|--------------|
| **Also search the standard … locations** (switch, one per format) | On | Searches the format's usual folders, such as `~/.lv2` and `/usr/lib/lv2` for LV2. They are listed under the switch, with **(missing)** after any that don't exist. Turn it off to search only your own folders. |
| Your folders | None | Folders you add for that format. A folder that doesn't exist is marked **missing**; the dustbin removes it. |
| **Add a folder** field, **Browse…** and **Add** | | Type a full path (starting with `/` or `~/`) and press **Add**, or pick one with **Browse…**. |

Good to know:

- Folders are searched in this order: command line, your folders, the format's environment variable, then the standard locations. Subfolders are included.
- For LV2, add the folder that contains the `.lv2` bundles, not a bundle itself.
- The environment variables are `LV2_PATH`, `CLAP_PATH`, `VST3_PATH`, `VST_PATH` (VST2) and `LADSPA_PATH`. Folders from them are listed in the block. `LV2_PATH` replaces the standard LV2 locations, so when it is set the switch has no effect for LV2.
- Command-line folders show in the block too, marked as this run only: `--lv2-path`, `--clap-path`, `--vst3-path`, `--vst2-path` (or `--vst-path`) and `--ladspa-path`. Each can be repeated or given as a `a:b:c` list.
- `--no-standard-plugin-paths` turns the standard locations off for one run, and the block says so. `--list-plugin-paths` prints every folder searched and exits.

More in [Installing Plugins](Installing-Plugins#where-to-put-plugins).

## Master volume

**Mark a node as the master volume from its right-click menu. Without one, the default node is used.**

| Setting | Default | What it does |
|---------|---------|--------------|
| **Global volume shortcuts** | Off | Asks the desktop for system-wide Master volume up, down and mute shortcuts. |
| **Show volumes in dB** | Off | Shows volume levels in decibels instead of percent on nodes, in the mixer, in the tray and in the volume pop-up. 100% is 0 dB. Plugin volumes that aren't a gain stay in percent. |
| **Remember hardware volume** | Off | Puts each device's hardware volume (the HW bar) back to the level it last had when the device reconnects or ZestBay starts. |
| **Volume pop-up** | On | Shows the new level on screen when the tray icons, the volume shortcuts or `zbctl master` change a volume. |
| **Reverse tray scroll** | Off | Swaps which way scrolling on the tray icons changes the volume. |
| **Volume step (%)** | 5 | How much one scroll notch, shortcut press or tray step changes the volume. 1 to 25. |
| **Volume step (dB)** | 2 | The step used instead while volumes show in dB. 1 to 12. Stepping below −60 dB goes silent. |

Good to know:

- **Global volume shortcuts** go through the desktop's shortcut portal and suggest the volume keys. Your desktop may already use those keys, so assign them to ZestBay in its shortcut settings. A line under the switch tells you how it went: **Registered with the desktop**, **Waiting for the desktop…**, or **Not available** with the reason. If it's not available, bind your volume keys to `zbctl master +5%`, `zbctl master -5%` and `zbctl master --mute` instead (see [zbctl](zbctl)).
- **Remember hardware volume** helps with headsets and dongles that come back quiet. Turning it on starts from the levels the devices have right now.
- **Volume pop-up** looks like Plasma's own volume display on KDE Plasma, and is a notification on other desktops.
- Trays disagree on which way scrolling is up. ZestBay guesses from your desktop; turn on **Reverse tray scroll** if it feels backwards.

More in [Volume Control](Volume-Control).

## Remote control (OSC)

**Control plugins and volumes over UDP. Links can't be controlled.**

| Setting | Default | What it does |
|---------|---------|--------------|
| **Enable OSC** | Off | Listens for OSC messages. Turning it on or off applies immediately. |
| **UDP port** | 9000 | The port ZestBay listens on. 1024 to 65535. |
| **Accept from other devices** | Off | Listens on the network instead of only on this computer. |

Below the settings is a short list of the OSC addresses ZestBay understands. The full reference is on [OSC Remote Control](OSC-Remote-Control).

Good to know:

- There is no password. With **Accept from other devices** on, anyone who can reach the port can control your plugins and volumes.
- If ZestBay can't listen on the port, for example because another program already uses it, it shows an error.
- `--osc-port <PORT>` turns OSC on at that port for one run, whatever **Enable OSC** and **UDP port** say. **Accept from other devices** still applies.
- `--no-osc` turns OSC off for one run; **Enable OSC** has no effect until you restart without it.

## Appearance

| Setting | Default | What it does |
|---------|---------|--------------|
| **Theme** | System | **System**, **Dark** or **Light**. System follows the desktop's colour scheme. |
| **Palette** | Zest | Colours for the whole app: **Zest**, **Catppuccin**, **Gruvbox**, **Nord**, **Solarized**, then your own themes. Each palette has a dark and a light version, picked by **Theme**. |

**Open themes folder** opens the folder for your own themes (`~/.config/zestbay/themes/`), creating it if needed. Each `.css` file in it appears in the **Palette** menu, and ZestBay reloads it as soon as the file changes. See [Themes](Themes#custom-themes).

## Graph

These change the [graph view](Graph-View).

| Setting | Default | What it does |
|---------|---------|--------------|
| **Graph density** | Normal | How far apart nodes are: **Compact**, **Normal** or **Spacious**. A shortcut for **Node spacing**. |
| **Node spacing** | 20 px | The gap between stacked nodes, 4 to 96 px. Columns are 2.5× as far apart. |
| **Wrap tall columns** | Off | Auto layout splits a column with more nodes than this (1 to 20) into side-by-side columns. |
| **Card density** | Normal | How big the node cards are: **Compact**, **Normal** or **Spacious**. A shortcut for **Card row height**. |
| **Card row height** | 22 px | The height of one port row, 16 to 32 px. The rest of the card follows it. |
| **Wire style** | Curved | How wires are drawn: **Curved**, **Straight**, **Stepped** or **Circuit**. |
| **Moving sound** | Plasma | How sound moving through a wire is drawn: **Plasma**, **Comets**, **Pulse**, **Dots** or **Off**. See [Moving sound](Graph-View#moving-sound). |
| **Scroll wheel** | Zoom | What the scroll wheel does on the canvas: **Zoom** or **Pan**. Hold **Ctrl** to do the other one. |
| **Drag on empty canvas** | Pan | What a left-drag on empty canvas does: **Pan** or **Select** (draw a selection box). Hold **Shift** to do the other one. |
| **Gradient wires** | Off | Audio wires fade from the source node's colour to the destination's. |
| **Show media names** | Off | Shows what a playing stream is, such as the Firefox tab title, next to the app name on stream nodes. |
| **Maximum node width** | 320 px | Nodes widen to fit their names and port names, up to this width. 184 to 640 px. |
| **Snap to grid** | On | Keeps every node on the grid when you drag, place nodes or run Auto layout. |
| **Grid size** | 24 px | Spacing of the grid and its dots, 8 to 96 px. |
| **Snap gap** | 10 px | Space left between nodes when Shift-dragging snaps one above, below or beside another. 0 to 48 px. |

Pixel values are at 100% zoom.

**Densities.** **Graph density** and **Node spacing** set the same value: Compact is 8 px, Normal 20 px and Spacious 40 px. **Card density** and **Card row height** work the same way: Compact is 18 px, Normal 22 px and Spacious 26 px. If you set a pixel value of your own with the slider, none of the three buttons is highlighted.

- **Node spacing** is the room Auto layout and newly placed nodes leave between nodes. With **Snap to grid** on, gaps round up to the grid. Nodes already on the canvas don't move; run Auto layout to re-space them.
- **Card row height** also sets a card's header, footer, padding, pins and width. Text sizes stay the same. Cards that end up overlapping are pushed apart. Compact packs more nodes on screen; Spacious makes ports easier to hit.

**Wrap tall columns** helps when a long stack of apps or devices makes the graph very tall. **Off** keeps every column in one stack.

**Wire style.** **Circuit** uses right angles with rounded corners and gives side-by-side wires their own lanes, which keeps dense graphs readable. See [Wire styles](Graph-View#wire-styles).

**Scroll wheel.** Sideways scrolling (Shift+scroll, a tilting wheel or a touchpad swipe) always pans, and touchpad scrolling pans in both modes: use Ctrl+scroll to zoom. The same switch is in the top bar.

**Drag on empty canvas.** Press **W** on the canvas to switch between Pan and Select. Holding **Space** always pans, and so does a middle-drag.

**Gradient wires.** Set a node's colour from its right-click menu. MIDI and video wires keep their signal colours.

**Maximum node width.** Names that still don't fit end in … and show in full when you hover the title. At the lowest setting nodes keep a fixed width.

**Snap to grid** and **Grid size** are also in the top bar: the grid button toggles snapping, and the button beside it picks a grid size. **Snap gap** is not used while **Snap to grid** is on.

## Timing

**Trade responsiveness against reliability.**

| Setting | Default | Range | What it does |
|---------|---------|-------|--------------|
| **Rule settle time** | 500 ms | 0 to 2000 ms | How long ZestBay waits after the graph stops changing before it applies patchbay rules. |
| **Poll interval** | 100 ms | 16 to 500 ms | How often the UI checks for PipeWire events. |
| **Parameter save debounce** | 1000 ms | 100 to 10 000 ms | How long ZestBay waits after the last plugin parameter change before writing it to disk. |

What they trade off:

- **Rule settle time:** higher is safer on slow hardware; lower makes rules act sooner after something changes.
- **Poll interval:** lower makes the UI smoother and quicker to react, but uses more CPU. [OSC](OSC-Remote-Control) messages are also handled on this timer.
- **Parameter save debounce:** while you move a knob, ZestBay waits for you to stop before saving. Lower saves sooner after a change; higher writes to disk less often.

## Advanced

**Rarely needed; some take effect after a restart.**

| Setting | Default | What it does |
|---------|---------|--------------|
| **Hide unnamed nodes** | On | Leaves out nodes that have no name of their own, such as the level-meter streams pavucontrol creates. |
| **Keep parallel plugins in time** | On | When sound splits through plugins and meets again, delays the quicker route so both arrive together. |
| **Stop devices playing slow and deep** | On | Limits PipeWire's buffer while a USB device in Pro Audio mode is at risk of slowing down and dropping in pitch. |
| **Let idle devices sleep** | Off | Marks effect plugins as passive, so a mic or output linked only through plugins can suspend when nothing else uses it. |
| **Link save debounce** | 2000 ms | How long ZestBay waits after the last link change before saving plugin connections to disk. 100 to 10 000 ms. |
| **PipeWire tick interval** | 10 ms | How often the PipeWire thread checks for pending operations. 1 to 200 ms. Needs a restart. |
| **Plugin operation cooldown** | 50 ms | The minimum gap between heavy operations (adding or removing a plugin). 10 to 1000 ms. Needs a restart. |

Good to know:

- **Keep parallel plugins in time:** some plugins need a moment to work, which puts their sound slightly behind. A single chain is never delayed. See [Plugin Hosting](Plugin-Hosting).
- **Stop devices playing slow and deep:** the limit applies to all audio, and ZestBay undoes it once the risk is gone. See [Plugin Hosting](Plugin-Hosting).
- **Let idle devices sleep:** with it off, chains like mic → effect → headset keep running. It applies to plugins added or reloaded after you change it.
- **PipeWire tick interval:** lower reduces link latency.
- **Plugin operation cooldown:** connecting and disconnecting are always instant; only adding and removing plugins wait for it.

## Reset to defaults

**Reset to defaults** at the bottom of the window puts every preference back to the defaults listed on this page, straight away. That includes your plugin folders, the theme and palette, and the OSC settings. It also turns **Exclusive mode** for [patchbay rules](Patchbay-Rules) back on and brings back any hardware volume bars you hid with **Hide hardware volume**, since those are kept with the preferences too.

It does not touch your sessions, plugins, links, rules or presets.
