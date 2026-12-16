`zbctl` controls a running ZestBay from a terminal or a script, the way `wpctl` does for PipeWire. You can list and connect nodes, set volumes, drive plugins and their parameters, switch rules and sessions, add virtual devices, and show, hide, restart or quit the window.

It talks to ZestBay over a private socket that only your user can open. It works without turning on [OSC](OSC-Remote-Control), and nothing is reachable from the network. Every command goes through the same code as the window does, so a link made with `zbctl connect` learns a [patchbay rule](Patchbay-Rules) just like one dragged on the canvas, and a plugin changed with `zbctl` is saved like one changed by hand.

`zbctl` is installed next to `zestbay`. ZestBay has to be running for any command except `completions`.

## Quick start

```sh
zbctl status
zbctl nodes
zbctl volume "Media Sink" 40%
zbctl master +5%
zbctl connect Firefox "Media Sink"
zbctl plugin bypass zestins_eq
zbctl param zestins_eq low_gain -6
zbctl session switch live
```

`zbctl --help` lists every command, and `zbctl COMMAND --help` explains one. Commands with their own subcommands work the same way: `zbctl plugin --help`, `zbctl rules --help`.

## Global options

`--json`, `--socket` and `--config-dir` work with every command, before or after it.

| Option | Environment variable | What it does |
|--------|----------------------|--------------|
| `--json` | | Print ZestBay's reply as JSON instead of text. See [JSON output](#json-output). |
| `--socket PATH` | `ZESTBAY_SOCKET` | Talk to the control socket at PATH. |
| `--config-dir DIR` | `ZESTBAY_CONFIG_DIR` | Talk to the ZestBay that was started with this `--config-dir`. See [Sockets and several setups](#sockets-and-several-setups). |
| `-h`, `--help` | | Show help for `zbctl` or for one command. |
| `-V`, `--version` | | Show the version of `zbctl` (`zbctl -V`). |

## Naming things

You rarely need ids. Most arguments accept a name, and `zbctl` tells you when a name matches more than one thing.

### NODE

A node can be given as:

1. Its id (`48`).
2. Its ZestBay key (`Sink:Speakers`), or its name exactly (`Speakers`).
3. The same, ignoring case, or its PipeWire name (`alsa_output.pci-0000_00_1f.3.analog-stereo`).
4. Its name folded the way [OSC](OSC-Remote-Control#names-in-addresses) does it (`media_sink`).
5. A part of its name, as long as only one node contains it (`speak`).

The first of these that matches exactly one node wins. If one step matches several, you get an error that lists them with their type and id, so you can use the id or a more exact name:

```text
zbctl: "USB" matches more than one node: USB Headset (Sink, id 81), USB Mic (Source, id 95). Use an id or a more exact name.
```

When a [virtual device](Subgraphs-and-Virtual-Devices)'s sink and its loopback share a name, `connect` (and `disconnect` with two arguments) picks the side that fits, the output or the input. Other commands pick the device.

`zbctl nodes` shows ids, types and names. `zbctl node NODE` shows the key.

### PORT

A port is `NODE:port`, for example `Firefox:output_FL` or `Speakers:playback_FR`. The port part can be the port's name, its channel (`FL`), the name ZestBay shows, or its alias, ignoring case. A port's id works too.

Node names can contain colons (`Sink:Speakers:playback_FL` works).

### PLUGIN

A loaded plugin can be given as:

1. Its stable id, or its name exactly.
2. Its node id.
3. Its name, ignoring case.
4. Its OSC key: the name folded, such as `zestins_eq` or `lsp_mixer_x4_stereo`. `zbctl plugins` shows it.
5. A part of its name, as long as only one plugin contains it.

### PARAM

A plugin parameter can be given as its symbol (`low_gain`), its name (`Low`), its name folded (`low_cut` for "Low Cut"), or its port index (`4`). `zbctl param PLUGIN` lists them.

### Rule ids, virtual devices and subgraphs

- A rule is given by its id or the start of it: `zbctl rules` shows the first eight characters, and those are usually enough.
- A virtual device is given by its id, its name, or a part of its name.
- A subgraph is given by its id, its name, its name folded the [OSC way](OSC-Remote-Control#names-in-addresses), or a part of its name.

## Command reference

| Command | What it does |
|---------|--------------|
| [`status`](#status) | Session, rules, plugins, graph and tempo summary |
| [`nodes`](#nodes) | List the nodes |
| [`node`](#node) | One node with its ports and links |
| [`links`](#links) | List the links |
| [`connect`](#connect) | Connect two ports or two nodes |
| [`disconnect`](#disconnect) | Remove links |
| [`default`](#default) | Show or set the default node |
| [`volume`](#volume) | Show or set a node's volume |
| [`mute`](#mute) | Mute, unmute or toggle a node |
| [`master`](#master) | Show or change the master volume |
| [`tray`](#tray) | Volume icons in the system tray |
| [`tempo`](#tempo) | The tempo tempo-synced plugins follow |
| [`plugins`](#plugins) | List loaded plugins, search the catalog, rescan |
| [`plugin`](#plugin) | Add, remove, switch or inspect one plugin |
| [`param`](#param) | List, show or set a plugin's parameters |
| [`preset`](#preset) | List, load or save a plugin's presets |
| [`rules`](#rules) | Show the patchbay rules or switch them on and off |
| [`rule`](#rule) | Enable, disable, toggle or remove one rule |
| [`sessions`, `session`](#sessions-and-session) | List, show, switch, create or delete sessions |
| [`subgraph`](#subgraph) | List the subgraphs, or bypass one |
| [`vdev`](#vdev) | List, add, change or remove virtual devices |
| [`ext`](#ext) | Search, install and uninstall extensions, switch one on or off, or run one of its actions |
| [`notify`](#notify) | Show a desktop notification |
| [`watch`](#watch) | Print changes as they happen |
| [`show`, `hide`, `toggle`](#show-hide-and-toggle) | The window |
| [`restart`](#restart) | Restart ZestBay |
| [`quit`](#quit) | Quit ZestBay |
| [`completions`](#completions) | Print a shell completion script |

### status

```sh
zbctl status
```

Prints one line per topic:

| Line | Shows |
|------|-------|
| `ZestBay` | The running version |
| `Session` | The open [session](Sessions) and its folder, or "opened from a folder" |
| `Rules` | Whether [patchbay rules](Patchbay-Rules) are on, and whether exclusive mode is on |
| `Plugins` | How many plugins are loaded, on and bypassed, how many are installed, and whether a scan is running |
| `Graph` | How many nodes and links there are |
| `Timing` | Only when sound reaches a device along paths with different delays: the device and how far apart |
| `Default` | The default node's key, or none |
| `Tempo` | The tempo plugins are using right now |
| `CPU` | ZestBay's recent CPU use, in percent |
| `Window` | Shown or hidden |
| `Saving` | Only with `--no-save`: saving is off |
| `Managed` | Only under a session manager such as RaySession: which one, and the client id |
| `Note` | Only while a session switch is running |

### nodes

```sh
zbctl nodes
```

Lists every node with its id, type, media, volume and name:

```text
   ID  TYPE         MEDIA VOLUME  NAME
   48  Sink         Audio    62%  Speakers *
   73  StreamOutput Audio   100%  Firefox — Some video
   91  Plugin       Audio         Zestins EQ
```

- `*` marks the default node.
- `[muted]` follows a muted node.
- After `—` comes what an app is playing, when it says so and it differs from the name.
- The volume column is empty for nodes without a volume, such as a plugin with no volume parameter.
- Types are `Sink`, `Source`, `StreamOutput` (an app playing), `StreamInput` (an app recording), `Duplex` and `Plugin`.

### node

```sh
zbctl node Speakers
```

Shows one node: its key, type, volume, hardware volume, whether it is the default, the plugin behind it, and every port with what it is linked to (`->` for an output, `<-` for an input).

### links

```sh
zbctl links
```

One line per link: its id, then `Node:port -> Node:port`. Links that aren't running yet are marked `(inactive)`.

### connect

```sh
zbctl connect OUTPUT INPUT
```

Connect two ports, or two nodes.

```sh
zbctl connect "Firefox:output_FL" "Media Sink:playback_FL"
zbctl connect Firefox "Media Sink"
```

With two nodes, ZestBay pairs the ports for you, separately for audio, MIDI and video:

- When both sides have several ports, they are paired in order: FL to FL, FR to FR.
- When one side has a single port, it is connected to every port on the other side, so a mono microphone feeds both channels of a stereo plugin.

Links that already exist are listed as `Already connected` and left alone. If a [block rule](Patchbay-Rules) forbids a link, `connect` refuses and names the rule. Like a link dragged on the canvas, a new link learns a rule when **Auto-learn patchbay rules** is on in **Preferences › General**.

### disconnect

```sh
zbctl disconnect LINK|PORT|NODE [PORT|NODE]
```

| Form | Removes |
|------|---------|
| `zbctl disconnect 112` | The link with id 112 |
| `zbctl disconnect "Speakers:playback_FL"` | Every link on that port |
| `zbctl disconnect Firefox` | Every link to and from that node |
| `zbctl disconnect Firefox "Media Sink"` | Every link between the two, in either direction |

Each removed link is printed. When there is nothing to remove, `disconnect` fails with "Nothing is connected there."

### default

```sh
zbctl default
zbctl default "Sink:Speakers"
zbctl default --clear
```

Show the default node (where new streams are routed), set it, or clear it.

### volume

```sh
zbctl volume NODE [VALUE] [--hw]
```

With no value, show the node's volume. With a value, set it.

| VALUE | Meaning |
|-------|---------|
| `50%` or `0.5` | Set to 50% |
| `+5%` or `-5%` | Up or down 5 points |
| `+0.05` or `-0.05` | The same, as a fraction |
| `+2dB` or `-2dB` | Up or down 2 dB |
| `=-6dB` or `0dB` | Set to -6 dB or 0 dB |

Things to know:

- A leading `-` always means "down by". `-6dB` lowers the volume by 6 dB; `=-6dB` sets it to -6 dB.
- A plain number is a fraction: `0.5` is 50%, and `50` is capped at 100%. Use `50%`.
- Volumes go from 0% to 100%; nothing goes above. 100% is 0 dB for a device or an app. The scale is not linear in decibels: 50% is about -18 dB.
- Going up in dB from silence counts from -60 dB, so `+2dB` on a silent node gives -58 dB.

The reply shows the name, the volume in percent and dB, and whether it is muted:

```text
Speakers: 62% (-12.5 dB)
```

`--hw` reads or sets the device's own hardware volume instead, for devices that have one. The same values work.

A plugin has a volume once you pick one of its parameters as its volume with [`zbctl plugin volume`](#plugin-volume). Until then `volume` tells you how to do that. See [Volume Control](Volume-Control).

### mute

```sh
zbctl mute NODE [on|off|toggle] [--hw]
```

Mute or unmute a node. With no state it toggles. `--hw` uses the device's hardware mute.

### master

```sh
zbctl master [VALUE]
zbctl master --mute [on|off|toggle]
zbctl master --set NODE
zbctl master --clear
```

The [master volume](Volume-Control) is the node that global volume keys should drive: the node you marked as master, or the default node when none is marked.

| Form | What it does |
|------|--------------|
| `zbctl master` | Show the master volume |
| `zbctl master +5%` | Change it; VALUE works like [`zbctl volume`](#volume) |
| `zbctl master --mute` | Toggle its mute; `--mute on` or `--mute off` to set it |
| `zbctl master --set NODE` | Mark NODE as the master volume |
| `zbctl master --clear` | Stop marking a node; the default node is used again |

Changes show the volume pop-up, if **Volume pop-up** is on in **Preferences › Master volume**. Bind your volume keys to `zbctl master +5%`, `zbctl master -5%` and `zbctl master --mute`; see [Volume keys](#volume-keys).

When there is no master volume, `master` says why: either the marked node isn't there right now, or nothing is marked and there is no default node.

### tray

```sh
zbctl tray
zbctl tray NODE [on|off|toggle] [--style STYLE] [--color COLOR] [--letter LETTER]
```

Give a node its own volume icon in the [system tray](System-Tray).

| Form | What it does |
|------|--------------|
| `zbctl tray` | List the nodes that have a tray icon, with their look |
| `zbctl tray "Media Sink"` | Show whether that node has an icon, and its look |
| `zbctl tray "Media Sink" on` | Add an icon; `off` removes it, `toggle` flips it |
| `zbctl tray "USB Mic" --style studio-mic --color blue --letter auto` | Change how its icon looks |

| Option | Values |
|--------|--------|
| `--style` | `speaker`, `headphones`, `monitor`, `microphone`, `studio-mic`, `headset`, or `auto` (speaker or microphone, picked from the node) |
| `--color` | `zest` (the default two-tone look), `orange`, `lime`, `red`, `pink`, `purple`, `blue`, `cyan`, `yellow`, `white`, `grey`, or a hex colour such as `#3b82f6` |
| `--letter` | One letter or digit in a corner badge, `auto` for the first letter of the node's name, or `none` |

Only a node with a volume can have an icon. If ZestBay was started with `--no-tray`, the settings are kept but no icons are shown, and `zbctl` says so.

### tempo

```sh
zbctl tempo [BPM] [--signature N/D] [--follow [on|off|toggle]]
zbctl tempo --tap
```

Show or change the [plugin tempo](Plugin-Tempo) that tempo-synced plugins (delays, LFOs, arpeggiators and the like) follow. ZestBay has no play, stop or record; this only sets the tempo for plugins.

| Form | What it does |
|------|--------------|
| `zbctl tempo` | Show the tempo, the time signature and whether follow is on |
| `zbctl tempo 128` | Set 128 BPM. `=128` does the same. Anything from 20 to 400 |
| `zbctl tempo +2` or `zbctl tempo -0.5` | Change it by that much |
| `zbctl tempo --signature 7/8` | Set the time signature: 1 to 32 beats, over 1, 2, 4, 8, 16 or 32 |
| `zbctl tempo --follow off` | Don't follow a tempo another app puts on the PipeWire graph; with no state it toggles (on by default) |
| `zbctl tempo --tap` | One tap of tap tempo. Run it on each beat; the tempo follows from the second tap |

You can set BPM, signature and follow in one command. `--tap` stands alone.

When another app has put a tempo on the graph, the output shows both: which one plugins use, and the other.

### plugins

```sh
zbctl plugins [list]
zbctl plugins search [QUERY] [--format FORMAT]
zbctl plugins rescan
```

| Form | What it does |
|------|--------------|
| `zbctl plugins` | List the loaded plugins: format, state, OSC key, name and selected preset |
| `zbctl plugins search compressor` | Search the installed plugins by name or URI. With no query, list them all |
| `zbctl plugins search --format lv2` | Only one format: `LV2`, `CLAP`, `VST3`, `VST2` or `LADSPA` (any case) |
| `zbctl plugins rescan` | Rescan the installed plugins |

```text
LV2    on        zestins_eq                   Zestins EQ [Vocal]
LV2    bypassed  zestins_push_to_talk         Zestins Push to Talk
```

The state is `on`, `off` or `bypassed`. Search marks plugins ZestBay can't load with `(unsupported)`, and warns when a scan is still running, since the list may be incomplete.

### plugin

```sh
zbctl plugin SUBCOMMAND ...
```

| Subcommand | What it does |
|------------|--------------|
| `add QUERY [--format FORMAT]` | Add a plugin from the catalog, by URI or name |
| `remove PLUGIN` | Remove a plugin |
| `show PLUGIN` | Show a plugin with its state, latency, presets, parameters and outputs |
| `enable PLUGIN` | Turn it on |
| `disable PLUGIN` | Turn it off (silent: no audio or MIDI passes) |
| `toggle PLUGIN` | Turn it on or off |
| `bypass PLUGIN` | Bypass it (audio and MIDI pass through unprocessed) |
| `unbypass PLUGIN` | Stop bypassing it |
| `start PLUGIN` | Start a stopped plugin again, or run one that is bypassed after crashing |
| `ui PLUGIN` | Open the plugin's own window |
| `learn PLUGIN PARAM` | Assign the next MIDI controller you move to a parameter |
| `learn --cancel` | Stop waiting for a MIDI controller |
| `volume PLUGIN [PARAM] [options]` | Show or pick the parameter that acts as the plugin's volume |

**add.** `QUERY` is matched against the catalog: the exact URI first, then the exact name, then the name ignoring case, then a part of the name or URI. If several plugins match, `zbctl` lists them; add `--format` or use the URI.

```sh
zbctl plugin add "Zestins EQ"
zbctl plugin add urn:zestins:push-to-talk
zbctl plugin add compressor --format clap
```

**show** prints the plugin's format and URI, whether it is on or bypassed, its node id, its latency, how much ZestBay holds it back to keep it in time with other paths, how often it took longer than its audio cycle, its presets, and every parameter and output.

**enable, disable, toggle, bypass, unbypass, start** print the plugin's state afterwards, such as `Zestins EQ: on, bypassed`. A plugin that isn't running normally also shows its state: `stopped`, `restarting`, `kept off` or `crash bypass`. See [Plugin Hosting](Plugin-Hosting) for what these mean.

**learn** works like pressing **MIDI** on a parameter in the plugin's window: the next controller or note that arrives on the plugin's MIDI input is assigned to the parameter. The plugin has to be running. See [MIDI and Keyboard Control](MIDI-and-Keyboard-Control).

```sh
zbctl plugin learn zestins_eq low_gain
```

#### plugin volume

```sh
zbctl plugin volume PLUGIN [PARAM] [--scale db|gain|range] [--max VALUE|default]
                   [--mute-mode lower|off|both] [--mute-switch PARAM|none]
zbctl plugin volume PLUGIN --clear
```

Pick the parameter that acts as a plugin's volume. Once picked, `zbctl volume`, `zbctl mute`, the mixer, the tray and the master volume all drive that parameter. See [Volume Control](Volume-Control).

| Option | What it does |
|--------|--------------|
| `PARAM` | The parameter to use as the volume |
| `--scale` | `db`: the parameter is in decibels and 100% is 0 dB. `gain`: a linear gain and 100% is 1.0. `range`: 0% to 100% covers the whole range. Guessed from the parameter when not given; `db` is only guessed for parameters that go below 0 |
| `--max` | What 100% is, in the parameter's own unit, for example `--max -12` for a dB volume. `--max default` puts it back |
| `--mute-mode` | What mute does: `lower` sets the volume parameter to its lowest value, `off` switches the plugin off (which makes it silent), `both` does both |
| `--mute-switch` | One of the plugin's on/off parameters to flip while muted; `none` stops that |
| `--clear` | Stop using a parameter as the volume |

With only `PLUGIN`, it shows the current choice. `--scale` without `PARAM` changes the scale of the parameter already picked.

```sh
zbctl plugin volume "Zestins Utility" gain
zbctl plugin volume "Zestins Utility" --max -12 --mute-mode both
zbctl plugin volume "Zestins Utility" --mute-switch mute
zbctl volume "Zestins Utility" 70%
```

### param

```sh
zbctl param PLUGIN
zbctl param PLUGIN PARAM [VALUE]
zbctl param PLUGIN PARAM --follow
```

With only `PLUGIN`, list its parameters and outputs: port index, symbol, value, range and name.

```text
     4  low_gain                         -6  -15 .. 15  Low
     5  low_freq                        120  40 .. 600  Low Freq
```

With `PARAM`, show one parameter. With a `VALUE`, set it:

| VALUE | Meaning |
|-------|---------|
| `-6` | Set to -6 |
| `=-3` | Always sets, even for a value starting with `+` or `-` |
| `+3` | Up by 3 |
| `-3` | Down by 3, except on a parameter that can go negative: there it sets -3 |
| `50%` | Set to halfway through its range |
| `+10%` or `-10%` | Up or down by 10% of its range |
| `min`, `max`, `default` | Its minimum, maximum or default |
| `on`, `off`, `toggle` | For switches: maximum, minimum, or the other one (`true`, `yes`, `false` and `no` also work) |

Values are kept inside the parameter's range. The change is saved like one made in the plugin's window.

```sh
zbctl param zestins_eq low_gain -6
zbctl param zestins_eq low_gain +1.5
zbctl param zestins_eq hp_freq default
zbctl param zestins_push_to_talk talk toggle
```

`--follow` keeps running and prints the value again each time it changes; see [Following a value](#following-a-value).

#### Plugin outputs

Some LV2 and LADSPA plugins report a state back, such as **Live** on Zestins Push to Talk or **Open** on Zestins Gate. ZestBay picks up the on/off, whole-number and choice outputs; meters are left out. They show in `zbctl param PLUGIN` under "outputs (read only)", and you can read one like a parameter:

```sh
zbctl param zestins_push_to_talk live
```

Outputs can be read but not set.

ZestBay also puts each of these outputs on the plugin's PipeWire node as a property named `zestbay.output.<symbol>`, updated when it changes: `1` or `0` for on/off outputs, a whole number for the rest. Any PipeWire tool can follow it without ZestBay's socket, for example `pw-mon`, or `pw-dump -m` for JSON.

### preset

```sh
zbctl preset PLUGIN
zbctl preset PLUGIN NAME
zbctl preset PLUGIN NAME --save
```

List a plugin's [presets](Plugin-Presets) (`*` marks the selected one, `(default)` the default), load one by name, or save the current settings as a preset with `--save`. The plugin has to be running.

```sh
zbctl preset zestins_eq
zbctl preset zestins_eq Vocal
zbctl preset zestins_eq "Late night" --save
```

### rules

```sh
zbctl rules [list|on|off|toggle|apply]
zbctl rules exclusive [on|off|toggle]
zbctl rules snapshot --yes
```

| Form | What it does |
|------|--------------|
| `zbctl rules` | Whether rules are on and exclusive, then each rule: short id, enabled or disabled, connect or block, source and target |
| `zbctl rules on` | Turn the [patchbay rules](Patchbay-Rules) on, and apply them straight away |
| `zbctl rules off` | Turn them off |
| `zbctl rules toggle` | Turn them on or off |
| `zbctl rules exclusive` | Show exclusive mode; with `on`, `off` or `toggle`, set it. In exclusive mode rules remove links they don't allow |
| `zbctl rules apply` | Apply the rules now. Fails when rules are off |
| `zbctl rules snapshot --yes` | Replace every rule with the current connections. Without `--yes` it refuses |

```text
Rules on, exclusive
  3f2a9c1d  enabled  connect Firefox -> Media Sink
```

### rule

```sh
zbctl rule enable|disable|toggle|remove ID
```

Change or remove one rule. `ID` is the rule's id or the start of it, as `zbctl rules` shows it.

```sh
zbctl rule disable 3f2a
zbctl rule remove 3f2a9c1d
```

### sessions and session

```sh
zbctl sessions
zbctl session [show]
zbctl session switch NAME
zbctl session create NAME
zbctl session delete NAME
```

| Form | What it does |
|------|--------------|
| `zbctl sessions` or `zbctl session` | List the [sessions](Sessions); `*` marks the open one. A session opened from a folder shows its path |
| `zbctl session switch live` | Switch to the session "live", live. It returns straight away; the switch finishes in the background |
| `zbctl session create live` | Create an empty session, without switching to it |
| `zbctl session delete live` | Delete a session that isn't open |

A switch is refused when the session doesn't exist, is already open, when another switch is running, while ZestBay is still starting up, or when ZestBay was started by a session manager (switch there instead).

While a switch is running, every command that changes something is refused with "ZestBay is switching sessions; try again in a moment." Commands that only read still work.

### subgraph

```sh
zbctl subgraph [list]
zbctl subgraph bypass SUBGRAPH [on|off|toggle]
zbctl subgraph unbypass SUBGRAPH
```

| Form | What it does |
|------|--------------|
| `zbctl subgraph` (or `zbctl subgraphs`) | List the [subgraphs](Subgraphs-and-Virtual-Devices): bypassed or on, how many plugins, the name, and the subgraph it is in |
| `zbctl subgraph bypass Listen` | [Bypass](Subgraphs-and-Virtual-Devices#bypass-a-subgraph) every plugin in "Listen", nested subgraphs included |
| `zbctl subgraph unbypass Listen` | Stop bypassing it. Plugins you bypassed yourself stay bypassed |
| `zbctl subgraph bypass Listen toggle` | Switch between the two, for a key binding |

A plugin bypassed by its subgraph shows as `bypassed` in `zbctl plugins`, with `(by its subgraph)` after its name.

### vdev

```sh
zbctl vdev [list]
zbctl vdev add NAME [--source] [--channels N]
zbctl vdev set VDEV [--name NAME] [--channels N]
zbctl vdev remove VDEV
```

| Form | What it does |
|------|--------------|
| `zbctl vdev` | List the [virtual devices](Subgraphs-and-Virtual-Devices): kind, channels, name and id |
| `zbctl vdev add "Comms Sink"` | Add a virtual sink with 2 channels |
| `zbctl vdev add "Stream Mic" --source --channels 1` | Add a virtual source (a microphone apps can record from) with 1 channel |
| `zbctl vdev set "Comms Sink" --name "Calls" --channels 4` | Rename it or change its channels |
| `zbctl vdev remove Calls` | Remove it |

Channels go from 1 to 16.

### ext

```sh
zbctl ext [list]
zbctl ext enable EXTENSION
zbctl ext disable EXTENSION
zbctl ext restart EXTENSION
zbctl ext run EXTENSION ACTION
zbctl ext search [WORD...] [--refresh]
zbctl ext install EXTENSION
zbctl ext uninstall EXTENSION
```

| Form | What it does |
|------|--------------|
| `zbctl ext` (or `zbctl extensions`) | List the installed [extensions](Extensions): name, version, state, what they may do, and the actions of the running ones |
| `zbctl ext enable chain-switcher` | Switch it on and start it. ZestBay starts it again each time it starts. |
| `zbctl ext disable chain-switcher` | Stop it and switch it off |
| `zbctl ext restart chain-switcher` | Stop it and start it again, also after it kept stopping |
| `zbctl ext run chain-switcher next` | Run one of its actions. Bind this to a key in your desktop's settings. |
| `zbctl ext search tray` | Search the [extension list](Extensions#install-an-extension) by name, author, description and tags. Without words it lists all of it. `--refresh` downloads the list again. |
| `zbctl ext install chain-switcher` | Download it from the list and check it. It stays off until you `enable` it. For one you have, this updates it, and restarts it if it is on. Waits until it is done; exits with 1 if it failed. |
| `zbctl ext uninstall chain-switcher` | Stop it and delete it. Its settings are kept. |

EXTENSION is the extension's id (its folder name) or its name. `install` takes the id as the list shows it.

### notify

```sh
zbctl notify TITLE [BODY]
```

Show a desktop notification from ZestBay, for example at the end of a script.

### watch

```sh
zbctl watch [EVENT...]
```

Keeps running and prints a line each time something changes: a node, plugin, subgraph or link is added, changed or removed, or the status changes (session, default node, rules). Give event families such as `plugin` or `subgraph`, or single events such as `node-added`, to see only those. `--json` prints each event as one line of JSON, the same as an [extension](Extensions#events) gets.

```sh
zbctl watch plugin subgraph
zbctl --json watch status | jq --unbuffered .status.session
```

It stops with status 1 when ZestBay quits, or when you press Ctrl+C.

### show, hide and toggle

```sh
zbctl show
zbctl hide
zbctl toggle
```

Show the window, hide it to the tray, or switch between the two.

### restart

```sh
zbctl restart [--no-wait]
```

Restart ZestBay with the same session, options and window state. `zbctl` waits until the new ZestBay answers and prints "ZestBay is back". If it hasn't come back within 30 seconds, `zbctl` says so and exits with status 1. `--no-wait` returns straight away.

A ZestBay started by a session manager has to be restarted from there.

### quit

```sh
zbctl quit
```

Quit ZestBay.

### completions

```sh
zbctl completions bash|zsh|fish|elvish|powershell
```

Print a completion script for your shell. The packages install these for you. To install one yourself:

```sh
zbctl completions bash > ~/.local/share/bash-completion/completions/zbctl
zbctl completions fish > ~/.config/fish/completions/zbctl.fish
```

For zsh, save `zbctl completions zsh` as `_zbctl` in a folder on your `fpath`.

## Output and scripting

### JSON output

`--json` prints ZestBay's reply as JSON, so scripts don't have to parse the text. Add it before or after the command:

```sh
zbctl --json nodes
zbctl volume Speakers --json
```

The most useful fields:

| Command | Fields |
|---------|--------|
| `status` | `version`, `session`, `sessionPath`, `configDir`, `rulesEnabled`, `exclusive`, `nodes`, `links`, `plugins`, `pluginsEnabled`, `pluginsBypassed`, `catalog`, `scanning`, `cpu`, `defaultNode`, `windowVisible`, `readOnly`, `osc`, `tempo`, `switchingSession`, `sessionManager` |
| `nodes` | A list. Each node has `id`, `name`, `pwName`, `key`, `type`, `media`, `virtual`, `default`, `inputs`, `outputs`, and when they apply `volume`, `muted`, `master`, `tray`, `hwVolume`, `hwMuted`, `mediaName` |
| `node` | The same as one entry of `nodes`, plus `ports` (each with `id`, `name`, `direction`, `media` and `links`) and `plugin` |
| `volume`, `master`, `master --mute` | `node`, `id`, `key`, `volume` (0.0 to 1.0), `db` (`null` when silent), `muted`, `hw`, and `param` for a plugin volume |
| `mute` | `node`, `id`, `muted`, `hw` |
| `plugins` | A list. Each plugin has `id`, `key` (its OSC key), `name`, `stableId`, `uri`, `format`, `nodeId`, `enabled`, `bypassed` (its own Bypass), `subgraphBypassed` (bypassed by a subgraph it is in), `state`, `preset`, `latency`, `delay`, `overruns` |
| `subgraph`, `subgraph bypass` | One subgraph, or a list of them. Each has `id`, `name`, `parent` (the name of the subgraph it is in, or `null`), `bypassed`, `bypassedAbove` (a subgraph around it is bypassed), `plugins` (including nested ones) and `nested` |
| `param PLUGIN PARAM` | `plugin`, and `param` with `index`, `symbol`, `name`, `value`, `min`, `max`, `default`, `toggle`, and `output: true` for an output |
| `param PLUGIN` | `plugin`, `params` and `outputs` |
| `tempo` | `bpm`, `beatsPerBar`, `beatUnit`, `followGraph`, `graph` (the graph's tempo, or `null`), and `effective` (the one plugins use) |
| `sessions` | `current`, `path`, `sessions` |
| `rules` | `enabled`, `exclusive`, `rules` |

Volumes are always 0.0 to 1.0 in JSON; multiply by 100 for percent.

### Exit status and errors

| Status | Meaning |
|--------|---------|
| 0 | Done |
| 1 | ZestBay refused the command (an unknown name, a value out of range, a blocked link), the connection broke, or a restart didn't come back |
| 2 | A usage error: an unknown command or option, a missing argument, or `rules snapshot` without `--yes` |
| 3 | ZestBay isn't running |

Errors go to standard error, starting with `zbctl:`. When ZestBay isn't running, `zbctl` also prints the socket it looked for, which helps when you use [several setups](#sockets-and-several-setups).

ZestBay handles commands on its UI timer (**Preferences › Timing › Poll interval**, 100 ms by default), so each command takes up to one tick. If ZestBay doesn't answer within 20 seconds, the command fails with "ZestBay did not answer in time".

### Following a value

```sh
zbctl param PLUGIN PARAM --follow
```

`--follow` keeps `zbctl` running. It prints the value once, then again each time it changes, checking ten times a second. It works for parameters and for [plugin outputs](#plugin-outputs). With `--json` it prints one compact JSON line per change, which suits `jq --unbuffered` and status bars.

It stops with status 1 if the plugin goes away, with status 3 if ZestBay quits, or when you press Ctrl+C.

## Scripting examples

### Volume keys

Bind your keyboard's volume keys to the master volume. In Hyprland:

```ini
bindel = , XF86AudioRaiseVolume, exec, zbctl master +5%
bindel = , XF86AudioLowerVolume, exec, zbctl master -5%
bindl = , XF86AudioMute, exec, zbctl master --mute
```

In Sway or i3:

```text
bindsym XF86AudioRaiseVolume exec zbctl master +5%
bindsym XF86AudioLowerVolume exec zbctl master -5%
bindsym XF86AudioMute exec zbctl master --mute
```

On desktops with a shortcut portal you can use **Global volume shortcuts** in **Preferences › Master volume** instead; see [Volume Control](Volume-Control).

Other keys work the same way:

```ini
bind = SUPER, F9, exec, zbctl plugin toggle zestins_eq
bind = SUPER, F10, exec, zbctl session switch live
bind = SUPER, F11, exec, zbctl toggle
```

### A status bar volume

A small script that prints the master volume:

```sh
#!/bin/sh
zbctl --json master | jq -r 'if .muted then "muted" else "\(.volume * 100 | round)%" end'
```

Save it as `~/.local/bin/zb-master`, make it executable, and use it in a Waybar custom module:

```json
"custom/zestbay": {
    "exec": "$HOME/.local/bin/zb-master",
    "interval": 2,
    "on-click": "zbctl master --mute",
    "on-scroll-up": "zbctl master +5%",
    "on-scroll-down": "zbctl master -5%"
}
```

### An on-air light

Zestins Push to Talk has a **Live** output that is on while your microphone is open. Follow it and react to each change:

```sh
zbctl --json param zestins_push_to_talk live --follow \
  | jq --unbuffered -r 'if .param.value > 0.5 then "on" else "off" end' \
  | while read -r state; do
      echo "Live is $state"
    done
```

Replace the `echo` with whatever turns your light on and off. As a Waybar module, a script that keeps printing updates one line at a time, so leave out `interval`:

```sh
#!/bin/sh
zbctl --json param zestins_push_to_talk live --follow \
  | jq --unbuffered -r 'if .param.value > 0.5 then "ON AIR" else "" end'
```

The same works for any parameter or output, such as **Open** on Zestins Gate (`zbctl param zestins_gate open --follow`).

### Wait for ZestBay at login

Status 3 means ZestBay isn't running yet, so a login script can wait for it:

```sh
until zbctl status > /dev/null 2>&1; do sleep 1; done
zbctl volume "Media Sink" 40%
```

## Sockets and several setups

ZestBay listens on a Unix socket in a folder only your user can open (the folder is mode 700, the socket mode 600):

| ZestBay started with | Socket |
|----------------------|--------|
| The default configuration folder | `$XDG_RUNTIME_DIR/zestbay/control.sock` |
| `--config-dir DIR` (or `ZESTBAY_CONFIG_DIR`) pointing anywhere else | `$XDG_RUNTIME_DIR/zestbay/control-<hash>.sock`, a name worked out from DIR |

Without `XDG_RUNTIME_DIR`, the folder is `zestbay-<your uid>` in the temporary folder (usually `/tmp`).

So several ZestBays with their own `--config-dir` each get their own socket. Point `zbctl` at one with the same `--config-dir`, or set `ZESTBAY_CONFIG_DIR`:

```sh
zestbay --config-dir ~/zestbay-test &
zbctl --config-dir ~/zestbay-test status
```

`--socket PATH` (or `ZESTBAY_SOCKET`) uses that socket directly and beats `--config-dir`.

## One ZestBay at a time

Per configuration folder, only one ZestBay runs. Starting `zestbay` again while it runs hands over to the running one:

- It shows the running window (unless you start it with `--hidden`) and exits.
- `zestbay --session live` switches the running ZestBay to the session "live".
- `zestbay --session-path DIR` can't be handed over: quit the running one first with `zbctl quit`.

This doesn't apply when a session manager starts ZestBay.

## Talking to the socket directly

`zbctl` sends one line of JSON per request and gets one line of JSON back. A program can do the same, for example:

```sh
echo '{"cmd":"status"}' | socat -t 2 - UNIX-CONNECT:"$XDG_RUNTIME_DIR/zestbay/control.sock"
```

The reply is `{"ok":true,"data":{...}}`, where `data` is what `zbctl --json` prints, or `{"ok":false,"error":"..."}`. For everything else, calling `zbctl --json` from your program is simpler.

A program that stays connected can also get events and add menu items; see [Extensions](Extensions#writing-an-extension).

## See also

- [OSC Remote Control](OSC-Remote-Control) for control from other devices.
- [Volume Control](Volume-Control) for the master volume, plugin volumes and tray icons.
- [Troubleshooting](Troubleshooting).
