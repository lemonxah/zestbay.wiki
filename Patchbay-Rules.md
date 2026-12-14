Patchbay rules put your routing back by themselves. Wire Firefox to your headphones once, and ZestBay reconnects it every time Firefox starts playing, every time the headphones come back and every time you start ZestBay. Rules can also forbid a connection, keep apps from straying to other outputs, and send every app without a rule of its own to one place.

<p align="center">
  <img src="https://raw.githubusercontent.com/lemonxah/zestbay/main/docs/screenshots/rules.png" alt="The Patchbay Rules window with connect rules, a disabled rule and a block rule" width="620">
</p>

## The three kinds of routing

| Kind | What it does | How you make one |
|------|--------------|------------------|
| **Connect rule** | Connects a source to a target whenever both exist | Connect ports by hand (auto-learn), or **Add rule** |
| **Block rule** | Makes sure a source is never connected to a target | Right-click a wire › **Block this connection**, right-drag between two ports, or **Add rule** › **Block** |
| **Default node** | Where app playback streams go when no rule handles them | Right-click a node › **Set as default** |

A rule always has a **source** (the node the sound comes out of) and a **target** (the node it goes into). Each side is a name pattern, optionally limited to one node type.

## The Patchbay Rules window

Open it with the **Rules** button in the toolbar (the number on it is how many rules you have, and the dot shows that rules are on), by clicking the rules state in the status bar, or with **Patchbay rules…** in the [tray menu](System-Tray).

