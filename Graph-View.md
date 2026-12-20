The graph view is the main window of ZestBay. It shows your whole PipeWire graph live: every device, app stream, virtual device, plugin and subgraph is a card (a node), and every connection is a wire between two ports. This page explains everything you can see and do on the canvas.

<p align="center">
  <img src="https://raw.githubusercontent.com/lemonxah/zestbay/main/docs/screenshots/main-dark.png" alt="The ZestBay main window with devices, app streams, plugins, a subgraph and a meter wired together" width="900">
</p>

## The window at a glance

### Top bar

| Control | What it does |
|---------|--------------|
| **Current Session** | Shows and switches the session (see [Sessions](Sessions)) |
| **Search nodes and ports** | Dims everything that does not match (see [Search](#search)). **Ctrl+F** jumps here |
| **Add plugin** | Opens the plugin browser; the new plugin goes in the middle of the view (see [Plugin hosting](Plugin-Hosting)) |
| **Rules** | Opens the rule editor; the number is how many rules you have (see [Patchbay rules](Patchbay-Rules)) |
| **Scroll: Zoom / Pan** | What the scroll wheel does on the canvas (see [Scroll wheel](#scroll-wheel-zoom-or-pan)) |
| **−**, **100%**, **+** | Zoom out, reset zoom to 100 %, zoom in. Each step is 10 % |
| Fit button | **Fit to view**, the same as **Home** |
| Grid button | Turns **Snap to grid** on or off; it lights up while on |
| **24px** (grid size) | Grid size: 8, 12, 16, 20, 24, 32, 40, 48, 64 or 96 px |
| First density menu | **Graph density** (see [Density and size](#density-and-size)) |
| Second density menu | **Card density** |
| **Preferences** | Opens Preferences (see [Preferences](Preferences)) |
| Menu (☰) | **Enable rules**, **Exclusive mode**, **Apply rules now**, **Snapshot connections**, **Snap to grid**, **Manage plugins…**, **Extensions…**, **MIDI mappings…**, **CPU usage…**, **Restart PipeWire…**, **Keyboard shortcuts…**, **About ZestBay**, **Quit** |

### On the canvas

- **Auto layout** button at the top right (see [Auto layout](#auto-layout)).
- **?** button at the bottom right: the list of [keyboard shortcuts](Keyboard-Shortcuts).
- **Volume mixer** button next to it: opens a panel of volume faders (see [Volume control](Volume-Control)).
- A **hint** at the bottom centre. It reminds you what **Shift**, **Space** and **Ctrl** do in your current modes, for example "Shift drag to select · Space pan · Ctrl scroll to pan". While you hold Shift or Space it lights up and reads "Panning — release Space to stop" or "Selecting — release Shift to stop".
- **Toasts**: short messages just above the hint that confirm what happened ("Undo: connect", "Auto layout: moved 4 nodes."). They fade after a few seconds.
- Inside a subgraph, a **breadcrumb** at the top left: **Main** › outer subgraphs › the one you are in. Click any part to go back there (see [Subgraphs and virtual devices](Subgraphs-and-Virtual-Devices)).
- **Scroll bars** appear when the graph is bigger than the view.

### Status bar

| Item | What it shows |
|------|---------------|
| **17 nodes · 24 links** | How many nodes and links there are |
| **Audio**, **MIDI**, **Video**, **Unconnected** | The colour key for pins and wires |
| **Discovering plugins…** | Shown with a progress bar while ZestBay scans for plugins |
| CPU sparkline and **CPU 1.4%** | ZestBay's recent CPU use. Click it to open the **CPU usage** window |
| **Rules active** / **Rules active · non-exclusive** / **Rules off** | The rules state. Click it to open the rule editor |

## Nodes

### Kinds and colours

Each node has a small coloured chip with an icon at the left of its title. The colour tells you what kind of node it is. These are the colours of the Zest palette; other palettes and your own themes bring theirs.

| Colour | Kind |
|--------|------|
| Teal | Hardware devices (sound cards, microphones, headphones) and video devices |
| Blue | Virtual sinks and sources |
| Orange | App streams (Firefox, Spotify, a game) |
| Purple | Plugins, meters included |
| Green | Subgraphs and the inputs and outputs inside a subgraph |
| Pink | MIDI devices |

MIDI bridge devices are split into one node per device, so each keyboard or controller gets its own card.

You can give any node a colour of your own: see [Node colours](#node-colours).

### What is on a card

From top to bottom:

- **Header**: the kind chip, the name, then tags on the right. A plugin shows its format (**LV2**, **CLAP**, **VST2**, **VST3** or **LADSPA**). A subgraph shows how many plugins it holds (**2/3** when one is missing) and **DEV** when it is shown to apps as a device. The node you set as default shows a **default** chip.
- **Pin icon** at the far right of the header. Click it to pin or unpin the node (see [Pinning](#pinning)). Hover it for "Pin (keep this position)" or "Pinned — click to unpin".
- **Connected-ports filter icon**, just left of the pin. It shows while you hover a node that has unconnected ports, and stays visible (lit) while the filter is on (see [Connected ports only](#connected-ports-only)).
- **Ports**: inputs on the left edge, outputs on the right, each with its name. A filled pin is connected; a hollow pin is not. Pin colour is the signal: audio, MIDI or video.
- **"n more" row** on plugins with many ports (see [Long port lists](#long-port-lists)).
- **Volume row** on nodes that have a volume: a mute button, a slider and the level. Devices with a hardware mixer also get an **HW** row. See [Volume control](Volume-Control).
- **Profile row** on sound card outputs: the current device profile (see [Device profiles](#device-profiles)).
- On plugins: the **preset row** (preset name, **Save**) and the footer buttons **On**/**Off**, **Bypass**, **UI** and **Params** (see [Plugin hosting](Plugin-Hosting) and [Plugin presets](Plugin-Presets)).
- On subgraphs: a **Bypass** button and an **Open subgraph** button (see [Bypass a subgraph](Subgraphs-and-Virtual-Devices#bypass-a-subgraph)).

Meters look different: see [Level meters](Level-Meters).

### Hovering

- The node under the pointer gets a faint highlight and an accent border.
- Hover a pin to see the port's full name in a tooltip, handy when the label is cut short.
- When a node's name is too long for its card it ends in "…". Hover the title for a moment and the full name pops up.
- Hover a wire and it thickens, so you can see which one you are about to click.

### Long names and card width

Cards widen to fit their name and port names, up to **Preferences › Graph › Maximum node width** (184–640 px, default 320 px, measured at 100 % zoom). Names that still don't fit end in "…". At the lowest setting every card keeps a fixed width.

With **Preferences › Graph › Show media names** on (off by default), an app stream shows what it is playing next to the app name, for example "Firefox — Lofi Radio".

### Long port lists

A plugin with many ports only shows ports up to its last connected one (at least three), and folds the rest into a row such as **14 more outputs**. Click the row to show all ports; click **show fewer** to fold them again. The fold only kicks in when it would hide three or more ports.

### Connected ports only

To hide every unconnected port on a node:

1. Hover the node and click the filter icon in its header, or right-click the node and tick **Connected ports only**.
2. The icon stays lit while the filter is on. Click it again (or untick the menu item) to show all ports.

This works on any node except meters, and the setting is remembered per node.

### Hide unnamed nodes

**Preferences › Advanced › Hide unnamed nodes** (on by default) leaves out nodes that have no name of their own, such as the level-meter streams pavucontrol creates.

## Search

Type in **Search nodes and ports** (or press **Ctrl+F**). Matching is case-insensitive and looks at node names, the media name of app streams, and port names. Nodes that don't match are dimmed; nothing is hidden or moved. Press **Esc** in the field to clear it and go back to the canvas.

## Moving around

### Zoom

- Scroll the wheel (in Zoom mode), or hold **Ctrl** and scroll. Wheel zoom centres on the pointer.
- **Ctrl+=** (or **Ctrl++**) and **Ctrl+-** zoom in and out around the middle of the view; **Ctrl+0** resets to 100 %.
- The top bar's **−**, **+** and percentage buttons do the same.
- Zoom goes from 25 % to 300 %.

### Scroll wheel: Zoom or Pan

Choose what the wheel does with the **Scroll** switch in the top bar, or **Preferences › Graph › Scroll wheel**. The default is **Zoom**.

| Input | In Zoom mode | In Pan mode |
|-------|--------------|-------------|
| Wheel | Zoom | Pan up and down |
| Ctrl+wheel | Pan up and down | Zoom |
| Shift+wheel, tilting wheel, sideways touchpad swipe | Pan sideways | Pan sideways |
| Touchpad two-finger scroll | Pan | Pan |

Over a node's volume slider the wheel changes the volume instead (see [Volume control](Volume-Control)).

### Drag on empty canvas: Pan or Select

A left-drag on empty canvas either pans the view (the default) or draws a selection box, like qpwgraph.

- Switch it in **Preferences › Graph › Drag on empty canvas**, or press **W** with the pointer on the canvas. A toast confirms the new mode, and the choice is remembered.
- Hold **Shift** while you start the drag to do the other one.
- **Middle-drag** always pans.
- A click on empty canvas (without dragging) clears the selection.

### Hold Space to pan from anywhere

Hold **Space** and just move the mouse: the view follows, no click needed. It works over nodes and even in the middle of dragging a node or a wire, and you carry on with what you were doing when you let go. The cursor turns into a hand while Space is held.

The canvas takes keyboard focus as soon as the pointer moves over it (unless you are typing in a text field or a menu or dialog is open), so Space and the other canvas keys work straight away.

### Fit and frame

- **Fit to view** (**Home**, the fit button in the top bar, or the canvas menu) shows the whole graph. It never zooms in past 100 %.
- **F** frames the selected nodes, or the whole graph when nothing is selected.
- **Reset zoom** (canvas menu, or click the percentage) goes back to 100 %.

The view never lets the graph slide completely out of sight. Your pan and zoom are saved, separately for the main graph and for each subgraph.

## Connecting

### Make a connection

1. Press on a pin and drag. A dashed wire follows the pointer.
2. Drop it on a pin of the other direction (output to input, or input to output) on a different node.

A wire only connects ports of the same signal type; audio can't go into a MIDI port. Dropping anywhere else does nothing. **Esc** cancels the drag.

### Connect all ports at once

When the port you drag from has siblings of the same type on its node (for example a stereo pair, or 16 plugin outputs), a tooltip says **Hold Shift to connect all n ports**.

1. Start dragging from any of those ports.
2. Hold **Shift**. Dashed wires now come from all of the node's ports of that type.
3. Drop on the port where the first one should land. The tooltip says what will happen, for example **Connect all 2 ports** or **Connect 6 of 16 ports** when the other node has fewer ports left after the one you drop on.

The node's first port goes to the port you dropped on, the second to the next one down, and so on. Pairs that already exist are skipped, and pairs a rule blocks are skipped and drawn red while you drag. A toast tells you what was connected. One **Ctrl+Z** undoes the lot.

### Wires

- Wires are coloured by signal: audio, MIDI and video each have their own colour (see the status bar key).
- Wires of the selected nodes, and selected wires, are drawn in the accent colour.
- A link PipeWire reports as inactive is drawn faint.
- Wires highlight and can be clicked from a few pixels away, so you don't have to hit them exactly.
- How wires are drawn is up to you: see [Wire styles](#wire-styles).

### Disconnect

- Click a wire and press **Delete**, or right-click it › **Disconnect**.
- Right-click a port's name (or right-click its pin without dragging) › **Disconnect** removes every wire on that port. With several wires it reads **Disconnect n links**.
- Select several wires and press **Delete**, or use **Delete selected links** in the canvas menu.

## Blocking connections

A block is a "never connect these" rule. Blocked pairs are drawn as red dashed lines with a ⊘ in the middle, running between the two nodes' headers.

**To block:**

- **Right-drag** from a pin on one node to a pin on another (output to input). The line is red while you drag. Or:
- Right-click a wire › **Block this connection** (with several wires selected: **Block n connections**), or select wires and use **Block selected links** in the canvas menu.

A block covers the whole pair of nodes: nothing from that source node may connect to that destination node, and any wires already between them are disconnected straight away. It is saved as a patchbay rule (see [Patchbay rules](Patchbay-Rules)).

**When you try to connect a blocked pair**, the dragged wire turns red with a ⊘ over a blocked pin, and dropping it shows "Blocked by rule … Remove the block to connect."

**To remove a block:**

- Hover a block line to highlight it and see which rule it is. Click it to select it (**Ctrl+click** to add more), then press **Delete**. Or:
- Right-click the line › **Remove block**. The menu's first line shows the rule.

One rule can cover several pairs (a pattern rule, for example). Removing it frees all of them, and the toast tells you when it also unblocks other pairs.

Block lines only show while rules are enabled. A selection box and **Ctrl+A** never pick up block lines, so **Delete** can't remove a rule by accident.

## Putting a plugin onto a wire

Drag a plugin node over an audio wire. The wires that would be replaced fade and the new route is drawn dashed. Let go to insert the plugin into that connection.

- If the two nodes are joined by several audio wires (a stereo pair, say), the plugin goes onto all of them, channel by channel.
- Patchbay rules are updated to match.
- **Ctrl+Z** takes the plugin out again, puts the original wires back and moves the plugin back where it was, in one step.
- A node never offers to drop onto its own wires, including those of a meter snapped onto it.
- Only plugins can be dropped onto wires, and only audio wires take them.

## Removing a plugin keeps the audio flowing

When you remove a plugin that has as many audio inputs as outputs, whatever fed its first input is wired to whatever its first output fed, the second to the second, and so on. Taking an effect out of a chain doesn't leave a silent gap.

## Selecting

| To select | Do this |
|-----------|---------|
| A wire or block line | Click it |
| A node | Click it |
| Several nodes | **Ctrl+click** each one, or draw a selection box |
| More, or fewer | **Ctrl+click** adds or removes a node, wire or block line |
| Everything in an area | Drag a box on empty canvas (in Select mode, or with **Shift** in Pan mode). It takes every node and wire it touches |
| Add a box to what you have | Hold **Ctrl** (or **Shift** in Select mode) when you start the box |
| All nodes and wires | **Ctrl+A** or **Select all** in the canvas menu |
| Nothing | **Esc**, or click empty canvas |

A plain click on a node selects that node and nothing else. Selected nodes get an accent ring.

## Moving nodes

- **Drag** a node by any part that isn't a pin or button.
- **Drag a selected node** to move the whole selection together.
- **Snap to grid** (on by default) keeps nodes on the grid while you drag. Turn it on or off with the grid button in the top bar, the menu (☰) › **Snap to grid**, or **Preferences › Graph › Snap to grid**. Turning it on lines every node up with the grid.
- **Grid size** (8–96 px, default 24 px) is in the top bar and in Preferences. The canvas dots show the grid.
- **Shift-drag** with snap to grid off snaps the node next to the nodes in view: left edges and top or bottom edges line up, or the node sits beside, above or below another with a gap. Dashed guide lines show what it snapped to. Set the gap with **Preferences › Graph › Snap gap** (0–48 px, default 10 px).
- **Arrow keys** nudge the selected nodes one grid step, or 1 px (10 px with **Shift**) when snap to grid is off. Quick nudges in a row are one undo step.
- A node you drop on top of another is pushed just above or below it.

## Deleting and hiding

Select things and press **Delete** (or **Backspace**). In one go it:

- disconnects the selected wires,
- removes the selected plugins, subgraphs and virtual devices,
- hides the selected devices and app streams (those can't be removed),
- removes the selected block rules.

When plugins, subgraphs or virtual devices are involved, a **Delete selection?** dialog lists what will happen first. Press **Delete** or **Enter** to go ahead. Removing can't be undone.

**Hiding** a node only takes it off the canvas; it stays connected and keeps working. Hide one node with right-click › **Hide**. Bring everything back with right-click on empty canvas › **Unhide all**, or **Ctrl+Z** right after hiding. Hidden nodes are remembered.

Hidden nodes, snapped meters included, are never in the way: they are not obstacles or anchors when nodes are placed, and they are never moved, so nothing jumps because of a card you can't see.

## Undo and redo

**Ctrl+Z** undoes and **Ctrl+Shift+Z** (or **Ctrl+Y**) redoes. The canvas menu shows what the next step is, for example **Undo connect 2 wires**. Undo covers:

- moving nodes (drag, group drag, arrow keys),
- Auto layout and re-spacing,
- wires you connect or disconnect in the graph,
- dropping a plugin onto a wire,
- snapping and unsnapping meters,
- hiding nodes.

Removing plugins, subgraphs or virtual devices can't be undone. ZestBay keeps the last 50 steps. The history is cleared when you switch sessions or go into or out of a subgraph. If something a step refers to has gone (an app closed, say), the toast says "Can't undo … it is no longer there".

## Pinning

A pinned node keeps its place: **Auto layout** never moves it, and when cards are pushed apart the unpinned one moves.

- Click the pin icon in the node's header, or right-click › **Pin** / **Unpin**.
- You can still drag a pinned node yourself.
- Plugin nodes, meters included, are pinned automatically when you add them, so Auto layout leaves your plugin chains where you put them. Unpin one and it stays unpinned, also after a restart.

## Auto layout

Auto layout arranges the graph by signal flow, sources on the left and sinks on the right, and lines it up with the grid when snap to grid is on.

- Click the **Auto layout** button at the top right, press **L**, or use **Auto layout** in the canvas menu.
- Pinned nodes stay put, and the toast says how many did.
- **Shift+click** the button, press **Shift+L**, or use **Auto layout, including pinned** to move pinned nodes too. They keep their pin at their new place.
- When every node is pinned, plain Auto layout asks **Everything is pinned**: **Lay out all** or **Cancel**.
- **Ctrl+Z** puts everything back.

**Wrap tall columns** (**Preferences › Graph**, 0–20 nodes, default **Off**): Auto layout splits a column with more nodes than this into a grid of side-by-side columns, so a long stack of apps or devices takes less height.

## Where new nodes appear

- A node that has been on the graph before goes back to its saved place. If that spot is now taken, it moves to the nearest free one.
- A plugin you add from the canvas menu goes where you right-clicked, or to the nearest free place; from the top bar's **Add plugin**, in the middle of the view. It keeps a ring around it, with a ping every few seconds, until you move it or use it. While it is out of view, a **New: name** marker at the edge of the canvas points to it.
- An app stream that a rule connects goes beside the node it is wired to, stacked with the others in that column.
- A node without wires goes beside your default node if you have one, otherwise with its own kind (sources left, sinks right) in the part of the graph you are looking at.
- Only the newcomer moves, and only in its first seconds. Anything you have placed or pinned stays put.
- Any other new node pulses once. If it appeared out of view, a **New: name** marker at the edge of the canvas points to it for a few seconds; click the marker to go there.

## Density and size

Two separate settings, each with **Compact**, **Normal** and **Spacious** presets or a pixel value of your own. Set them from the two density menus in the top bar or in **Preferences › Graph**.

| Setting | What it changes | Presets | Range |
|---------|-----------------|---------|-------|
| **Graph density** (**Node spacing**) | How far apart nodes are: the gap Auto layout and newly placed nodes leave between stacked nodes. Columns are 2.5× as far apart | Compact 8 px, Normal 20 px, Spacious 40 px | 4–96 px |
| **Card density** (**Card row height**) | How big the cards are: the height of one port row, which the header, footer, padding, pins and width follow. Text sizes stay the same | Compact 18 px, Normal 22 px, Spacious 26 px | 16–32 px |

- Changing graph density affects new nodes and the next Auto layout. To re-space what is already there, pick **Re-space now (Auto layout)** at the bottom of either density menu.
- Changing card density resizes the cards straight away. Cards that end up overlapping are pushed apart, and **Ctrl+Z** undoes that.
- With snap to grid on, gaps round up to the grid.
- In Preferences, none of the presets is highlighted when you have set a value of your own.

## Wire styles

**Preferences › Graph › Wire style** sets how every wire is drawn; changes apply straight away.

<p align="center">
  <img src="https://raw.githubusercontent.com/lemonxah/zestbay/main/docs/screenshots/wires-crop.png" alt="Circuit-style wires routed around node cards, with a red dashed block line" width="720">
</p>

| Style | How wires look |
|-------|----------------|
| **Curved** (default) | Smooth curves from port to port |
| **Straight** | A direct line |
| **Stepped** | Right angles; steers around node cards instead of running behind them |
| **Circuit** | Right angles with rounded corners, like traces on a circuit board; steers around node cards, and wires running side by side each get their own lane so bundles stay readable |

**Gradient wires** (**Preferences › Graph**, off by default) fades each audio wire from the source node's colour to the destination's. MIDI and video wires keep their signal colours. This is most useful together with [node colours](#node-colours).

## Moving sound

Wires show where sound is flowing right now: light travels along a wire while sound moves through it, and silent wires stay still. Pick how it looks in **Preferences › Graph › Moving sound** or with the switch in the top bar: **Plasma** (default), **Comets**, **Pulse**, **Dots** or **Off**.

- It takes the theme's accent colour. With **Gradient wires** on, it fades from one node's colour to the other's, like the wire. MIDI and video keep their signal colours.
- A wire that touches no plugin cannot be listened to, so it moves while both of its ends are running, even if they are playing silence.

## Node colours

1. Right-click a node › **Colour**.
2. Pick one of the theme's colours: **Hardware**, **Virtual**, **Subgraph**, **Accent**, **App**, **Plugin**, **MIDI** or **Destructive**. The dot beside each name shows how it looks in the current theme. **Default** removes it.

The node gets a thin strip of that colour down its left edge and a faint tint in its header, and its kind chip takes the colour too. Colours follow the current palette, so they suit every theme. They are remembered per node.

## Default node

Right-click a sink or a plugin › **Set as default**. It gets a **default** chip in its header. App streams without a rule, or whose rule targets are all missing, are routed there. Right-click it again › **Clear default** to turn it off. See [Patchbay rules](Patchbay-Rules).

## Device profiles

A sound card's output node has a profile row showing the current profile (for example **Analog Stereo Duplex**). Click it, or use the canvas menu › **Audio devices** › the device, to see every profile:

- Pick a profile to switch to it. A toast says when the switch worked, or that the device did not switch (some devices can't while in use).
- **Reset device (off and back on)** switches the card to off and back to its profile, which can wake up a device that has gone quiet.

Profiles that aren't available right now are greyed out.

## Right-click menus

### Empty canvas

| Item | What it does |
|------|--------------|
| **Undo …** / **Redo …** | Undo or redo, naming the step |
| **Select all** | Select every node and wire |
| **Delete selected links** | Disconnect the selected wires |
| **Block selected links** | Block the node pairs of the selected wires |
| **Add plugin…** | Open the plugin browser; the plugin goes where you clicked |
| **Audio devices** | Each sound card's profile menu |
| **Add meter** | Add a level meter where you clicked (see [Level meters](Level-Meters)) |
| **Unsnap meter** / **Unsnap all n meters** | Shown when meters are snapped onto ports |
| **Group into subgraph…** | Group the selected plugins (needs at least one selected) |
| **New empty subgraph…** | Start an empty subgraph |
| **Add virtual device…** | Create a virtual sink or source (main graph only) |
| **Unhide all** | Show every hidden node again |
| **Fit to view** | Fit the graph in the view |
| **Reset zoom** | Back to 100 % |
| **Auto layout** | Lay out unpinned nodes |
| **Auto layout, including pinned** | Lay out everything |

### Node

What you see depends on the node.

| Item | Shown for | What it does |
|------|-----------|--------------|
| **Open subgraph**, **Edit subgraph…**, **Duplicate**, **Save as template…** | Subgraphs | See [Subgraphs and virtual devices](Subgraphs-and-Virtual-Devices) |
| **Unsnap meter(s)**, **Remove snapped meter(s)** | Nodes with meters snapped on | See [Level meters](Level-Meters) |
| **Meter inputs (n)**, **Meter outputs (n)** | Nodes with audio ports | Snap meters onto every input or output |
| **Hide hardware volume** / **Show hardware volume** | Devices with a hardware mixer | Hide or show the **HW** row |
| **Volume icon in tray**, **Tray icon** | Nodes with a volume, when a tray is available | See [System tray](System-Tray) |
| **Master volume** | Nodes with a volume | See [Volume control](Volume-Control) |
| **Choose volume parameter…** / **Volume: …** | Plugins | Pick the parameter that acts as the plugin's volume |
| **Hide** | All | Take the node off the canvas |
| **Pin** / **Unpin** | All | See [Pinning](#pinning) |
| **Connected ports only** | All but meters | See [Connected ports only](#connected-ports-only) |
| **Colour** | All | See [Node colours](#node-colours) |
| **Set as default** / **Clear default** | Sinks and plugins | See [Default node](#default-node) |
| **Group into subgraph…** | Plugins | Put this plugin in a subgraph; if it is one of several selected plugins, they all go in |
| **Rename…** | Plugins | See [Renaming nodes and ports](Renaming-Nodes-and-Ports) |
| **Snap to source port**, **Snap to destination port**, **Unsnap meter** | Meters | See [Level meters](Level-Meters) |
| **Open UI…** | Plugins with their own window | Open the plugin's own UI |
| **Remove plugin** / **Remove meter** | Plugins and meters | Remove it (no undo) |
| **Ungroup**, **Delete subgraph** | Subgraphs | Ungroup keeps the plugins; Delete removes them too, after asking |
| **Edit virtual device…**, **Remove virtual device** | Virtual devices | See [Subgraphs and virtual devices](Subgraphs-and-Virtual-Devices) |

### Wire

| Item | What it does |
|------|--------------|
| **Disconnect** / **Disconnect n links** | Remove this wire, or all selected wires when you right-click one of them |
| **Block this connection** / **Block n connections** | Block the node pair and disconnect it |

### Block line

| Item | What it does |
|------|--------------|
| **Blocked: …** | Shows the rule (not clickable) |
| **Remove block** | Delete the rule |

### Port

Right-click a port's name, or right-click its pin and let go without dragging.

| Item | What it does |
|------|--------------|
| **Rename port…** | Plugin ports only (see [Renaming nodes and ports](Renaming-Nodes-and-Ports)) |
| **Disconnect** / **Disconnect n links** | Remove every wire on this port; greyed out when there are none |

## Graph preferences

Everything in **Preferences › Graph**, with defaults:

| Setting | Default | Range or choices |
|---------|---------|------------------|
| **Graph density** | Normal | Compact, Normal, Spacious |
| **Node spacing** | 20 px | 4–96 px |
| **Wrap tall columns** | Off | Off, 1–20 nodes |
| **Card density** | Normal | Compact, Normal, Spacious |
| **Card row height** | 22 px | 16–32 px |
| **Wire style** | Curved | Curved, Straight, Stepped, Circuit |
| **Scroll wheel** | Zoom | Zoom, Pan |
| **Drag on empty canvas** | Pan | Pan, Select |
| **Moving sound** | Plasma | Off, Plasma, Comets, Pulse, Dots |
| **Gradient wires** | Off | |
| **Show media names** | Off | |
| **Maximum node width** | 320 px | 184–640 px |
| **Snap to grid** | On | |
| **Grid size** | 24 px | 8–96 px |
| **Snap gap** | 10 px | 0–48 px |

Theme and palette are under **Preferences › Appearance**: **System** (follow the desktop), **Dark** or **Light**, five built-in palettes and your own CSS themes. See [Themes](Themes).

## Good to know

- Node positions, pins, colours, the connected-ports filter and hidden nodes are saved with the session (see [Sessions](Sessions) and [Configuration files](Configuration-Files)).
- Hiding a node never disconnects it. If audio still goes somewhere you can't see, try **Unhide all**.
- Double-click a subgraph to open it; **Esc** (with nothing selected) goes back up one level.
- The graph keys only work while the canvas has focus. Moving the pointer over the canvas gives it focus, unless you are typing in a text field.
