ZestBay has its own level meters. A meter is a small built-in plugin (nothing to install) that passes audio through untouched and shows each channel's level as a bar right in the graph, so you can see where sound is coming from and which links are silent. There is no window to open.

<p align="center">
  <img src="https://raw.githubusercontent.com/lemonxah/zestbay/main/docs/screenshots/meters-crop.png" alt="A meter card between Spotify and Media Sink, and meters snapped onto Daw Sink's inputs and the Microphone's output" width="720">
</p>

You can use a meter in two ways:

- as a **card** of its own, wired in between two nodes, or
- **snapped** onto a node's ports, where its bars sit under the port names and the card is hidden.

## Reading a meter

Each bar shows the peak level of one channel, from −60 dBFS (empty) to 0 dBFS (full).

| Colour | Level |
|--------|-------|
| Green | Up to −12 dBFS |
| Amber | −12 to −3 dBFS |
| Red | Above −3 dBFS |

- A peak shows straight away and then falls back at 20 dB a second, so short peaks stay visible for a moment.
- Anything at or above 0 dBFS fills the bar.
- An empty bar means silence (or less than −60 dBFS) on that channel.
- The bars update about 20 times a second. They pause while the ZestBay window is minimised or hidden in the tray; the meters keep passing audio.

## Add a meter

1. Right-click empty canvas › **Add meter**.
2. Pick the number of channels: **1 channel (mono)**, **2 channels (stereo)**, **3 channels**, **4 channels**, **5 channels**, **6 channels** or **8 channels (7.1)**.
3. The meter appears where you clicked, named "Meter (2 ch)" (or "Meter (2 ch) #2" and so on when there are more). If there is no room there, it follows the pointer until you click to put it down.

<p align="center">
  <img src="https://raw.githubusercontent.com/lemonxah/zestbay/main/docs/screenshots/meter-menu-crop.png" alt="The canvas menu with the Add meter submenu open" width="300">
</p>

Meters are not in **Add plugin**. To meter a node's ports in one go, see [Meter a whole node](#meter-a-whole-node).

### Wire it in

- Wire it by hand, like any plugin: something into its inputs, its outputs on to where the sound should go.
- Or drag the meter card onto an audio wire to splice it into that connection. On a stereo pair it goes onto both wires. **Ctrl+Z** takes it out again.

### The meter card