| Part | What it does |
|------|--------------|
| **Rules** switch (top right) | Turns all rules on or off. See [Turning rules on and off](#turning-rules-on-and-off) |
| **Filter rules** | Shows only the rules whose source or target contains what you type. Type `blocked` to list the block rules |
| Count | How many rules there are, how many the filter shows and how many are enabled |
| Rule row, first line | Source pattern, its type badge, an arrow (or a red ⊘ for a block), then the target pattern and its type badge. No badge means **Any** type |
| Rule row, second line | **n port mappings** for a rule with fixed port pairs, **heuristic matching** for a rule that pairs ports by itself, or **Blocked** · **never connected** for a block rule |
| Switch on a row | Enables or disables that rule. A disabled rule is kept but not applied |
| Dustbin on a row | Deletes that rule straight away (no confirmation) |
| **Add rule** | Writes a connect or block rule by hand. See [Add a rule by hand](#add-a-rule-by-hand) |
| **Backups…** | Lists your saved rule backups, to restore or delete them |
| **Save backup** | Saves the current rules as a backup |
| **Snapshot connections** | Replaces your connect rules with the connections on the graph right now (it asks first) |
| **Apply rules now** | Applies the rules straight away instead of waiting for the graph to settle |

Press **Escape** to close the window. The list updates by itself while it is open, so you can keep it beside the graph and watch rules appear as you connect things.

## Turning rules on and off

You can switch rules on and off from several places. They all do the same thing:

- the **Rules** switch at the top of the Patchbay Rules window,
- **☰ › Enable rules** in the toolbar menu,
- **Rules enabled** in the [tray menu](System-Tray),
- `zbctl rules on`, `zbctl rules off` or `zbctl rules toggle` (see [zbctl](zbctl)).

While rules are off, nothing is connected, removed or blocked by rules, and block lines are not drawn. Your rules are kept.

Turning rules off lasts until you quit ZestBay: rules are on again at the next start. To start with rules off for one run, start ZestBay with `zestbay --no-rules`.

The status bar shows the state: **Rules active**, **Rules active · non-exclusive** or **Rules off**.

## Auto-learn

With auto-learn on (the default), connecting two ports by hand in ZestBay creates or updates a rule:

- The first wire from a source to a target creates a connect rule with the exact names of both nodes, their node types and that pair of ports.
- More wires between the same two nodes are added to the same rule as extra port mappings.
- Disconnecting a wire removes its port mapping from the rule. When a rule loses its last mapping, the rule is deleted.

Auto-learn also works for wires you make with **Shift**-drag (connect all ports) and with `zbctl connect`, because they go through the same code.

Some connections are never learned:

- a connection between two ports of the same node,
- connections to or from video nodes (rules handle audio and MIDI only),
- the wiring inside a subgraph (between its **Input** or **Output** and the plugins inside),
- a connection between an audio port and a MIDI port,
- a connection a block rule forbids (it isn't made at all).

Connections that other programs make (WirePlumber, qpwgraph, the apps themselves) are not learned. Only wires you make through ZestBay are.

Turn auto-learn off in **Preferences › General › Auto-learn patchbay rules** if you'd rather write every rule yourself. Two things to know:

- With auto-learn off, disconnecting a wire doesn't change your rules either. If a rule still covers that pair, the rules connect it again, so edit or disable the rule instead.
- Disconnecting never changes a rule that uses heuristic matching (one without port mappings, such as a rule you added by hand). If such a rule still covers the pair, the rules connect it again. Disable or delete the rule instead.

## Matching node names

Rules match nodes by name. The name is what the graph shows as the node's title (its description, or its PipeWire name when it has no description).

| Pattern | Matches |
|---------|---------|
| `Firefox` | A node called exactly `Firefox`, nothing else |
| `Firefox*` | Any name that starts with `Firefox`: `Firefox`, `Firefox — Lofi Radio - YouTube` |
| `*Headphones` | Any name that ends with `Headphones` |
| `*USB*` | Any name that contains `USB` |
| `Mic ?` | `Mic 1`, `Mic 2`, `Mic A`, but not `Mic 10` |
| `*` | Every node |

- `*` stands for any run of characters, including none.
- `?` stands for exactly one character.
- A pattern without `*` or `?` must match the whole name exactly.
- Matching is case-sensitive: `firefox*` does not match `Firefox`.

**Media names.** With **Preferences › Graph › Show media names** on (off by default), an app stream's name includes what it is playing, for example `Firefox — Lofi Radio - YouTube`. Rules then match against that full name. A learned rule stores the full name it saw, so it only matches that one tab or song. For browsers and players, add a rule by hand with a wildcard such as `Firefox*` instead, or leave media names off.

### Node types

Each side of a rule can also be limited to one node type. **Any** matches every type.

| Type | Means | Examples |
|------|-------|----------|
| **Any** | No type limit | |
| **Sink** | An output device you can play into | Speakers, headphones, virtual sinks, a subgraph shown as an output device |
| **Source** | An input device you can record from | Microphones, virtual sources, a subgraph shown as an input device |
| **App Out** | An app's playback stream | Firefox, Spotify, a game |
| **App In** | An app's recording stream | Discord's microphone input, OBS capturing a device |
| **Duplex** | A node with both inputs and outputs that is not a plugin | MIDI bridges, a subgraph's **In** and **Out** when it isn't shown as a device |
| **Plugin** | A plugin hosted by ZestBay | LSP, Calf, Zestins |

The type keeps a rule from matching the wrong node when two have the same name. A device often has a sink and a source with the same name, for example.

## Port mappings and heuristic matching

A connect rule pairs ports in one of two ways.

**With port mappings** (learned rules, and rules from **Snapshot connections**), the rule lists exact pairs, such as `output_FL → playback_FL`. Only those pairs are connected. A pair whose ports don't exist on the nodes right now is skipped. A pair that joins an audio port to a MIDI port is removed from the rule by itself.

**Without port mappings** (rules you add by hand), the rule pairs the ports itself. For each output port of the source it picks one input port of the target:

1. Only ports of the same kind are considered: audio to audio, MIDI to MIDI.
2. A port with the same channel (`FL` to `FL`, `FR` to `FR`).
3. Otherwise a port with the same name.
4. Otherwise the port in the same position.
5. Otherwise the first suitable port.

Each output port gets one connection. A mono source going into a stereo device therefore reaches one channel. Wire the second channel by hand and auto-learn adds it to the rule.

**Several matches.** A source pattern can match many nodes, and each one is connected. A target pattern connects each source to one node only: the one the rule learned, when it is there, otherwise the first node that matches. To send one source to two places, make two rules. All enabled rules for a source apply together.

## Exclusive mode

Exclusive mode decides whether rules only add connections, or also remove the ones they don't allow. It is on by default.

| | Exclusive mode on | Exclusive mode off |
|--|-------------------|--------------------|
| Missing connections a rule wants | Made | Made |
| Other connections from a source that has rules | Removed | Kept |
| Connections from a source without rules | Kept (except app streams when a default node is set) | Kept |
| Connections a block rule forbids | Removed | Removed |

Switch it with **☰ › Exclusive mode**, **Exclusive mode** in the tray menu or `zbctl rules exclusive on|off`. In the menus it can only be changed while rules are on. Turning it on applies the rules straight away. Exclusive mode is a preference, so it is the same in every [session](Sessions).

Good to know:

- Exclusive mode only looks at where a source sends its sound. Rules for Firefox never remove another app's wires into your headphones.
- If none of the targets of a source's rules exist right now (say your headset is unplugged), the source is treated as if it had no rules. Its other connections are kept, and an app stream goes to the default node until the headset returns.
- If something else keeps re-creating a link that the rules remove, ZestBay stops removing that link after three tries within 30 seconds and leaves it alone for the rest of those 30 seconds. A warning goes to the log. That usually means another tool, often WirePlumber or the app itself, insists on that link. Add a block rule, or change the app's own output setting.

## The default node

The default node is where app playback streams go when no rule handles them.

**To set it:** right-click a sink, a duplex node or a plugin › **Set as default**. The node shows a **default** chip in its header. Right-click it again › **Clear default** to remove it. From a terminal: `zbctl default "Sink:Speakers"`, or `zbctl default --clear`.

What it does:

- It applies to **App Out** nodes (app playback streams) only. Devices, plugins and recording streams are never sent to it.
- A stream with a rule that has a target present follows its rule instead.
- With **Exclusive mode** on, a stream without a rule is moved to the default node: its other connections are removed. With it off, the connection to the default node is added and the others are kept.
- Without a default node, streams without a rule are left alone, wherever WirePlumber or the app puts them.
- A block rule beats the default node: a blocked pair is never connected.

The default node is ZestBay's own. It does not change PipeWire's or your desktop's default output device.

A useful trick: make a plugin the default node, such as an EQ or a loudness compressor, and wire its output to your speakers. Every app without a rule of its own then plays through it.

## Block rules

A block rule says "never connect these". A blocked source is never connected to the target: not by a rule, not by the default node and not by hand.

**To block a pair of nodes:**

- Right-click a wire › **Block this connection** (with several wires selected: **Block n connections**).
- Select wires and right-click the canvas › **Block selected links**.
- Right-drag from one port to another. The dragged wire is red.
- In the Patchbay Rules window, **Add rule** › **Block**, for a pattern-based block.

A block made on the graph covers the whole pair of nodes, every port. Wires already between them are disconnected straight away, and a connect rule between exactly those two names is deleted.

**On the graph** a block is a red dashed line with a ⊘ between the two nodes. Hover it to see which rule it is. If you try to connect a blocked pair, the dragged wire turns red over a blocked pin, and dropping it shows "Blocked by rule … Remove the block to connect."

**To remove a block:** click its line to select it and press **Delete**, or right-click the line › **Remove block**. You can also delete it, or switch it off, in the Patchbay Rules window. **Ctrl+A** never selects block lines, so you can't delete them by accident.

Blocks are only enforced, and only drawn, while rules are on.

## Add a rule by hand

1. Open the Patchbay Rules window and click **Add rule**.
2. Choose **Connect** or **Block** at the top.
3. Under **Source**, type a pattern (for example `Firefox*`) and pick a node type, or **Any**.
4. Under **Target**, type a pattern and pick a node type.
5. Click **Create rule**.

**Quick-fill from current nodes** lists up to 20 nodes that are on the graph now, with their types. The first one you click fills in the source and its type, the next one fills in the target. Edit the text afterwards to add wildcards.

A rule you add by hand uses heuristic matching (no port mappings) and is enabled straight away. Rules can't be edited once made. To change one, add the new rule and delete the old one.

## When rules are applied

ZestBay applies the rules when the graph has been quiet for a moment: when an app starts or stops a stream, a device appears, a plugin loads, and so on. It waits until nothing has changed for the **Rule settle time** (**Preferences › Timing › Rule settle time**, 0 to 2000 ms, 500 ms by default). A longer wait is safer on slow hardware and with apps that create several streams in quick succession.

You can also apply them at once with **Apply rules now** (in the Patchbay Rules window, in **☰**, or `zbctl rules apply`).

## Snapshot connections

**Snapshot connections** turns the graph as it is now into your rule set. Use it after you have wired everything by hand, or to start over from a known good state.

- It makes one rule for every pair of connected nodes, with every connected port pair as a port mapping.
- It deletes all your existing connect rules. Block rules are kept.
- Video connections are left out.

Both the button in the Patchbay Rules window and **☰ › Snapshot connections…** in the toolbar menu ask first. Save a backup before you confirm if you might want your old rules back. From a terminal: `zbctl rules snapshot --yes`.

## Backups

Backups are copies of your rule set you can go back to. They belong to the open [session](Sessions).

**Save a backup:** click **Save backup** (or **Backups…** › **Save backup…**), type a name such as "Before mixer changes", or leave it empty, and click **Save backup**.

**Restore one:**

1. Click **Backups…**. The list shows each backup's name, when it was saved (in UTC) and how many rules it holds, newest first.
2. Click **Restore** on the one you want and confirm. Your current rules are replaced. This can't be undone, so save a backup of the current rules first if you might want them.
3. Click **Apply rules now** to apply the restored rules straight away.

The dustbin on a backup deletes it without asking.

Backups are plain files in the session folder, `rule_backups/<date>_<time>_<name>.json`. You can copy one into another session's `rule_backups/` folder to use it there. See [Configuration Files](Configuration-Files).

## Rules, plugins and subgraphs

- **Renaming a plugin** updates every rule that names it. See [Renaming Nodes and Ports](Renaming-Nodes-and-Ports).
- **Removing a plugin** keeps the rules that name it, so they work again if you add a plugin with the same name. Rules for a level meter are removed together with the meter.
- **Grouping plugins into a subgraph** rewrites the rules that pointed at them to point at the subgraph's **In** and **Out**. **Ungroup** and **Edit subgraph…** keep the rules in step too. See [Subgraphs and Virtual Devices](Subgraphs-and-Virtual-Devices).
- **A plugin that is loading or restarting.** When a rule's target is a plugin that isn't running yet, its sources wait for it. They are not sent to the default node in the meantime.
- **A plugin that keeps crashing.** **Preferences › General › When a plugin keeps crashing** decides what happens. With **Direct**, your rules carry the sound past the stopped plugin to wherever its output went. See [Plugin Hosting](Plugin-Hosting).

## Worked examples

### Always send Firefox to your headphones

The quick way:

1. Make sure rules are on and Firefox is playing something.
2. Disconnect Firefox from wherever it plays now.
3. Drag Firefox's left output to your headphones' left input, and its right output to the right input.

That's it. The Patchbay Rules window shows a rule `Firefox` **App Out** → your headphones **Sink**, with **2 port mappings**. With **Exclusive mode** on, Firefox now plays only to your headphones, even if your desktop tries to move it.

If you use **Show media names**, add the rule by hand instead, so it works for every tab:

1. **Add rule** › **Connect**.
2. Source: `Firefox*`, type **App Out**.
3. Target: your headphones' name (click it under **Quick-fill**), type **Sink**.
4. **Create rule**, then delete the learned rule that names one tab.

### Keep Discord off your stream mix

Say you have a virtual sink called "Stream Mix" that your streaming software records, and Discord must never end up in it.

1. Start a call in Discord so its stream is on the graph.
2. Open the Patchbay Rules window › **Add rule** › **Block**.
3. Under **Quick-fill**, click Discord's playback stream (it is an **App Out** node), then click **Stream Mix**.
4. **Create rule**.

Now Discord can't reach "Stream Mix": rules, the default node and your own hand all bounce off it, and the red line on the graph shows the block. If Discord's stream name changes between calls, edit the source into a wildcard pattern when you create the rule.

### Send every other app through an EQ

1. Add an EQ plugin and wire its outputs to your speakers.
2. Right-click the EQ › **Set as default**.
3. Make sure **Exclusive mode** is on.

Every app playback stream without a rule of its own now plays through the EQ. Apps with rules, such as Firefox in the first example, keep going where their rules send them.

### Keep your microphone running through a noise gate

1. Add a gate or noise suppression plugin.
2. Wire your microphone into the plugin, and the plugin into whatever records it, such as a [virtual source](Subgraphs-and-Virtual-Devices).

Both wires are learned. When you unplug and replug a USB microphone, or restart ZestBay, the chain is connected again by itself.

## Where rules are saved

Rules are part of the open [session](Sessions), in `rules.json` in the session folder, with backups in `rule_backups/` and the default node in `default_node.txt`. **Exclusive mode**, auto-learn and the settle time are preferences, shared by every session. See [Configuration Files](Configuration-Files).
