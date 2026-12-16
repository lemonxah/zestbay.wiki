This page walks you through your first hour with ZestBay. You install it, look around the window, connect a few things, add a plugin and save your first preset. By the end you will have a level meter, a virtual sink or a processed microphone, and a default output. Each step uses the exact labels you see on screen.

<p align="center">
  <img src="https://raw.githubusercontent.com/lemonxah/zestbay/main/docs/screenshots/main-dark.png" alt="The ZestBay window: toolbar at the top, the graph of nodes and wires in the middle, the status bar at the bottom" width="900">
</p>

## 1. Install ZestBay

Follow [Installation](Installation) for your distro. Also install the optional `zestins` package: it gives you ZestBay's own small LV2 plugins (EQ, Compressor, Gate and more), and this tutorial uses them. The AppImage already includes them.

You need a running PipeWire session. Every current desktop distro uses PipeWire by default.

## 2. First launch

Start **ZestBay** from your application menu, or run `zestbay` in a terminal.

The first time, ZestBay opens a session called `default` and starts looking for plugins in the background. The status bar shows **Discovering plugins…** with a percentage until it is done. You can keep working while it runs.

### The toolbar

From left to right:

- **Current Session** and the session button. It shows the open session. Click it to switch sessions or make a **New session…** (see [Sessions](Sessions)).
- **Search nodes and ports** (Ctrl+F). Nodes that don't match fade out.
- **Add plugin** opens the plugin browser.
- **Rules** opens the patchbay rules. The dot means rules are on, and the number is how many rules you have.
- The tempo button (for example *120 BPM · 4/4*) sets the tempo that tempo-synced plugins follow (see [Plugin Tempo](Plugin-Tempo)).
- **Scroll** with **Zoom** and **Pan** picks what the mouse wheel does on the canvas.
- Zoom out, the zoom level (click it to reset to 100%), zoom in, and **Fit to view**.
- Snap to grid and the grid size.
- Graph density and card density: how far apart nodes sit, and how big the cards are.
- The gear button opens **Preferences**.
- The menu button (☰) holds **Enable rules**, **Exclusive mode**, **Apply rules now**, **Manage plugins…**, **Extensions…**, **CPU usage…**, **Restart PipeWire…**, **Keyboard shortcuts…**, **About ZestBay** and **Quit**.

On a narrow window the view controls move to a second row.

### The canvas

The middle of the window is the graph. Every PipeWire node is a card. Outputs are on the right edge of a card, inputs on the left. Sources sit on the left of the graph and sinks on the right.

Each kind of node has its own colour and icon. With the default theme:

| Colour | Kind |
|---|---|
| Teal | Devices: speakers, headphones, microphones, webcams |
| Blue | Virtual devices, such as a virtual sink you made |
| Orange | Apps playing or recording (Firefox, Spotify, Discord) |
| Violet | Plugins, with their format (LV2, VST3, CLAP...) in the header |
| Pink | MIDI devices |
| Green | Subgraphs |

Wires take the colour of their signal: blue for audio, pink for MIDI and orange for video. A filled port has something connected; a hollow one doesn't. A red dashed line with a ⊘ is a blocked connection (see [Patchbay Rules](Patchbay-Rules)).

Device and app cards have a volume slider. Devices also show their hardware volume (**HW**) and their profile, such as *Analog Stereo Duplex*.

Other themes change these colours. See [Themes](Themes).

### The status bar

- **n nodes · n links**: what PipeWire has right now.
- A colour key: **Audio**, **MIDI**, **Video** and **Unconnected**.
- **CPU** with a small graph. Click it to open the **CPU usage** window.
- The rules state: **Rules active**, **Rules active · non-exclusive** or **Rules off**. Click it to open the rules.

## 3. Move around

1. Scroll the wheel to zoom around the cursor.
2. Drag on empty canvas to pan. A middle-drag also pans, and so does holding **Space** while you move the mouse.
3. Press **Home** to fit the whole graph in the window.
4. Drag a card by its header to move it. Cards snap to the grid.
5. Press **L** (or use the button at the top right of the canvas) for **Auto layout**. It lines nodes up by signal flow.
6. Press **?** or **F1** for the full list of keys.