Each row is one channel: input pin, channel number, level bar, output pin. A meter has no presets, no **On**/**Bypass**/**UI**/**Params** buttons and no **Connected ports only** filter. Otherwise it is a plugin like any other: you can rename, hide, pin, colour, move and group it.

Right-click a meter for:

| Item | What it does |
|------|--------------|
| **Snap to source port** | Snap onto the ports that feed it (see below) |
| **Snap to destination port** | Snap onto the ports it feeds |
| **Unsnap meter** | Shown when the meter is snapped; brings the card back |
| **Rename…** | Give it your own name |
| **Remove meter** | Remove it and join up the wires it sat between |

**Remove meter** connects whatever fed each channel straight to wherever that channel went, so the audio keeps flowing. Rules that mention the meter are removed with it.

## Snap a meter onto a port

A meter can sit on either end of the wire it is on, so the level shows on the node you care about instead of on a card of its own.

**By dragging:**

1. Drag the meter card onto the node that feeds it, or onto the node it feeds.
2. While you are over a node it can snap to, that node lights up with an accent ring and preview bars appear on the ports the levels will go to.
3. Let go to snap. Let go anywhere else and it is an ordinary move.

**From the menu:** right-click the meter › **Snap to source port** or **Snap to destination port**.

Once snapped:

- The card is hidden and each channel's bar sits under the name of the port it snapped to: under an input's name for a destination snap, under an output's name for a source snap.
- The meter is renamed after where it sits, for example "Daw Sink in meter" or "Pianoteq 9 out 9-16 meter" when it only covers some of the ports. A name you gave it yourself is kept.
- The meter keeps running in PipeWire, and the audio still goes through it.
- Wires through the meter are drawn straight from the source port to wherever the meter sends the audio. Meters snapped to a source and to a destination look the same on the wires.

### The snapped-to port stands for the meter's port

- **New wires go through the meter.** Drag a wire to or from a port with a meter on it and it connects to the meter instead, so the new connection is metered too.
- **Rules and the default node do the same.** A [patchbay rule](Patchbay-Rules) or the default node that connects to that port connects through the meter, and a wire through the meter counts as a wire to the port.
- **Wires that skip the meter are dashed.** Any other wire on that port, one that does not pass through the meter, is drawn dashed. Connect the same pair again by hand and the dashed wire is replaced by one through the meter, as one undo step.
- **Disconnect works on what you see.** Right-click the port › **Disconnect** removes the wires shown on it, beyond the meter. The meter itself stays in place.

### What can snap

- **Snap to source port** needs each channel to be fed by at most one port, at least one channel to be fed, and no channel that sends audio on without being fed.
- **Snap to destination port** needs each channel to feed at most one port, at least one channel to feed something, and no channel that is fed without sending audio on.
- When dragging, every port the meter would snap to has to be on the node you are over.

When a snap isn't possible, the menu item is greyed out and no node lights up while you drag.

## Meter a whole node

To meter every input or output of a node in one go:

1. Right-click the node › **Meter inputs (n)** or **Meter outputs (n)**. The number is how many audio ports it has on that side.
2. ZestBay adds the meters, snaps them onto the node and moves every wire on those ports onto the meters, so the audio goes through them without a gap.

<p align="center">
  <img src="https://raw.githubusercontent.com/lemonxah/zestbay/main/docs/screenshots/node-meters-crop.png" alt="Daw Sink's node menu: Unsnap meter, Remove snapped meter, Meter inputs (2), Meter outputs (2)" width="430">
</p>

- Ports with nothing connected are metered too, so anything you connect later is metered.
- Meters come in 1–6 and 8 channels, so ports are split into meters of 8, with what is left in one meter of up to 6. Two ports get one stereo meter; Pianoteq's 16 outputs get two 8-channel meters; 7 ports get a 6-channel and a 1-channel meter.
- Each meter is named after its place, for example "Pianoteq 9 out 1-8 meter" and "Pianoteq 9 out 9-16 meter".
- It works on devices, app streams, plugins and virtual devices, but not on subgraph nodes or on meters.
- If a meter does not start, a toast says "Could not meter … the meter did not start".

This is not an undo step; use **Remove snapped meters** (below) to take them off again.

## Take meters off again

| To | Do this |
|----|---------|
| Bring the cards of the meters on one node back | Right-click the node › **Unsnap meter** (or **Unsnap n meters**) |
| Remove the meters on one node | Right-click the node › **Remove snapped meter** (or **Remove n snapped meters**). The wires are joined up again |
| Bring every snapped meter back as a card | Right-click empty canvas › **Unsnap all n meters** (**Unsnap meter** when there is one) |
| Undo a snap or unsnap | **Ctrl+Z** |

**Unhide all** in the canvas menu also unsnaps every meter, since snapped meters are hidden cards.

An unsnapped meter comes back as a card where it was and gets its plain name back ("Meter (2 ch)"), unless you named it yourself.

## When the port goes away

If the port a meter is snapped to goes away (its wire removed, the device unplugged), the meter stays snapped:

- After about 10 seconds its card shows again so you can still reach it, with the toast "Snapped meter shown as a card until the port it sits on is back". Right after ZestBay starts it waits up to 30 seconds, to give devices time to appear.
- It goes back under the port by itself once the wire is back (the device returns, PipeWire restarts).
- To keep it as a card for good, right-click the card › **Unsnap meter**.

## Good to know

- A meter costs next to nothing: one peak per channel per audio cycle. The **CPU usage** window lists all meters as one **Meters (n)** row; click it to see each meter under it.
- Meters are saved like any plugin. Which meters are snapped, and on which side, is saved with the session (`docked-meters.json`), so they come back snapped after a restart.
- Hidden snapped meters never get in the way when nodes are placed or laid out.
- Dragging a single selected meter snaps as usual. When several nodes are selected, dragging moves the whole group and nothing snaps.
- A meter only measures what is wired through it. To see a level, put a meter in the path.
