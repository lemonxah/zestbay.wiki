Extensions are small programs that add to ZestBay: items in the tray menu, items in a node's right-click menu, and actions you can run from a key, a script or OSC. They can also react when something changes, like a plugin being bypassed or a device appearing.

An extension is a separate program. ZestBay starts it, and it talks to ZestBay over the same socket [zbctl](zbctl) uses, one line of JSON per message. It can be written in any language that can open a Unix socket and read and write JSON: Python, Rust, Go, Node, Lua and so on. Nothing from an extension is loaded into ZestBay itself, so an extension that crashes or hangs can't take ZestBay down with it.

## Install an extension

Open the menu button (☰) › **Extensions…**. The **Extensions** window has two pages: **Installed** and **Browse**. **Browse** lists every extension in the [zestbay-extensions](https://github.com/lemonxah/zestbay-extensions) repository. Search by name, author or tag, read what one does (**Code** opens its page), and press **Install**. ZestBay downloads it and checks every file against the list's checksum. A new extension is off until you switch it on under **Installed** (or with `zbctl ext enable`); none are on by default. Updating one that is on restarts it with the new version.

When the list has a newer version of an extension you have, both pages show **Update** and an **update** badge, and the window's title line counts the updates. Updating keeps the extension's settings. **Uninstall** stops it and deletes it; its settings in `extension-data` are kept, in case you install it again.

The same from a terminal:

```sh
zbctl ext search tray          # search the list (all of it without a word)
zbctl ext install chain-switcher
zbctl ext uninstall chain-switcher
zbctl ext                      # what you have
zbctl ext enable chain-switcher
zbctl ext disable chain-switcher
zbctl ext restart chain-switcher
```

An extension that needs a program you don't have, such as `python3`, says so on both pages.

### Install one by hand

An extension that isn't in the list is one folder with an `extension.json` in it. Press **Open folder** in the Extensions window (it is `~/.config/zestbay/extensions/`, inside your [configuration folder](Configuration-Files)) and put the folder in there. The folder's name is the extension's id. Switch it on under **Installed**: like every extension, it is off until you do.

ZestBay remembers which extensions are on and starts them each time it starts.

### What the list shows

| State | Meaning |
|-------|---------|
| **off** | Switched off |
| **starting** | Started, and ZestBay is waiting for it to say hello |
| **running** | Running and connected |
| **restarting** | It stopped, and ZestBay starts it again in a moment. The reason is shown after it. |
| **stopped** | It stopped four times within a minute, or couldn't be started at all, so ZestBay left it off. Press **Restart** (or `zbctl ext restart`) once you've fixed it. |
| **can't run** | Its `extension.json` is missing something or asks for a newer ZestBay. The reason is shown after it. |
| **running outside ZestBay** | A program you started yourself said hello with this id. See [Developing](#developing). |

When an extension stops, ZestBay starts it again after 1, 2 and then 4 seconds. Whatever the extension prints goes to ZestBay's own output, so run ZestBay from a terminal to see it.

### Trust

An extension runs as you, with everything you can do on your computer. Only install extensions you trust, the same as any other program.

The badge next to the name shows what the extension asked for in its `extension.json`:

- **read only**: it can read the graph and get events, and add its own menu items and actions, but ZestBay refuses requests from it that change anything.
- **can change your setup**: it asked for the `control` permission, so it can also connect, bypass, change volumes, switch sessions and so on, the same as `zbctl`.

This is not a sandbox. It stops a read-only extension from changing things by mistake, but a program running as you can still open its own connection to the socket.

## What an extension can add

- **Tray menu.** A submenu named after the extension, with items, checkmarks, radio choices, separators and submenus. An extension can also put its items straight into the tray menu instead of a submenu. They sit above **Preferences…**.
- **Node menu.** Items under **Extensions ›** in a node's right-click menu, for plugins, subgraphs, virtual devices, devices or app streams.
- **Actions.** Named commands. Run one with `zbctl ext run EXTENSION ACTION`, which you can bind to a key in your desktop's settings, or with the OSC address `/zestbay/ext/<extension>/<action>`. `zbctl ext` lists each running extension's actions.

## Ready-made extensions

These five are in the extension list. They are written in Python with only the standard library, so they need `python3`, and they are short enough to read and change.

### Chain switcher

Pick one active chain from the tray, a bit like switching presets.

- Every top-level [subgraph](Subgraphs-and-Virtual-Devices) is a chain.
- The tray gets a **Chain switcher** submenu with **None (all bypassed)** and each chain. Picking a chain [bypasses](Subgraphs-and-Virtual-Devices#bypass-a-subgraph) all the other chains and stops bypassing the one you picked. **Next chain** steps through them.
- Right-click a top-level subgraph › **Extensions › Make this the active chain** does the same.
- Actions: `next`, `previous` and `off`.

Put the chains one after another (for example sink › Music › Movie › Voice › headphones). Bypassed chains pass audio through unprocessed, so the one you picked is the only one you hear. Bypassed plugins keep running, so they still use CPU.

### Session switcher

Every [session](Sessions) as a choice in the tray; pick one to switch to it. Sessions you create later show up after the next switch, or after **Refresh list**. Actions: `next` and `previous`, to step through the sessions from a key.

### Plugin toggles

Every loaded plugin as a checkmark in the tray: ticked means it is processing, unticked means it is bypassed. Plugins that are off are marked **(off)**, and plugins bypassed by their subgraph say so. **Bypass all** and **Stop bypassing all** are at the bottom.

### Device triggers

Do something when a device or an app appears or goes away: set the [default node](Graph-View), bypass subgraphs or stop bypassing them, mute or unmute nodes, or switch session. For example, plug in your headphones and the headphone EQ comes on, the speaker EQ is bypassed, and new apps play to the headphones.

The triggers are in `triggers.json`, in the extension's data folder (`~/.config/zestbay/extension-data/device-triggers/`). The tray submenu's **Open triggers.json** creates it if needed and opens it; **Reload triggers** reads it again after you save it.

```json
{
  "triggers": [
    {
      "device": "Headphones",
      "when": "added",
      "default": "Headphones",
      "unbypass": ["Headphone EQ"],
      "bypass": ["Speaker EQ"]
    },
    {
      "device": "Headphones",
      "when": "removed",
      "default": "Speakers",
      "unbypass": ["Speaker EQ"],
      "bypass": ["Headphone EQ"]
    },
    { "device": "Discord", "when": "added", "at_start": false, "unmute": ["Mic"] },
    { "device": "USB Audio Interface", "when": "added", "session": "studio" }
  ]
}
```

| Field | What it is |
|-------|------------|
| `device` | Part of the node's name, as `zbctl nodes` shows it, not case-sensitive. Apps count too. |
| `when` | `added` (the default) or `removed` |
| `at_start` | For `added`: also run when the extension starts and the node is already there. On unless set to `false`. |
| `default` | A node to make the default node |
| `bypass`, `unbypass` | Subgraphs to bypass or stop bypassing |
| `mute`, `unmute` | Nodes to mute or unmute |
| `session` | A session to switch to. A trigger with a session does only that, since the other session has its own setup. |

The submenu shows how many triggers there are and what the last one did. **Paused** stops them until you untick it. Actions: `pause` (switches between paused and running) and `reload`. A copy of the example above is in the extension's folder as `triggers.example.json`.

### Notifier

Desktop notifications:

- when a plugin crashes, stops, or is kept off after crashing again and again;
- when a device is connected or removed;
- when an app starts or stops playing or recording (off by default).

Switch each one on or off in its tray submenu. It is read only: it only listens.

## Writing an extension

The quickest start is the [zestbay-extensions](https://github.com/lemonxah/zestbay-extensions) repository: copy `examples/hello`, which uses the Python SDK there. Its README explains the SDK and how to get your extension into the list. To add it, open a pull request; once it is merged, everyone can install it from the Extensions window.

### extension.json

```json
{
  "name": "Chain switcher",
  "description": "Pick the active top-level subgraph from the tray.",
  "version": "1.0.0",
  "author": "lemonxah",
  "license": "MIT",
  "tags": ["tray", "subgraphs"],
  "command": ["python3", "main.py"],
  "requires": ["python3"],
  "protocol": 1,
  "permissions": ["control"]
}
```

| Field | Needed | What it is |
|-------|--------|------------|
| `name` | yes | Shown in the Extensions window and as the tray submenu's title |
| `command` | yes | The program and its arguments. A program with a `/` in it is relative to the extension's folder (`"./my-extension"`); otherwise it is looked up on your `PATH` (`"python3"`). It runs in the extension's folder. |
| `description` | no | One line shown in the Extensions window |
| `version` | no | Shown in the Extensions window. Updates are offered when the list has a higher one. |
| `author`, `license`, `homepage`, `tags` | no | Shown in the extension list. `homepage` is the page **Code** opens. |
| `requires` | no | Programs it needs on your `PATH`. ZestBay warns when one is missing. |
| `protocol` | no | The extension protocol it was written for, 1 by default. ZestBay refuses to start an extension that needs a newer protocol than it has. |
| `permissions` | no | `["control"]` to be allowed to change things. Without it the extension is read only. |

The folder name is the id: letters, digits, `-`, `_` and `.`.

### What ZestBay gives the program

| Variable | Value |
|----------|-------|
| `ZESTBAY_SOCKET` | The control socket to connect to |
| `ZESTBAY_EXTENSION` | The extension's id |
| `ZESTBAY_PROTOCOL` | The protocol version this ZestBay speaks |
| `ZESTBAY_EXTENSION_DATA` | A folder for the extension's own settings and data, `~/.config/zestbay/extension-data/<id>/`. ZestBay creates it. Keep files here, not in the extension's own folder. |
| `ZESTBAY_CONFIG_DIR` | ZestBay's configuration folder |

Standard input is empty. The program gets SIGTERM when it is switched off and when ZestBay quits, and SIGKILL if it is still running shortly after. It also gets SIGTERM if ZestBay itself crashes.

### Messages

Connect to `ZESTBAY_SOCKET` and keep the connection open. Each message is one line of JSON.

- You send requests: `{"cmd":"hello","extension":"chain-switcher","protocol":1}`.
- ZestBay answers each request in order with `{"ok":true,"data":...}` or `{"ok":false,"error":"..."}`.
- Add an `"id"` (a number or text) to a request and the answer carries the same `"id"`, so you can match them up.
- ZestBay also sends events, at any time, also between a request and its answer. An event always has an `"event"` field and an answer never does. Keep events that arrive while you wait for an answer and handle them afterwards.

Send `hello` first. It ties the connection to your extension, and everything you add goes away when the connection closes. An id can only be connected once at a time.

| Request | Fields | What it does |
|---------|--------|--------------|
| `hello` | `extension`, `protocol` | Say who you are. The answer has your `name`, whether you have `control`, ZestBay's `protocol` and `version`, your `data` folder, and `features`: what this ZestBay supports (`request-id`, `notify`, `menu`, `node-menu`, `actions`, `events`, `market`). Check `features` before using something newer. |
| `extension-menu` | `items`, `inline` | Set your tray menu. Send the whole menu each time something in it changes. `inline: true` puts the items straight into the tray menu. |
| `extension-node-menu` | `items` | Set your node menu items |
| `extension-actions` | `actions` | Set your actions: `[{"id":"next","label":"Switch to the next chain"}]` |
| `subscribe` | `events` | Start getting change events. `events` is a list of names or families (`["subgraph","plugin-changed"]`); leave it empty for all. |
| `notify` | `title`, `body` | Show a desktop notification from ZestBay. Read-only extensions can use it too. |

Every other request is one of zbctl's commands. `data` in the answer is what `zbctl --json` prints for that command. Some you will want:

| Request | Example |
|---------|---------|
| `status`, `nodes`, `links`, `plugins`, `subgraphs`, `vdevs`, `sessions` | `{"cmd":"subgraphs"}` |
| `node` | `{"cmd":"node","node":"Speakers"}` |
| `connect` | `{"cmd":"connect","output":"Firefox","input":"Speakers"}` |
| `disconnect` | `{"cmd":"disconnect","from":"Firefox","to":"Speakers"}` |
| `volume` | `{"cmd":"volume","node":"Speakers","value":"50%","hw":false}` |
| `mute` | `{"cmd":"mute","node":"Speakers","state":"toggle","hw":false}` |
| `plugin-state` | `{"cmd":"plugin-state","plugin":"EQ","action":"bypass"}` (`enable`, `disable`, `toggle`, `bypass`, `unbypass`, `start`) |
| `param` | `{"cmd":"param","plugin":"EQ","param":"gain","value":"+3"}` |
| `subgraph-bypass` | `{"cmd":"subgraph-bypass","subgraph":"Music","state":"on"}` (`on`, `off`, `toggle`) |
| `session-switch` | `{"cmd":"session-switch","name":"studio"}` |

Names work the same way as in [zbctl](zbctl#naming-things).

### Menu items

```json
{"cmd":"extension-menu","items":[
  {"id":"off","label":"None","kind":"radio","group":"chain","checked":true},
  {"id":"music","label":"Music","kind":"radio","group":"chain"},
  {"kind":"separator"},
  {"id":"loud","label":"Loudness","kind":"check","checked":false},
  {"label":"More","kind":"submenu","items":[{"id":"reset","label":"Reset"}]}
]}
```

| Field | What it is |
|-------|------------|
| `id` | Sent back when the item is picked. Needed for every item except separators and submenus. |
| `label` | The text |
| `kind` | `item` (the default), `check`, `radio`, `separator` or `submenu` |
| `checked` | For `check` and `radio` |
| `enabled` | `false` greys it out |
| `group` | Radio items next to each other with the same `group` form one set of choices |
| `icon` | An icon name from your icon theme |
| `items` | A submenu's items, up to 4 levels deep |

A menu can have up to 200 items. ZestBay doesn't tick or untick anything itself: when one is picked it tells you, and you send the menu again with the new state.

### Node menu items

```json
{"cmd":"extension-node-menu","items":[
  {"id":"activate","label":"Make this the active chain","nodes":["subgraph"]}
]}
```

`nodes` limits which nodes the item is shown on: `plugin`, `subgraph`, `virtual` (virtual devices), `device` or `app`. Leave it out for all of them. Up to 50 items.

### Events

| Event | Fields | When |
|-------|--------|------|
| `menu-item` | `item`, and `checked` for check and radio items (the new state) | One of your tray items was picked |
| `node-menu-item` | `item`, `kind`, and `node`, `plugin` or `subgraph` with the same fields as `zbctl --json node`, `plugins` and `subgraph` | One of your node menu items was picked |
| `action` | `action` | One of your actions was run |
| `node-added`, `node-changed`, `node-removed` | `node` | After `subscribe` |
| `plugin-added`, `plugin-changed`, `plugin-removed` | `plugin` | After `subscribe` |
| `subgraph-added`, `subgraph-changed`, `subgraph-removed` | `subgraph` | After `subscribe` |
| `link-added`, `link-changed`, `link-removed` | `link` | After `subscribe` |
| `status-changed` | `status`, `changed` | After `subscribe`: the session, default node, rules, window or tempo changed |

The first three only go to your extension and don't need `subscribe`. Change events have the object as it is now (for `-removed`, as it was) and, for `-changed` and `status-changed`, a `changed` list with the names of the fields that changed. ZestBay looks for changes four times a second, so a slider being dragged gives a few events a second, not one per step.

Read your events. If more than 512 are waiting to be read, ZestBay closes the connection.

### Developing

You don't need to install an extension while you work on it. Start ZestBay, then run your program yourself with the socket set:

```sh
ZESTBAY_SOCKET="$XDG_RUNTIME_DIR/zestbay/control.sock" python3 my_extension.py
```

If its id isn't installed, ZestBay accepts it anyway, with full control, and lists it as **running outside ZestBay**. An id can only be connected once, so switch the installed copy off while you run your own.

`zbctl watch` prints the change events as they happen, and `zbctl watch --json` prints them as your extension gets them.

In Python, the SDK in [zestbay-extensions](https://github.com/lemonxah/zestbay-extensions) does the socket, matching answers, subscribing, settings files and error handling for you. In Rust, the `zestbay-ctl` crate in the ZestBay repository has the request, menu item and event types.

To try the extension list itself with your own copy, set `ZESTBAY_EXTENSION_INDEX` to the address of an `index.json` (an `https://` address, or `file:///path/to/index.json`) before starting ZestBay.

## See also

- [zbctl](zbctl), which uses the same socket and requests.
- [OSC Remote Control](OSC-Remote-Control).
- [Subgraphs and Virtual Devices](Subgraphs-and-Virtual-Devices).
