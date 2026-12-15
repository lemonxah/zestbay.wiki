A subgraph packs a chain of plugins into one card with its own inputs and outputs, so a busy graph stays readable. You can open it to work on the plugins inside, nest subgraphs in subgraphs, save one as a template, and offer it to apps as a microphone or a speaker. Virtual devices are plain sinks and sources that ZestBay creates for you, such as a "Comms Sink" for calls, without editing any PipeWire config.

## Subgraphs

### What a subgraph looks like

On the graph a subgraph is a green card with the subgraph's name. Its header shows how many plugins it holds (**2/3** when one of them is missing), and **DEV** when it is shown to apps as a device. At the bottom are a **Bypass** button and an **Open subgraph** button. Its pins are the subgraph's inputs on the left and its outputs on the right, and you wire them like any other node.

Inside a subgraph you see:

- an **Input** node, whose outputs carry what comes into the subgraph,
- an **Output** node, whose inputs go out of the subgraph,
- the plugins that belong to it,
- the cards of subgraphs nested in it.

Nothing else from the outside graph is shown inside. Devices and apps are wired to the subgraph's card one level up.

### Group plugins into a subgraph

1. Select the plugins you want to group (**Ctrl+click** to add to the selection, or draw a selection box).
2. Right-click one of them › **Group into subgraph…**, or right-click the canvas › **Group into subgraph…**.
3. Check the settings in the dialog (see [The subgraph dialog](#the-subgraph-dialog)) and click **Create subgraph**.

ZestBay suggests the settings from your wiring:

- The name is "Chain" (or "Chain 2" and so on when that is taken).
- **Inputs** is the number of plugin inputs wired from outside the group, and **Outputs** the number of plugin outputs wired to outside it, up to 16. When no audio is wired on a side, it suggests 2 (or 0 when only MIDI is wired there).
- **MIDI in** and **MIDI out** are on when MIDI wires cross into or out of the group.

When you create it, the plugins move into the subgraph and the wires from outside are rerouted through its inputs and outputs. The old wires are only removed once the new ones are up, so the sound doesn't drop out. [Patchbay rules](Patchbay-Rules) that pointed at the grouped plugins are rewritten to point at the subgraph.

Only plugins can be grouped, and only plugins on the level you are looking at. Other selected nodes are left where they are.

### Start an empty subgraph

1. Right-click the canvas where you want it › **New empty subgraph…**.
2. Give it a name and the number of inputs and outputs, and click **Create subgraph**.
3. Open it and add plugins (see below).

It starts with only its **Input** and **Output** nodes, placed where you clicked.

### The subgraph dialog

The same dialog creates a subgraph and edits one later.

| Field | What it does |
|-------|--------------|
| **Name** | The subgraph's name. It must be unique: a name that is taken gets a number added |
| **Inputs** | Audio input channels, 0 to 16 |
| **Outputs** | Audio output channels, 0 to 16 |
| **MIDI in** | Adds a MIDI input. Not available while **Output device** is on |
| **MIDI out** | Adds a MIDI output. Not available while **Input device** is on |
| **Show to apps as a device** › **Output device** | Apps can play into "*name* In", like any speaker. Needs at least one input |
| **Show to apps as a device** › **Input device** | Apps can record from "*name* Out", like a microphone. Needs at least one output |

A subgraph needs at least one input, output or MIDI port. The device switches are only shown for a subgraph on the main graph, not for a nested one.

### Channels and port names

The number of channels sets the port names:

| Channels | Channel names |
|----------|---------------|
| 1 | `MONO` |
| 2 | `FL`, `FR` |
| 3 to 16 | `AUX0`, `AUX1`, … |

A subgraph's card has inputs called `in_FL`, `in_FR`… and outputs called `out_FL`, `out_FR`…. Shown as an output device, its inputs are `playback_FL`… like a sound card's. Shown as an input device, its outputs are `capture_FL`…. The MIDI ports are `midi_in` and `midi_out`.

### Open a subgraph and find your way back

**To open one:** click **Open subgraph** on its card, double-click the card, or right-click it › **Open subgraph**.

Inside, wire the plugins between **Input** and **Output** as you would on the main graph. A plugin you add while a subgraph is open (with **Add plugin**, or by inserting a template) goes into that subgraph.

**To go back:**

- press **Escape** to go up one level (it first cancels a wire you are drawing, then clears the selection),
- or use the path at the top left, **Main** › outer subgraph › the one you are in. Each name is a button that takes you there.

Each level remembers its own zoom and position. Undo history starts fresh each time you go into or out of a subgraph.

### Nest subgraphs

Inside a subgraph you can do almost everything you can do on the main graph: group plugins, start an empty subgraph, duplicate a subgraph or insert a template. Those land in the subgraph you have open, as deep as you like. A nested subgraph shows as a card inside its parent and is wired there.

A nested subgraph can't be shown to apps as a device. Its parent can.

### Edit a subgraph

Right-click its card › **Edit subgraph…** to change the name, the channels, MIDI and the device options. Click **Save**.

ZestBay keeps the wires on the channels that still exist, so going from 2 channels to 4 keeps the first two connected. Rules that name the subgraph are updated to its new name and ports.

### Bypass a subgraph

Click **Bypass** on a subgraph's card, or right-click the card › **Bypass subgraph**. Every plugin in the subgraph is bypassed, including the plugins in subgraphs nested in it, so audio passes through them unprocessed. The button stays lit while the subgraph is bypassed. Click it again, or right-click › **Stop bypassing**, to turn the plugins back on.

- Each plugin keeps its own **Bypass** setting. A plugin you bypassed yourself stays bypassed when the subgraph is no longer bypassed; the others go back to processing.
- Inside a bypassed subgraph, each plugin's **Bypass** button is tinted to show that the subgraph bypasses it. The card of a nested subgraph is tinted the same way while a subgraph around it is bypassed.
- Bypassed plugins still pass audio, so this is not a mute. To silence a chain, switch a plugin in it **Off**, or mute the node it plays into.
- The bypass is saved in the session, and a duplicate or a template of the subgraph keeps it.

From a terminal: `zbctl subgraph bypass Listen`, `zbctl subgraph unbypass Listen`, or `zbctl subgraph bypass Listen toggle` for a key binding. Over OSC: `/zestbay/subgraph/listen/bypass` with `1` or `0`. See [zbctl](zbctl#subgraph) and [OSC Remote Control](OSC-Remote-Control#subgraphs).

### Show a subgraph to apps as a device

Turn on **Output device** or **Input device** in the subgraph dialog, on a subgraph on the main graph.

- **Output device**: the subgraph's input becomes a sink called "*name* In". Apps can pick it as their speaker, and their sound runs through your plugins and out of the subgraph's outputs.
- **Input device**: the subgraph's output becomes a source called "*name* Out". Apps such as Discord, OBS or a browser can pick it as their microphone.

You can turn on both. The card shows a **DEV** tag. The device exists while ZestBay runs.

### Duplicate a subgraph, or save it as a template

**Duplicate:** right-click a card › **Duplicate**. A copy appears to the right of it, on the same level, with a number added to its name. The copy has the same plugins with their current settings, the same nested subgraphs, the same wiring inside and the same layout. Wires to the outside are not copied.

**Save as a template:**

1. Right-click the card › **Save as template…**.
2. Type a name (it starts as the subgraph's name) and click **Save template**.

A template holds the plugins with their settings, nested subgraphs, the device and MIDI settings, the wiring inside and the layout. Templates are shared by every [session](Sessions).

**Insert a template:**

1. Click **Add plugin** (or right-click the canvas where you want it › **Add plugin…**).
2. Choose **Subgraphs** in the format filter. Each template shows its name and its plugin chain.
3. Click **Insert**.

The template is inserted on the level you have open. A name that is taken gets a number added. The dustbin on a template row deletes the template.

### Ungroup a subgraph

Right-click its card › **Ungroup**. The subgraph goes away and its plugins and nested subgraphs move up one level, into the parent (or onto the main graph). Wires that ran through its inputs and outputs are reconnected directly, and rules are rewritten to point at the plugins again. Nothing is deleted.

### Delete a subgraph

Right-click its card › **Delete subgraph**, or select it and press **Delete**. ZestBay asks first and tells you how much goes with it: the subgraph is removed with everything inside it, its plugins and nested subgraphs included. To keep the plugins, use **Ungroup** instead.

## Virtual devices

A virtual device is a sink or source that only exists in software. Apps see it as one more speaker or microphone.

| Type | What it is | Typical use |
|------|------------|-------------|
| **Output device** (sink) | Apps can play into it. Its output goes wherever your rules, the default node or your wires send it | A "Comms Sink" for calls, a "Music" sink with its own volume and routing |
| **Input device** (source) | Apps can record from it. Wire anything into it on the graph | A mix of your microphone and a music player, offered to OBS or Discord |

### Add a virtual device

1. On the main graph, right-click the canvas › **Add virtual device…**.
2. Type a **Name**.
3. Choose the **Type**: **Output device** or **Input device**.
4. Set the number of **Channels**, 1 to 16 (2 by default).
5. Click **Add device**.

The device appears straight away, and apps can pick it like any other device. Virtual devices are only made on the main graph, not inside a subgraph.

If the name is already used by another device or virtual device, ZestBay adds a number to it.

### Edit or remove one

- Right-click it › **Edit virtual device…** to change the name or the channels. The type can't be changed; remove it and add a new one instead.
- Right-click it › **Remove virtual device** to delete it.

When you rename a virtual device, the wires ZestBay saved for the old name are dropped, and rules that name the old name don't follow. Wire it again and the rules learn the new name.

### While ZestBay runs

Virtual devices exist while ZestBay runs, so keep it running in the [tray](System-Tray). When ZestBay starts, it creates your saved virtual devices a couple of seconds after it has loaded your session.

If another device already has the same name and type when ZestBay starts, for example one from your PipeWire config, that virtual device is not created and ZestBay tells you. Rename one of the two to use it.

From a terminal: `zbctl vdev` lists them, and `zbctl vdev add`, `zbctl vdev set` and `zbctl vdev remove` change them. See [zbctl](zbctl).

## Examples

### A "Mic Chain" microphone for Discord

You want Discord to hear your microphone through noise suppression and a compressor, while the raw microphone stays available to other apps.

1. Right-click empty canvas › **New empty subgraph…**.
2. Name it `Mic Chain`. Set **Inputs** to 1 and **Outputs** to 1.
3. Under **Show to apps as a device**, turn on **Input device**. Click **Create subgraph**.
4. On the main graph, drag from your microphone's output to the **Mic Chain** card's input. If your microphone has two channels, wire the one you use.
5. Click **Open subgraph** on the card.
6. Click **Add plugin** and add your noise suppressor, then your compressor.
7. Wire **Input** › noise suppressor › compressor › **Output**.
8. Press **Escape** to go back to the main graph.
9. In Discord, open the voice settings and pick **Mic Chain Out** as the input device.

The wire from your microphone to **Mic Chain** is learned as a [patchbay rule](Patchbay-Rules), so it comes back when you replug the microphone or restart ZestBay. To use the same chain in another session, save it as a template and insert it there.

The same works the other way round. Turn on **Output device** instead and pick "*name* In" as an app's speaker to run that app through a plugin chain, such as an EQ for a game.

### A "Comms Sink" for calls

You want calls on your headset and everything else on your speakers.

1. Right-click the canvas › **Add virtual device…**.
2. Name it `Comms Sink`, choose **Output device**, keep 2 channels, and click **Add device**.
3. Wire the Comms Sink's outputs to your headset.
4. In your call app, pick **Comms Sink** as the output device. Or wire the app's playback stream to **Comms Sink** once in ZestBay and let the rule keep it there.

Everything in the call now goes through **Comms Sink**. You can add a plugin between it and the headset, or [block](Patchbay-Rules#block-rules) it from reaching your stream mix.

## Where they are saved

Subgraphs are saved in `subgraphs.json` and virtual devices in `virtual_devices.json`, both in the open [session](Sessions)'s folder. Templates are files in `subgraph_templates/` in the main configuration folder, shared by every session. See [Configuration Files](Configuration-Files).