If you prefer the wheel to pan, switch **Scroll** to **Pan** in the toolbar. Hold **Ctrl** to do the other one. More in [Graph View](Graph-View) and [Keyboard Shortcuts](Keyboard-Shortcuts).

## 4. Connect two ports

Play something in an app, for example a video in Firefox. Its card appears in orange.

1. Press and hold on one of the app's output ports (the dots on the right edge).
2. Drag to an input port of your headphones or speakers. Ports you can drop on get a ring.
3. Let go. A blue wire appears and the sound goes there.

To connect left and right in one go, hold **Shift** while you drag. The tip next to the cursor says **Hold Shift to connect all 2 ports**. Drop on the first port and ZestBay pairs the rest in order.

To remove a wire, click it and press **Delete**, or right-click it and choose **Disconnect**. To clear everything on one port, right-click the port and choose **Disconnect**. **Ctrl+Z** undoes either.

## 5. How rules get learned

When you connected that wire, ZestBay learned a rule. Look at the **Rules** button: the number went up.

1. Click **Rules** to open **Patchbay Rules**. You see a rule from the app to the device, with the ports you paired.
2. Close the app and open it again. ZestBay connects it the same way by itself.
3. Disconnect the wire in ZestBay. That port pair is taken out of the rule again, and a rule with no pairs left is removed.

Learning is on by default. Turn it off with **Preferences › General › Auto-learn patchbay rules**.

### Exclusive mode

**Exclusive mode** is on by default. It means that a source with rules is kept to exactly the connections its rules allow. If something else connects it somewhere new, for example the app's own output setting, `pavucontrol` or another patchbay, ZestBay removes that link again.

So with Exclusive mode on, make your connections in ZestBay. It then learns them and keeps them.

If you want rules to only add links and never remove any:

1. Open the menu (☰).
2. Untick **Exclusive mode**.

The status bar now says **Rules active · non-exclusive**. **Enable rules** in the same menu turns rules off completely. More in [Patchbay Rules](Patchbay-Rules).

## 6. Add your first plugin

We will put an EQ between an app and your speakers.

<p align="center">
  <img src="https://raw.githubusercontent.com/lemonxah/zestbay/main/docs/screenshots/add-plugin.png" alt="The Add plugin window with format tabs, Rescan, a category menu and a list of plugins" width="600">
</p>

1. Click **Add plugin** in the toolbar.
2. Type `zestins eq` in **Search by name, author or category**.
3. Click **Add** next to **Zestins EQ** (or press **Enter**).

The plugin appears in the middle of the view as a violet card. To place it somewhere else, right-click the empty canvas there and choose **Add plugin…** instead.

If you don't see any Zestins, check that the `zestins` package is installed, then press **Rescan** in the same window. See [Troubleshooting](Troubleshooting#a-plugin-is-not-in-add-plugin).

### Drop it onto a wire

1. Drag the Zestins EQ card by its header over the wire from your app to your speakers.
2. Dashed lines show how it will be wired in.
3. Let go. The plugin now sits in that connection, and the sound flows through it.

The rules follow along: the old app-to-speakers pair is replaced by app-to-EQ and EQ-to-speakers. **Ctrl+Z** takes the plugin out again and puts the original wire back.

## 7. Change its settings

Every plugin card has four buttons at the bottom:

- **On** switches the plugin on or off. Off is silent.
- **Bypass** lets the sound through unprocessed.
- **UI** opens the plugin's own window, if it has one. The Zestins all do.
- **Params** opens ZestBay's own parameter window.

Click **Params**. The window lists every parameter with a slider or a switch. You can type a value, press the reset button next to a parameter to put back its default, or **Reset all**. **Filter parameters** finds one by name.

