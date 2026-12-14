Every keyboard and mouse shortcut in ZestBay's graph view, in one place. Inside the app, press **?** or **F1**, click the **?** button at the bottom right of the canvas, or use the menu (☰) › **Keyboard shortcuts…** to see the list.

## Where shortcuts work

- **Anywhere in the main window:** **Ctrl+F**, **Ctrl+S**, **Ctrl+Q** and **F1**.
- **On the canvas:** everything else. The canvas takes keyboard focus as soon as you move the pointer over it, unless you are typing in a text field or a menu or dialog is open. Clicking the canvas gives it focus too.

If a canvas key does nothing, move the pointer over the graph and try again.

## Move around

| Key or gesture | Action |
|----------------|--------|
| Wheel | Zoom around the pointer, or pan up and down when the top bar's **Scroll** switch is on **Pan** |
| Ctrl+wheel | Do the other one: pan in Zoom mode, zoom in Pan mode |
| Shift+wheel, tilting wheel, sideways touchpad swipe | Pan sideways |
| Touchpad two-finger scroll | Pan, in both modes |
| Pinch | Zoom, on a touchpad or touchscreen |
| Middle-drag | Pan |
| Left-drag on empty canvas | Pan, or draw a selection box when **Drag on empty canvas** is **Select** |
| Shift (hold, then drag on empty canvas) | Do the other one: select instead of pan, or pan instead of select |
| Space (hold) | Pan by just moving the mouse, from anywhere, even over a node or while dragging a node or a wire |
| W | Switch what a left-drag on empty canvas does: pan or select. Remembered |
| Home | Fit the whole graph in the view (never zooms past 100 %) |
| F | Frame the selected nodes, or everything when none are selected |
| Ctrl+= or Ctrl++ | Zoom in 10 % |
| Ctrl+- | Zoom out 10 % |
| Ctrl+0 | Reset zoom to 100 % |

Zoom goes from 25 % to 300 %. See [Moving around](Graph-View#moving-around) for more.

## Select

| Key or gesture | Action |
|----------------|--------|
| Click a wire or block line | Select it (and nothing else) |
| Click a node | Start moving it; this clears the selection rather than selecting the node |
| Ctrl+click | Add a node, wire or block line to the selection, or take it out |
| Drag a box on empty canvas | Select every node and wire the box touches (in Select mode, or with Shift in Pan mode) |
| Ctrl (or Shift in Select mode) when you start the box | Add the box to the current selection |
| Ctrl+A | Select all nodes and wires (not block lines) |
| Click empty canvas | Clear the selection |
| Esc | See [Esc](#esc) below |

## Connect

| Key or gesture | Action |
|----------------|--------|
| Drag from a pin to a pin | Connect the two ports |
| Shift (hold while dragging a wire) | Connect all of the node's ports of that type, starting at the port you drop on |
| Right-drag from a pin to a pin | Block that pair of nodes (a red dashed line) |
| Right-click a pin (without dragging) or a port name | Port menu: **Rename port…** (plugins), **Disconnect** |
| Drag a plugin onto an audio wire | Insert the plugin into that connection |
| Space (hold while dragging a wire) | Pan without dropping the wire |

See [Connecting](Graph-View#connecting) and [Blocking connections](Graph-View#blocking-connections).

## Edit

| Key or gesture | Action |
|----------------|--------|
| Delete or Backspace | Disconnect the selected wires, remove the selected plugins, subgraphs and virtual devices (it asks first), hide the other selected nodes, and remove the selected block rules |
| Arrow keys | Nudge the selected nodes one grid step; with snap to grid off, 1 px |
| Shift+arrow keys | With snap to grid off, nudge 10 px |
| Drag a node | Move it; drag a selected node to move the whole selection |
| Shift (hold while dragging a node) | With snap to grid off, snap next to nearby nodes |
| Ctrl+Z | Undo |
| Ctrl+Shift+Z or Ctrl+Y | Redo |
| Double-click a subgraph | Open it |
| Right-click | Menus for nodes, wires, ports, block lines and the canvas |
| Enter | In the **Delete selection?** dialog: delete |

Undo covers node moves, Auto layout, wires you connect or disconnect, dropping a plugin onto a wire, snapping and unsnapping meters, and hiding nodes. See [Undo and redo](Graph-View#undo-and-redo).

## Volume

| Key or gesture | Action |
|----------------|--------|
| Drag or click a node's volume slider | Set the volume |
| Wheel over a volume slider | Change the volume one step (5 % by default) |
| Double-click a volume slider | Set it to 100 % |
| Click the speaker icon on a volume row | Mute or unmute |

See [Volume control](Volume-Control) for steps, dB mode and the mixer.

## Layout

| Key | Action |
|-----|--------|
| L | Auto layout; pinned nodes stay where they are |
| Shift+L | Auto layout including pinned nodes |
| Shift+click the Auto layout button | The same as Shift+L |

## Application

| Key | Action |
|-----|--------|
| Ctrl+F | Jump to **Search nodes and ports** |
| Esc (in the search field) | Clear the search and go back to the canvas |
| Ctrl+S | Save every modified plugin's settings into its selected preset |
| F1 or ? | Show the shortcut list |
| Ctrl+Q | Quit ZestBay, even when **Close to tray** is on |

**Ctrl+S** only touches plugins whose settings differ from the preset they have selected. Plugins with no preset selected are skipped, and nothing new is created. A toast says how many presets were saved, or "No modified presets to save". See [Plugin presets](Plugin-Presets).

## Esc

**Esc** on the canvas does the first of these that applies:

1. While a plugin is following the pointer to be placed: put it down where it is.
2. While you are dragging a wire: cancel it.
3. When something is selected: clear the selection.
4. Inside a subgraph: go back up one level.

## Good to know

- On keyboards where **?** needs Shift, **Shift+/** works too.
- **W**, **F** and **L** ignore key repeat, so holding them down does not toggle or re-run over and over.
- For keys that control plugin parameters from any window, see [MIDI and keyboard control](MIDI-and-Keyboard-Control).
