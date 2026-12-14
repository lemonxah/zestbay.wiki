A session is one complete setup: the plugins you host, how everything is wired, your patchbay rules, subgraphs, virtual devices and the layout of the graph. Keep several, for example "studio", "live" and "streaming", and switch between them without restarting ZestBay. ZestBay can also run inside a session manager such as RaySession, next to your other audio programs.

<p align="center">
  <img src="https://raw.githubusercontent.com/lemonxah/zestbay/main/docs/screenshots/sessions-crop.png" alt="The session dropdown in the toolbar, listing live, streaming and studio, with New session…" width="600">
</p>

## What a session holds

Each session keeps its own copy of:

| Part | Saved in |
|------|----------|
| Plugins, with their parameters, state, port names and on/bypass state | `plugins.json`, `plugin-state/` |
| Wires to and from plugins, subgraphs and virtual devices, and MIDI wires | `links.json` |
| [Patchbay rules](Patchbay-Rules) and their backups | `rules.json`, `rule_backups/` |
| The [default node](Patchbay-Rules#the-default-node) | `default_node.txt` |
| [Subgraphs](Subgraphs-and-Virtual-Devices) and [virtual devices](Subgraphs-and-Virtual-Devices#virtual-devices) | `subgraphs.json`, `virtual_devices.json` |
| [MIDI mappings](MIDI-and-Keyboard-Control) | `midi_mappings.json` |
| [Volume](Volume-Control) settings: volume parameters, the master volume node and the tray volume icons | `volume.json` |
| [Plugin tempo](Plugin-Tempo) | `tempo.json` |
| Node positions, pinned and hidden nodes, node colours, meters snapped onto ports, pan and zoom | `layout.json`, `pinned.json`, `hidden.json`, `node-style.json`, `docked-meters.json`, `viewport.json` |

Shared by every session:

- [Preferences](Preferences), including **Exclusive mode**, auto-learn and the theme,
- the window's position and size,
- [plugin presets](Plugin-Presets), and which preset each plugin has selected,
- keyboard bindings for parameters,
- remembered hardware volume levels,
- [custom themes](Themes),
- subgraph templates.

[Configuration Files](Configuration-Files) describes every file.

## Switch sessions

1. Click the session name next to **Current Session** in the toolbar.
2. Pick another session from the list.
3. ZestBay asks **Switch session?**. Click **Switch**.

Or open **Preferences › Session** and click the switch button on a session's row. That switches without asking.

What happens when you switch:

- ZestBay saves the open session, including the state of every plugin.
- It stops the session's plugins and removes its subgraphs' inputs and outputs and its virtual devices. Sound through ZestBay's plugins stops for a few seconds.
- It loads the other session the way it does at startup: plugins, wires, rules, subgraphs, virtual devices and layout.
- The new session's rules apply as soon as it has loaded. With **Exclusive mode** on, connections the new rules don't allow are removed.
- A message tells you when the new session is open.

Switching is refused while ZestBay is still starting up (scanning or loading plugins). Wait a moment and try again. The session you switch to is remembered, and opens the next time you start ZestBay.

## Create a session

- **From the toolbar:** open the session list › **New session…**, type a name and click **Create and switch**. The new session starts empty, and ZestBay saves the open one and switches to it.
- **From Preferences › Session:** type a name under **New session name** and click **Create**. This creates the session without switching to it.
- **From a terminal:** `zbctl session create studio`.

Session names are folder names, so a few rules apply:

- no `/` or `\`,
- not starting with a dot,
- no spaces at the start or end,
- at most 100 characters.

To start a new session from an existing one, copy its folder with a file manager (see [Copy, back up or share a session](#copy-back-up-or-share-a-session)).

## Delete a session

Click the dustbin next to a session in the toolbar list, or the dustbin on its row in **Preferences › Session**. ZestBay asks first. The whole session folder is deleted: plugins, wires, rules, backups and layout. Presets and preferences are kept. The open session can't be deleted; switch to another one first.

From a terminal: `zbctl session delete studio`.

## Which session opens at start

ZestBay opens the session you last switched to. That name is kept in the file `current_session`. When that session no longer exists, or you never switched, it opens `default`.

## Start a session from the command line

```sh
zestbay --session studio                 # open "studio" for this run, created if missing
zestbay --profile studio                 # the same
zestbay --session-path /path/to/folder   # use any folder as the session for this run
zestbay --list-sessions                  # print the saved sessions; * marks the one that opens by default
```

`--session` and `--session-path` apply to that run only. They don't change which session opens by default. With `--session-path`, **Preferences › Session** reads **Current: opened from a folder**, and the toolbar shows the folder's name.

When ZestBay is already running, starting it again doesn't open a second copy:

- `zestbay --session studio` switches the running ZestBay to "studio". The session has to exist already.
- `zestbay --session-path …` is refused. A folder session can only be opened at startup, so quit ZestBay first.

With `--no-save` (or `--read-only`) you can open and switch sessions, but nothing is saved, and sessions can't be created or deleted.

## Remote control

| Tool | Command | What it does |
|------|---------|--------------|
| [zbctl](zbctl) | `zbctl sessions` | List the sessions |
| | `zbctl session` | Show the open session and its folder |
| | `zbctl session switch live` | Switch to "live" |
| | `zbctl session create live` | Create an empty session |
| | `zbctl session delete live` | Delete a session that isn't open |
| [OSC](OSC-Remote-Control) | `/zestbay/sessions` | Replies with one `/zestbay/session` message per session: its name and 1 for the open one, 0 for the others |
| | `/zestbay/session/load "live"` | Switch to "live" |

## Copy, back up or share a session

Every session is a folder, `~/.config/zestbay/sessions/<name>/`. The list of sessions is simply the list of folders, so you can manage them with a file manager:

- **Back up** a session by copying its folder somewhere safe.
- **Copy** a session by copying its folder next to it under a new name. It shows up in the list straight away.
- **Rename** a session by renaming its folder, while it isn't the open one. If it was the session that opens at start, switch to it once under its new name, otherwise `default` opens next time.
- **Share** a session by sending the folder. The other computer needs the same plugins installed. Presets and preferences are not in the folder.

See [Configuration Files](Configuration-Files) for what each file holds, and how to move your whole setup.

## First run after updating

If you used ZestBay before it had sessions, your setup is copied into a session called `default` the first time it starts. The old files stay where they were, untouched.

## Session managers (RaySession, NSM, Agordejo)

ZestBay works as a client of any session manager that speaks the [NSM protocol](https://new-session-manager.jackaudio.org/api/index.html): RaySession, New Session Manager (`nsmd` with `nsm-legacy-gui`) and Agordejo. The session manager starts ZestBay next to your other programs, such as guitarix or non-mixer-xt, and saves, reopens and closes them all together.

### Add ZestBay to a session

- **RaySession:** **Add Executable** and type `zestbay`.
- **NSM or Agordejo:** add a client with the executable `zestbay`.

There is nothing else to set up. The session manager starts ZestBay with `NSM_URL` set, and ZestBay joins in.

### Where it saves

The session manager gives ZestBay its own folder inside the session, for example `<session>/ZestBay.nABCD/`. ZestBay uses that folder as its session: plugins with their state, wires, patchbay rules, subgraphs, virtual devices, MIDI mappings, volumes, layout and view. Your preferences, presets, themes and subgraph templates stay shared in `~/.config/zestbay/`.

`--session` and `--session-path` are ignored when a session manager starts ZestBay.

### Saving and closing

- Saving in the session manager saves ZestBay too, plugin state included.
- Closing the session stops ZestBay straight away, as the protocol asks.

### The window

ZestBay's window is optional under a session manager. Show or hide it from ZestBay's entry in the session manager.

- The first time, ZestBay starts with its window hidden.
- After that it opens the way it was when the session was last saved (kept in `nsm.json` in its folder).
- Closing the window only hides it.

### Switching sessions

Switch sessions in the session manager, not in ZestBay. While a session manager runs ZestBay, ZestBay's own session switching (toolbar, Preferences, `zbctl`, OSC) is refused with a message, and so is `zbctl restart`. The session manager starts ZestBay again with the other session's folder.

`zbctl status` shows which session manager runs ZestBay.

### Run one ZestBay

Quit your usual ZestBay before you open a session that contains one. Two copies would both host plugins and enforce patchbay rules on the same graph.