<p align="center">
  <img src="https://raw.githubusercontent.com/lemonxah/zestbay/main/docs/screenshots/parameters.png" alt="A plugin's parameter window with On and Bypass, a filter field, Reset all and a slider per parameter" width="450">
</p>

The **MIDI** and **KEY** buttons on each parameter let a MIDI controller or a keyboard key drive it. See [MIDI and Keyboard Control](MIDI-and-Keyboard-Control).

ZestBay saves the settings by itself. They come back the next time you start it.

## 8. Save a preset

A preset keeps the settings so you can use them again on any other Zestins EQ.

1. Set the EQ the way you like it.
2. On the card, above **On**, press **Save**.
3. Type a name, for example *Voice*.
4. Press **Save as new preset**.

The preset name now shows on the card. When you change a value afterwards, a `*` appears after the name. Pick a preset from the card's dropdown to apply it. **Ctrl+S** saves every changed plugin into its selected preset.

More in [Plugin Presets](Plugin-Presets).

## 9. Add a level meter

Meters are built into ZestBay. They show the level of each channel right on the graph.

1. Right-click empty canvas.
2. Choose **Add meter › 2 channels (stereo)**.
3. Drag the meter onto a wire, just like the EQ.

Or meter a node directly: right-click it and choose **Meter outputs (2)** (or **Meter inputs**). The bars then sit under the node's own port names. See [Level Meters](Level-Meters).

## 10. Make a virtual sink

A virtual sink is an output device that only exists in software. A common use is a separate sink for voice chat, so you can treat it on its own.

1. Right-click empty canvas and choose **Add virtual device…**.
2. Under **Name**, type `Comms Sink`.
3. Under **Type**, keep **Output device**.
4. Keep **Channels** at 2 and press **Add device**.
5. A blue **Comms Sink** card appears. Wire its outputs to your headphones, with a plugin in between if you like.
6. In your voice chat app, pick **Comms Sink** as the output.

Virtual devices exist while ZestBay runs. Keep it running in the tray if apps use them. See [Subgraphs and Virtual Devices](Subgraphs-and-Virtual-Devices).

## 11. Or make a processed microphone

A subgraph can show up as a microphone, so apps record your voice after your plugins.

1. Right-click empty canvas and choose **New empty subgraph…**.
2. Under **Name**, type `Mic Chain`.
3. Set **Inputs** to 1 for a mono microphone.
4. Under **Show to apps as a device**, turn on **Input device**.
5. Press **Create subgraph**. A green card appears.
6. Wire your microphone's output to the subgraph's input.
7. Press **Open subgraph** on the card (or double-click it). You are now inside it.
8. Use **Add plugin** to add, for example, **Zestins Gate** and **Zestins Compressor**. Wire the input node through them to the output node.
9. Press **Escape**, or click **Main** at the top left, to go back.
10. In your app (Discord, OBS), pick **Mic Chain Out** as the microphone.

## 12. Set the default node

The default node is where app streams go when no rule says otherwise.

1. Right-click your speakers, headphones, a virtual sink or a plugin.
2. Choose **Set as default**.

The card gets a **default** tag. A new app that has no rule now plays there. To undo it, right-click the same node and choose **Clear default**.

With Exclusive mode on, an app without a rule is kept on the default node. To send it somewhere else, connect it in ZestBay so a rule is learned.

## Where to go next

- [Graph View](Graph-View): everything about the canvas, wire styles and layout.
- [Patchbay Rules](Patchbay-Rules): writing rules by hand, block rules and backups.
- [Plugin Hosting](Plugin-Hosting) and [Installing Plugins](Installing-Plugins): formats, plugin folders and crash protection.
- [Volume Control](Volume-Control): the mixer, tray volume icons and global volume keys.
- [Sessions](Sessions): several setups, and session managers.
- [System Tray](System-Tray): run ZestBay in the background.
- [zbctl](zbctl) and [OSC Remote Control](OSC-Remote-Control): control ZestBay from scripts and other devices.
- [Preferences](Preferences) and [Themes](Themes): make it yours.
- [Troubleshooting](Troubleshooting): when something doesn't work.
