ZestBay hosts LV2, LADSPA, VST2, VST3 and CLAP plugins itself. Each plugin you add becomes a real PipeWire node, so you can wire it between any app and any device the same way you wire everything else. This page covers adding plugins, the buttons on a plugin card, the plugin windows, crash protection, CPU load and latency. Where plugins come from and how they are found is on [Installing Plugins](Installing-Plugins).

## Supported formats

| Format | Plugin window | Notes |
|---|---|---|
| LV2 | GTK3, X11 or an external window | Plugin state saved with the plugin. See [Supported LV2 extensions](#supported-lv2-extensions) |
| CLAP | Embedded X11 window | |
| VST3 | Embedded X11 window | Linux builds only |
| VST2 | Embedded X11 editor | Native Linux `.so` plugins; Windows plugins through yabridge |
| LADSPA | None | Controls appear in ZestBay's own parameters window |

Every plugin runs in its own process, reports its latency for [latency compensation](#latency-compensation), and can have its parameters mapped to [MIDI and keyboard keys](MIDI-and-Keyboard-Control). Every format except LADSPA follows the shared [plugin tempo](Plugin-Tempo). Format-specific limits are listed on [Installing Plugins](Installing-Plugins#format-notes).

## Adding a plugin

<p align="center">
  <img src="https://raw.githubusercontent.com/lemonxah/zestbay/main/docs/screenshots/add-plugin.png" alt="The Add plugin window" width="80%">
</p>

1. Open the **Add plugin** window in one of two ways:
   - Click **Add plugin** in the toolbar. The plugin lands in the middle of the view.
   - Right-click an empty part of the canvas and pick **Add plugin…**. The plugin lands where you right-clicked, or in the nearest free place, and keeps a ring around it until you move or use it.
2. Start typing. The search box has focus as soon as the window opens.
3. Pick the plugin: double-click it, click its **Add** button, or highlight it and press **Enter**.

The window closes and the plugin appears on the canvas, switched on and ready to wire. Then:

- Drag a wire from an app or device into the plugin's inputs, and from its outputs to where the sound should go. Or drag the plugin onto an existing wire to insert it into that connection (see [Graph View](Graph-View)).
- If you already have a plugin with the same name, the new one is called `Name #2`, `Name #3` and so on. You can [rename](Renaming-Nodes-and-Ports) it.
- If the plugin has a [default preset](Plugin-Presets#default-preset), the new plugin starts from it.
- If you are looking inside a [subgraph](Subgraphs-and-Virtual-Devices), the new plugin is added to that subgraph.

### Finding a plugin

| Control | What it does |
|---|---|
| **Search by name, author or category** | Matches the plugin's name, author, category and its URI or ID, ignoring case |
| **All** / **LV2** / **VST2** / **VST3** / **CLAP** / **LADSPA** | Shows one format only |
| **Subgraphs** | Shows your saved subgraph templates instead of plugins, each with an **Insert** button and a bin button to delete it. See [Subgraphs and Virtual Devices](Subgraphs-and-Virtual-Devices) |
| **All categories** | Shows one category only. The list holds every category among your plugins |
| **Rescan** | Looks for plugins installed or removed since the last scan. See [Rescanning](#rescanning) |

Next to the format buttons you see how many plugins match, for example **12 of 340 plugins**. The list is sorted by name.

Each row shows:

- The plugin name and a format badge.
- Its category and author.
- Its audio inputs and outputs and how many controls it has, for example `2 in · 2 out · 9 controls`.
- **no UI** when the plugin has no window of its own. You can still change it in the [parameters window](#parameters-window).
- **UI in LV2 version** on a LADSPA plugin that also exists as an LV2 plugin with a window. Hover it to see the name of the LV2 version, and add that one if you want the window.

ZestBay recognises 25 common categories: Amplifier, Analyser, Chorus, Compressor, Delay, Distortion, Dynamics, Envelope, Equaliser, Expander, Filter, Flanger, Gate, Generator, Instrument, Limiter, Mixer, Modulator, Oscillator, Phaser, Reverb, Simulator, Spatial, Utility and Waveshaper. A plugin with any other category keeps its own label, and one without a category is listed as **Other**.

### Keyboard

| Key | Action |
|---|---|
| Type | Search |
| **Up** / **Down** | Move the highlight one row |
| **Page Up** / **Page Down** | Move the highlight eight rows |
| **Enter** | Add the highlighted plugin |
| **Esc** | Close the window |

Hovering a row also highlights it.

### Plugins you won't see

Plugins ZestBay can't run are left out of **Add plugin**:

- LV2 plugins that need a host feature ZestBay doesn't provide.
- VST2 libraries that have no audio processing function.
- LADSPA plugins without any audio ports.

`zbctl plugins search` lists them anyway, marked `(unsupported)`, so you can check why a plugin is missing. See [zbctl](zbctl).

### Rescanning

Plugins you install while ZestBay is running show up without a restart:

- Press **Rescan** in **Add plugin**. The button reads **Rescanning… 40%** while it works, and the list refreshes when it is done, keeping your category and highlighted plugin.
- Opening **Add plugin** starts a rescan in the background by itself when the last scan is more than 10 minutes old.
- `zbctl plugins rescan` does the same from a terminal.

Running plugins are not touched by a rescan. More about scanning is on [Installing Plugins](Installing-Plugins#scanning).

## The plugin card

<p align="center">
  <img src="https://raw.githubusercontent.com/lemonxah/zestbay/main/docs/screenshots/presets.png" alt="A plugin card with its preset menu open" width="45%">
</p>

A plugin card has its ports like any other node, plus two rows at the bottom.

**The preset row** has a dropdown with the selected preset and a **Save** button. See [Plugin Presets](Plugin-Presets).

**The button row**:

| Button | What it does |
|---|---|
| **On** / **Off** | Switches the plugin on or off. Off is a hard off: the plugin goes silent. The dot is filled while it is on |
| **Bypass** | Lets audio pass through unprocessed while the plugin stays in place. Lit while bypassed |
| **UI** | Opens the plugin's own window. Greyed out when the plugin has none |
| **Params** | Opens ZestBay's [parameters window](#parameters-window) for this plugin |

On, Bypass and every parameter are saved and come back when you restart ZestBay.

[Level meters](Level-Meters) are plugins too, but they have no preset or button row.

### Right-click menu

Right-click a plugin card for these plugin entries, next to the usual node entries:

| Entry | What it does |
|---|---|
| **Group into subgraph…** | Groups this plugin, or all selected plugins when it is one of them, into a [subgraph](Subgraphs-and-Virtual-Devices) |
| **Rename…** | Gives the plugin your own name. See [Renaming Nodes and Ports](Renaming-Nodes-and-Ports) |
| **Choose volume parameter…** | Picks the parameter that acts as this plugin's volume. Once one is picked it reads **Volume: *name*…**. See [Volume Control](Volume-Control) |
| **Open UI…** | Same as the **UI** button |
| **Remove plugin** | Removes the plugin |

When you remove a plugin that has as many audio inputs as outputs, ZestBay connects whatever fed it straight to where its output went, channel by channel, so the sound keeps flowing without it. Pressing **Delete** with plugins selected removes them too; it asks first.

## Plugin windows (native UIs)

Press **UI** on the card, or pick **Open UI…** from its right-click menu, to open the plugin's own window. You can have as many plugin windows open at once as you like.

- **LV2**: GTK3 and X11 UIs are hosted directly, without suil. KXStudio external UIs (x42 meters, Carla, Yoshimi and others) open their own window. When a plugin has several UIs, ZestBay picks GTK3, then X11, then an external UI.
  - Where it can, ZestBay runs the UI in a separate `zestbay-ui-bridge` process, so a crashing UI can't take ZestBay down. A UI that needs direct access to the plugin instance can't be moved there; ZestBay reads that from the UI's own description.
  - GTK3 is only loaded the first time a GTK3 UI opens. If GTK3 isn't installed, only that plugin's UI fails to open.
  - Qt5, GTK2 and GTK4 LV2 UIs are not supported. Use the [parameters window](#parameters-window), or the plugin's X11 or external UI if it has one.
- **CLAP**: embedded X11 window, with GUI resizing and timer support.
- **VST3**: embedded X11 window, with resizing through `IPlugFrame`.
- **VST2**: embedded X11 editor, with idle callbacks and resizing.
- **LADSPA**: no window of its own. Use **Params**.

**Persistent LSP input names**: rename channels in an LSP Mixer LV2 window and the names appear on the matching input ports of the plugin card within about a second. They are saved with the plugin and come back after a restart. Stereo channels get L and R suffixes. Routing keeps using the ports' stable identifiers, so renaming never breaks a connection.

## Parameters window

<p align="center">
  <img src="https://raw.githubusercontent.com/lemonxah/zestbay/main/docs/screenshots/parameters.png" alt="The parameters window" width="60%">
</p>

Press **Params** on a plugin card to open ZestBay's own controls for every parameter of that plugin. It works for every format, including plugins without a window. The window title is `Plugin name - Parameters`.

**At the top:**

- The plugin name and its URI or ID. When the URI is a web address, click it to open it in your browser.
- **On** and **Bypass** switches, the same as the buttons on the card.
- **Filter parameters** narrows the list by parameter name or symbol. The counter shows `5 of 34 parameters` while you filter.
- **Reset all** puts every parameter back to its default.

**The volume row** (when the plugin has parameters) shows which parameter is the plugin's volume. With none picked it reads *No volume. Press VOL on a parameter to use it as this plugin's volume.* Once one is picked you get **Tray** and **Master** switches, a **100% is** field, and **Mute** with **Lower**, **Off** and **Both**. All of this is explained on [Volume Control](Volume-Control).

**Each parameter row:**

| Control | What it does |
|---|---|
| Slider | Drag to change the value. The minimum and maximum are shown underneath. Balance and pan parameters show **L** and **R** at the ends |
| Switch | On/off parameters get a switch labelled **On** or **Off** instead of a slider |
| Value field | Click, type a number and press **Enter**. Values outside the range are clamped. **Esc** puts the old value back |
| **VOL** | Uses this parameter as the plugin's volume. Not shown on on/off parameters. See [Volume Control](Volume-Control) |
| **KEY** | Binds a keyboard key that controls this parameter from any window. See [MIDI and Keyboard Control](MIDI-and-Keyboard-Control#keyboard-control) |
| **MIDI** | MIDI learn: press it, then move a control on your MIDI device. The row shows *Listening…* until it hears one. See [MIDI and Keyboard Control](MIDI-and-Keyboard-Control) |
| Reset button | Puts this parameter back to its default. Hover it to see the default |

MIDI and key bindings appear under the parameter, each with a button to remove it. If the MIDI control you move is already mapped to another parameter, ZestBay asks whether to **Reassign** it.

The window follows the plugin: when you turn a knob in the plugin's own window, the value here moves too. **Esc** cancels a value you are typing, clears the filter while you are typing in it, and otherwise closes the window.

## Manage plugins window

Open the menu button at the right end of the toolbar and pick **Manage plugins…**. It lists every plugin in the session, including ones that aren't running.

The list on the left is sorted by name and shows each plugin's name, its state (**Active**, **Off** or **Bypassed**) and how many parameters it has. Click one to see its details on the right:

- Its name, a badge with its format (**LV2**, **LADSPA**, **VST2**, **VST3** or **CLAP**), and badges for **off**, **bypassed** or a run state such as **stopped** (see [Run states](#run-states)).
- Its URI or ID.
- **Start**, for a plugin that was stopped or kept off after crashing. It reads **Run again** for a plugin in crash bypass.
- **Reset params** puts every parameter back to its default.
- **Remove plugin** removes it. Click it once and it turns into **Confirm remove**; click again within three seconds to remove the plugin.
- Below that, every parameter with its current value, a slider, its range and a reset button.

The window updates twice a second, so it always shows the current values.

## CPU usage window

<p align="center">
  <img src="https://raw.githubusercontent.com/lemonxah/zestbay/main/docs/screenshots/cpu-usage.png" alt="The CPU usage window" width="70%">
</p>

Open it from the menu button at the right end of the toolbar with **CPU usage…**, or click **CPU** in the status bar.

**The chart** shows the last 60 seconds on a log scale: **Process CPU** (the figure the status bar shows) and one coloured line per plugin. When there are more plugins than colours, the rest are added up as **Other**. Hover the chart to read every value at that moment.

**Plugin DSP load** is a table, busiest plugin first, with the **Total** DSP load above it:

| Column | Meaning |
|---|---|
| **Plugin** | The plugin's name, with a coloured dot matching its chart line |
| **DSP %** | How much of each audio cycle the plugin takes on average. 100% would be the whole cycle |
| **Avg** | Average time per cycle |
| **Last** | Time taken in the last cycle |
| **Share of total** | This plugin's part of the total plugin DSP load |

Some rows have extra lines under the name:

- **worker** for LV2 plugins that do work on their worker thread, with its load and average time.
- **latency** and **held back**: the plugin's own latency and how long its sound is held back to stay in time. See [Latency compensation](#latency-compensation).
- **over budget 3× · peak 112%** when the plugin took longer than one audio cycle: how often that happened and its slowest recent cycle. That usually means a dropout. `zbctl plugin show` reports the same count.

All [level meters](Level-Meters) share one **Meters (n)** row. Click it to see each meter.

## Crash protection

Every plugin runs in its own `zestbay-plugin-host` process. When a plugin crashes, only that process goes down. ZestBay and your other plugins keep running.

What happens next:

1. **First crash**: ZestBay restarts the plugin right away and tells you, for example *Reverb crashed (SIGSEGV (segmentation fault)) — restarting it*.
2. **Second crash within 30 seconds**: ZestBay stops restarting it and shows a dialog saying which plugin stopped and why. What happens to the audio routed into it depends on [When a plugin keeps crashing](#when-a-plugin-keeps-crashing).

The dialog buttons:

| Dialog | Buttons |
|---|---|
| ***Name* stopped** | **Restart** starts it again. **Keep off** leaves it stopped, and remembers that across restarts |
| ***Name* bypassed** | **Run again** switches its processing back on. **Leave bypassed** keeps it as it is |

The reason in the message is one of *crashed* (with the signal), *closed itself* (with the exit code), *lost its PipeWire connection* or *stopped for an unknown reason*.

You can start a stopped plugin later with **Start** or **Run again** in [Manage plugins](#manage-plugins-window), or with `zbctl plugin start`.

### When a plugin keeps crashing

**Preferences › General › When a plugin keeps crashing** decides what happens to audio routed into a plugin that is no longer restarted:

| Option | What happens |
|---|---|
| **Stay silent** (default) | The audio stays muted until the plugin runs again. Nothing falls back to another device |
| **Bypass** | ZestBay starts the plugin once more with its processing switched off, so audio passes through its node unchanged and the plugin's own audio code is not run. It shows as **crash bypass** in Manage plugins, where **Run again** switches it back on. If it still crashes, it is stopped and connected around, as with **Direct** |
| **Direct** | The plugin stays stopped. Whatever fed it is connected straight to where its output went, following your [patchbay rules](Patchbay-Rules), so the rules need to be on. This is undone when the plugin runs again. Anything else routed into it stays silent |

**Bypass** and **Direct** let unprocessed audio through. Keep **Stay silent** when a limiter, gate, noise suppressor or gain plugin is what protects your ears or your stream.

### Run states

Manage plugins shows a badge when a plugin isn't simply running:

| Badge | Meaning |
|---|---|
| **restarting** | It crashed and ZestBay is starting it again |
| **stopped** | It crashed twice within 30 seconds and is no longer restarted |
| **kept off** | You chose **Keep off**. It stays stopped after a restart of ZestBay |
| **crash bypass** | It runs with its processing switched off after crashing |

### When a plugin won't load

If a plugin can't be loaded at all, ZestBay shows *Plugin "name" failed to load:* with the reason, and removes it from the session.

If ZestBay itself keeps going wrong because of a saved plugin, start it with `zestbay --safe-mode`. It starts without restoring your saved plugins; they stay in `plugins.json` for the next normal start. See [Troubleshooting](Troubleshooting).

## Latency compensation

Some plugins put their sound slightly behind. When sound splits through several plugins and meets again, ZestBay holds back the quicker route so both arrive together. A single chain is never delayed.

- The [CPU usage window](#cpu-usage-window) and `zbctl plugin show` give each plugin's latency and how long it is held back.
- ZestBay can only hold back sound that passes through a plugin. If a plain wire without a plugin arrives early, `zbctl status` names that place on its **Timing** line.
- Switch it off under **Preferences › Advanced › Keep parallel plugins in time** (on by default).

## What is saved

Each plugin's parameters, On and Bypass state, LV2 state, VST2, VST3 and CLAP state, port names and connections are saved in the [session](Sessions) and restored when ZestBay starts. Parameter changes are written to disk shortly after you stop changing them; **Preferences › Timing › Parameter save debounce** sets how long it waits (1000 ms by default). File locations are on [Configuration Files](Configuration-Files).

## Related settings

**Stop devices playing slow and deep** (**Preferences › Advanced**, on by default): some USB devices in the Pro Audio profile slow down and drop in pitch when they follow another device's clock and PipeWire's buffer is too large for them. ZestBay spots this, lowers PipeWire's `clock.max-quantum` while the device is at risk, and shows a notification. The limit applies to all audio. Your old value returns about ten seconds after the risk is gone. If you change the maximum yourself while it is limited, ZestBay leaves it alone.

**Let idle devices sleep** (**Preferences › Advanced**, off by default): marks effect plugins as passive, so a mic or output linked only through plugins can suspend when nothing else uses it. Off keeps chains like mic → effect → headset running. It applies to plugins added or reloaded after you change it.

## Supported LV2 extensions

ZestBay provides these LV2 host features, which covers the vast majority of LV2 plugins. A plugin that requires anything else is hidden from **Add plugin**.

| Extension | URI | Description |
|-----------|-----|-------------|
| URID Map | `http://lv2plug.in/ns/ext/urid#map` | Map URIs to integer IDs for real-time safe use |
| URID Unmap | `http://lv2plug.in/ns/ext/urid#unmap` | Map integer IDs back to URI strings |
| Worker | `http://lv2plug.in/ns/ext/worker#schedule` | Worker thread for heavy work such as file loading |
| State | `http://lv2plug.in/ns/ext/state#interface`, `#makePath`, `#mapPath`, `#freePath` | Plugin state save and restore, including files the plugin keeps |
| Log | `http://lv2plug.in/ns/ext/log#log` | Plugin log messages go to ZestBay's log |
| Options | `http://lv2plug.in/ns/ext/options#options` | Block length, sequence size and sample rate for the plugin |
| Buf-Size | `http://lv2plug.in/ns/ext/buf-size#boundedBlockLength` | Bounded block length |
| Data Access | `http://lv2plug.in/ns/ext/data-access` | Plugin extension data for UIs |
| Instance Access | `http://lv2plug.in/ns/ext/instance-access` | Direct plugin instance handle for UIs |
| Resize Port | `http://lv2plug.in/ns/ext/resize-port#resize` | Accepted, but resize requests are refused |
| URI Map | `http://lv2plug.in/ns/ext/uri-map` | Old URI mapping for legacy plugins |
| Core flags | `lv2core#hardRTCapable`, `#isLive`, `#inPlaceBroken` | Accepted as required features |
| Time | `http://lv2plug.in/ns/ext/time#Position` | Tempo and beat position for plugins that ask for it. See [Plugin Tempo](Plugin-Tempo) |

`buf-size#fixedBlockLength` and `buf-size#powerOf2BlockLength` are not provided.
