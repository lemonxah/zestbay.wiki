ZestBay can be controlled over OSC (Open Sound Control) on UDP. Use it to switch plugins on and off, move parameters, load presets, set volumes, set the plugin tempo and switch sessions from another program or device: TouchOSC on a tablet, a stage controller, a script, or `oscsend` in a terminal.

OSC cannot make or remove links, add or remove plugins, or quit ZestBay. Links are not controllable by design. For full control from the same computer, use [zbctl](zbctl) instead; it needs no network port at all.

## Turning it on

1. Open **Preferences › Remote control (OSC)**.
2. Turn on **Enable OSC**. ZestBay starts listening straight away; there is nothing to restart.
3. Leave **UDP port** at 9000 unless something else uses it.
4. To control ZestBay from another device (a phone or tablet), also turn on **Accept from other devices**. Read [Security](#security) first.

| Setting | Default | What it does |
|---------|---------|--------------|
| **Enable OSC** | Off | Listen for OSC messages. Changes apply immediately. |
| **UDP port** | 9000 | The port ZestBay listens on, from 1024 to 65535. |
| **Accept from other devices** | Off | Off: listen on `127.0.0.1`, so only programs on this computer can reach it. On: listen on every IPv4 network interface (`0.0.0.0`). |

Changing any of the three restarts the listener at once. If the port is already taken, ZestBay shows an error such as "OSC could not listen on port 9000" and OSC stays off until you pick a free port.

The settings section also shows a short list of the addresses below, so you have them at hand.

### For one run only

Two command-line options override the settings without changing them:

| Option | Effect |
|--------|--------|
| `zestbay --osc-port 9001` | Turn OSC on at port 9001 for this run, whatever **Enable OSC** and **UDP port** say. **Accept from other devices** still applies. The port must be 1024 or higher. |
| `zestbay --no-osc` | Turn OSC off for this run. **Enable OSC** has no effect until you start ZestBay again without it. |

You can't give both at once.

## Security

There is no password and no encryption. Anyone who can send a UDP packet to the port can switch your plugins, change their settings, change volumes, load presets, change the tempo and switch sessions.

- With **Accept from other devices** off (the default), only programs on this computer can reach it.
- Turn **Accept from other devices** on only on a network you trust, such as your home network or a private studio network. Never on public Wi-Fi.
- If your computer runs a firewall, it has to allow incoming UDP on the port for other devices to reach ZestBay. You can use the firewall to allow only your controller's address.

## Names in addresses

Most addresses name a plugin, a parameter or a node. ZestBay folds names into a simple form so they fit in an OSC address: lowercase letters and digits are kept, and every run of anything else (spaces, punctuation, accented letters) becomes one `_`, with none at the start or end.

| Name in ZestBay | In an address |
|-----------------|---------------|
| Reverb 1 | `reverb_1` |
| LSP Compressor (stereo) | `lsp_compressor_stereo` |
| Zestins EQ | `zestins_eq` |

ZestBay folds what you send the same way, so `Reverb-1` also finds "Reverb 1". The folded form is still the safest thing to send.

### `<plugin>`

- The plugin's name as shown in ZestBay, folded. If you [renamed](Renaming-Nodes-and-Ports) the plugin, use the new name.
- Or the plugin's stable id, exactly as it is (`zbctl --json plugins` shows it as `stableId`).

If two plugins fold to the same name, ZestBay uses one of them. Rename one so each has its own name.

### `<param>`

ZestBay tries these in order:

1. The parameter's symbol, ignoring case (`threshold`, `low_gain`).
2. The parameter's name, folded (`Low Cut` is `low_cut`).
3. The parameter's port index, as a number (`4`).

`/zestbay/plugin/<plugin>/params` lists every parameter with its symbol and name.

### `<subgraph>`

- The subgraph's name, folded.
- Or its id, exactly as it is (`zbctl --json subgraph` shows it as `id`).

### `<extension>`

- The [extension's](Extensions) id (its folder name), or its name.

### `<node>`

Only nodes that have a volume can be named: devices and streams with a PipeWire volume, and plugins that have a [volume parameter](Volume-Control). ZestBay tries these in order:

1. The node's id (`48`).
2. Its ZestBay key, folded: the node type and name together, such as `sink_speakers`, `source_usb_mic`, `streamout_firefox` or `streamin_obs`. For a plugin it is `plugin_` followed by its stable id. Use this when a sink and a stream share a name.
3. Its name, folded (`speakers`, `firefox`, `media_sink`). When a name matches several nodes, ZestBay prefers, in this order: a sink, an app's playback stream, a plugin, a duplex device, a source, then anything else.

`/zestbay/nodes` lists every node you can name, with its key.

## Address reference

Every address starts with `/zestbay/`. Unknown addresses and messages with the wrong arguments are ignored.

### Plugins

| Address | Arguments | What it does |
|---------|-----------|--------------|
| `/zestbay/plugin/<plugin>/enable` | `1` or `0`; none means `1` | Turn the plugin on or off. Off is a hard off: the plugin is silent, no audio or MIDI passes. |
| `/zestbay/plugin/<plugin>/bypass` | `1` or `0`; none means `1` | Bypass the plugin or stop bypassing it. Bypassed audio and MIDI pass through unprocessed. |
| `/zestbay/plugin/<plugin>/toggle` | none, or `1` | Flip the plugin on or off. A `0` is ignored, so a button that sends 1 on press and 0 on release toggles once per press. |
| `/zestbay/plugin/<plugin>/param/<param>` | a number | Set the parameter in its own units. Values outside its range are clamped to its minimum or maximum. |
| `/zestbay/plugin/<plugin>/param/<param>/normalized` | a number from 0.0 to 1.0 | Set the parameter as a fraction of its range: 0.0 is its minimum, 1.0 its maximum. Values outside 0 to 1 are clamped. |
| `/zestbay/plugin/<plugin>/preset` | a string | Apply a saved [preset](Plugin-Presets) by its exact name. This is the same as picking it in the UI, port names included. The plugin has to be running. |
| `/zestbay/plugin/<plugin>/params` | none | Query: list the plugin's parameters. |
| `/zestbay/plugins` | none | Query: list the loaded plugins. |

### Subgraphs

| Address | Arguments | What it does |
|---------|-----------|--------------|
| `/zestbay/subgraph/<subgraph>/bypass` | `1` or `0`; none means `1` | [Bypass](Subgraphs-and-Virtual-Devices#bypass-a-subgraph) every plugin in the subgraph, nested subgraphs included, or stop bypassing them. Plugins you bypassed yourself stay bypassed. |

### Extensions

| Address | Arguments | What it does |
|---------|-----------|--------------|
| `/zestbay/ext/<extension>/<action>` | none or `1`; `0` is ignored | Run one of a running [extension's](Extensions) actions. `0` is ignored so a button runs it once, on press. |

### Volume

| Address | Arguments | What it does |
|---------|-----------|--------------|
| `/zestbay/node/<node>/volume` | a number from 0.0 to 1.0, or none | Set the node's volume. With no argument, reply with its volume. |
| `/zestbay/node/<node>/mute` | `1` or `0`, or none | Mute or unmute the node. With no argument, toggle. |
| `/zestbay/master/volume` | a number from 0.0 to 1.0, or none | Set the [master volume](Volume-Control). With no argument, reply with it. |
| `/zestbay/master/step` | a number | Move the master volume by that many steps; negative goes down. |
| `/zestbay/master/up` | none, or `1` | One step up. A `0` is ignored, so a push button steps once per press. |
| `/zestbay/master/down` | none, or `1` | One step down. A `0` is ignored. |
| `/zestbay/master/mute` | `1` or `0`, or none | Mute or unmute the master volume. With no argument, toggle. |
| `/zestbay/nodes` | none | Query: list the nodes that have a volume. |

Volumes use the same 0 to 100% scale as the sliders in ZestBay and `zbctl volume`: 0.4 is 40%. The scale is not linear in decibels. For a device or an app, 1.0 is 0 dB, 0.5 is about -18 dB and 0 is silent; for a plugin, 1.0 is whatever its volume's 100% is set to. Values above 1.0 are clamped to 1.0.

The master volume is the node you marked as master, or the default node when none is marked (see [Volume Control](Volume-Control)). One step is **Volume step (%)** in **Preferences › Master volume** (5% by default), or **Volume step (dB)** (2 dB by default) while **Show volumes in dB** is on. `/zestbay/master/step` rounds to whole steps, and any number that is not 0 moves at least one step, so `0.3` is one step up. `0` does nothing.

Master volume and master mute changes show the volume pop-up, if **Volume pop-up** is on. Node volume changes don't.

### Tempo

| Address | Arguments | What it does |
|---------|-----------|--------------|
| `/zestbay/tempo` | a number, or none | Set the [plugin tempo](Plugin-Tempo) in BPM, from 20 to 400 (values outside are clamped). With no argument, reply with the tempo. |
| `/zestbay/tempo/tap` | none, or `1` | One tap of tap tempo. A `0` is ignored, so a push button taps once per press. |

Tap tempo needs at least two taps. ZestBay averages up to the last five taps and rounds to 0.1 BPM. A gap of more than two seconds starts counting again.

### Sessions

| Address | Arguments | What it does |
|---------|-----------|--------------|
| `/zestbay/session/load` | a string | Switch to another [session](Sessions), live. |
| `/zestbay/sessions` | none | Query: list the sessions. |

A session switch fails, with a `/zestbay/error` reply, when the session doesn't exist, when it is already open, when another switch is still running, when ZestBay is still starting up, or when ZestBay was started by a session manager such as RaySession (switch there instead).

## Argument types

- Numbers can be sent as float, double, int, 64-bit int or boolean (`T` is 1, `F` is 0). A string is not a number.
- On/off arguments (`enable`, `bypass`, `mute`) count anything above 0.5 as on. A fader at exactly 0.5 counts as off.
- Strings (preset and session names) must be OSC strings.
- Only the first argument is used. Extra arguments are ignored.
- Bundles are accepted. Each message in a bundle is handled in order.

## Replies

Queries are answered with one or more messages sent back to the address and port the query came from. Set commands get no reply, except a failed session switch.

| You send | ZestBay replies |
|----------|-----------------|
| `/zestbay/plugins` | `/zestbay/plugin <plugin> <name> <enabled 0/1> <bypassed 0/1>`, one message per plugin |
| `/zestbay/plugin/<plugin>/params` | `/zestbay/param <plugin> <symbol> <name> <value> <min> <max>`, one per parameter |
| `/zestbay/nodes` | `/zestbay/node <node key> <name> <volume 0.0-1.0> <muted 0/1>`, one per node with a volume |
| `/zestbay/node/<node>/volume` with no argument | `/zestbay/volume <node key> <volume> <muted 0/1>` |
| `/zestbay/master/volume` with no argument | `/zestbay/master <name> <volume> <muted 0/1>` |
| `/zestbay/tempo` with no argument | `/zestbay/tempo <bpm> <beats per bar> <beat unit>` |
| `/zestbay/sessions` | `/zestbay/session <name> <open 0/1>`, one per session |
| `/zestbay/session/load` that fails | `/zestbay/error <message>` |

Notes:

- `<plugin>` and `<node key>` in replies are already in the folded form, ready to paste into an address.
- `/zestbay/param` lists parameters only. Plugin outputs (such as **Live** on Push to Talk) are not included; read those with [zbctl](zbctl#plugin-outputs).
- The tempo reply is the tempo plugins are using right now. When **follow** is on and another app has put a tempo on the PipeWire graph, that is the one you get.
- Nothing is sent unless you ask. ZestBay does not push changes to your controller, so a fader on a tablet won't move when you change the same volume in ZestBay.
- When a plugin or node isn't found, nothing is sent back.

## Examples

### oscsend (liblo)

`oscsend` comes with liblo (the `liblo` package on most distributions). The form is `oscsend HOST PORT ADDRESS [TYPES] [VALUES]`, where `i` is an int, `f` a float and `s` a string.

```sh
oscsend localhost 9000 /zestbay/plugin/reverb_1/enable i 0
oscsend localhost 9000 /zestbay/plugin/reverb_1/toggle
oscsend localhost 9000 /zestbay/plugin/zestins_eq/param/low_gain f -6
oscsend localhost 9000 /zestbay/plugin/zestins_eq/param/low_gain/normalized f 0.5
oscsend localhost 9000 /zestbay/plugin/zestins_eq/preset s "Vocal"
oscsend localhost 9000 /zestbay/node/firefox/volume f 0.4
oscsend localhost 9000 /zestbay/node/firefox/mute i 1
oscsend localhost 9000 /zestbay/master/step i -1
oscsend localhost 9000 /zestbay/master/mute
oscsend localhost 9000 /zestbay/tempo f 128
oscsend localhost 9000 /zestbay/session/load s "live"
```

`oscsend` sends and exits, so it can't show replies. Use the Python script below for queries.

### Python (python-osc)

Install python-osc (`pip install python-osc`, or your distribution's `python-osc` package). For messages that need no reply, the simple client is enough:

```python
from pythonosc.udp_client import SimpleUDPClient

zestbay = SimpleUDPClient("127.0.0.1", 9000)
zestbay.send_message("/zestbay/node/firefox/volume", 0.4)
zestbay.send_message("/zestbay/plugin/zestins_eq/param/low_gain", -6.0)
zestbay.send_message("/zestbay/plugin/zestins_eq/preset", "Vocal")
```

Replies come back to the port the query was sent from, so to read them, send and receive on the same socket:

```python
import socket
import sys

from pythonosc.osc_message import OscMessage
from pythonosc.osc_message_builder import OscMessageBuilder

ZESTBAY = ("127.0.0.1", 9000)

sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
sock.settimeout(0.5)


def send(address, *args):
    builder = OscMessageBuilder(address=address)
    for arg in args:
        builder.add_arg(arg)
    sock.sendto(builder.build().dgram, ZESTBAY)


def replies():
    while True:
        try:
            data, _ = sock.recvfrom(65536)
        except socket.timeout:
            return
        message = OscMessage(data)
        yield message.address, message.params


send(sys.argv[1], *sys.argv[2:])
for address, params in replies():
    print(address, *params)
```

Save it as `zb-osc.py` and run, for example:

```sh
python3 zb-osc.py /zestbay/plugins
python3 zb-osc.py /zestbay/plugin/zestins_eq/params
python3 zb-osc.py /zestbay/nodes
python3 zb-osc.py /zestbay/tempo
```

Arguments given on the command line are sent as strings, which is right for `preset` and `session/load`. For numbers, call `send()` from your own code with real numbers.

ZestBay handles OSC on its UI timer (see [How messages are handled](#how-messages-are-handled)), so a reply can take up to one poll interval to arrive. The half-second timeout leaves plenty of room.

### TouchOSC and other control surfaces

Any app or device that sends OSC over UDP works. The steps are the same everywhere; the menus differ per app.

1. In ZestBay, turn on **Enable OSC** and **Accept from other devices**.
2. Find your computer's address on the local network (for example with `ip -4 addr`).
3. In the controller's connection settings, choose OSC over UDP, enter your computer's address as the host and 9000 as the port it sends to.
4. Give each control an address from the tables above. Send the folded names; `/zestbay/plugins` and `/zestbay/nodes` tell you what they are.

Controls that map well:

| Control | Address | Sends |
|---------|---------|-------|
| Fader | `/zestbay/node/firefox/volume` | 0.0 to 1.0 |
| Fader | `/zestbay/master/volume` | 0.0 to 1.0 |
| Fader | `/zestbay/plugin/zestins_eq/param/low_gain/normalized` | 0.0 to 1.0 |
| Toggle button | `/zestbay/plugin/reverb_1/enable` | 1 when on, 0 when off |
| Toggle button | `/zestbay/plugin/reverb_1/bypass` | 1 when on, 0 when off |
| Toggle button | `/zestbay/node/firefox/mute` | 1 when on, 0 when off |
| Push button | `/zestbay/plugin/reverb_1/toggle` | 1 on press, 0 on release |
| Push buttons | `/zestbay/master/up` and `/zestbay/master/down` | 1 on press, 0 on release |
| Push button | `/zestbay/tempo/tap` | 1 on press, 0 on release |

Use the `/normalized` form for parameter faders: a fader sends 0 to 1 and ZestBay maps it onto the parameter's own range.

Since ZestBay doesn't send state back on its own, a controller layout shows what you last sent from it, not what ZestBay currently has. Change things from one place at a time, or send the queries to refresh.

## How messages are handled

- **Timing.** ZestBay applies OSC messages on its UI timer, **Poll interval** in **Preferences › Timing** (100 ms by default, 16 ms at the lowest). Lower it for snappier response, at some CPU cost.
- **Fast faders.** When the same parameter arrives several times before ZestBay gets to it, only the newest value is applied, so a fast fader doesn't pile up a backlog. The same goes for a node's volume and for the master volume. Buttons and other commands are never merged, and their order is kept.
- **Limits.** Up to 128 messages are applied per tick, and up to 1024 can wait. When the queue is full, the oldest waiting parameter change makes room.
- **Saving.** Plugin changes are saved the same way as changes made in the UI. The tempo is saved too.
- **Session switches.** While a session switch is running, every message except `/zestbay/sessions` is ignored.

## Troubleshooting

- **Nothing happens.** Check that **Enable OSC** is on and that ZestBay didn't report a port error. Check the folded name with `/zestbay/plugins` or `/zestbay/nodes`. Start ZestBay with `-v` to log every ignored message and the reason, such as `OSC: ignored /zestbay/plugin/eq/param/gain from 127.0.0.1:50123: parameter needs a number argument`.
- **Works on this computer but not from a tablet.** Turn on **Accept from other devices**, check the host address in the controller, and check that the firewall allows UDP on the port.
- **A node is not found.** Only nodes with a volume can be named. A plugin needs a [volume parameter](Volume-Control) first.
- **A preset doesn't load.** The name has to match exactly, and the plugin has to be running.
- **No replies.** Replies go to the address and port the query came from. Some controllers send from one port and listen on another, and then they won't see the replies.

See [Troubleshooting](Troubleshooting) for more.
