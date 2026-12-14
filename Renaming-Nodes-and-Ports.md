You can give plugins, meters, subgraphs and virtual devices names of your own, and rename the ports of any plugin. Names are saved, show everywhere in ZestBay, and wires and rules follow them.

## Rename a plugin or meter

1. Right-click the plugin (or meter) › **Rename…**.
2. The **Rename plugin** dialog opens with the current name selected, so just type the new one.
3. Press **Enter** or click **Rename**.

An empty name is ignored; the plugin keeps its old one.

The new name:

- shows on the node and in the **CPU usage** window and the tray,
- is saved with the plugin, so it comes back after a restart,
- is carried over to the plugin's saved wires, so they reconnect under the new name,
- replaces the old name in any [patchbay rule](Patchbay-Rules) that used it.

A meter you rename keeps your name. Without one, ZestBay names a snapped meter after where it sits ("Daw Sink in meter") and goes back to a plain name such as "Meter (2 ch)" when you unsnap it. See [Level meters](Level-Meters).

## Rename a subgraph or virtual device

| Node | Menu item | What to change |
|------|-----------|----------------|
| Subgraph | Right-click › **Edit subgraph…** | **Name** in the **Edit subgraph** dialog, then **Save** |
| Virtual device | Right-click › **Edit virtual device…** | **Name** in the **Edit virtual device** dialog, then **Save** |

Both dialogs also hold the node's other settings. See [Subgraphs and virtual devices](Subgraphs-and-Virtual-Devices).

## What can't be renamed

Hardware devices and app streams are named by their owners (the sound card driver, the app), so they have no **Rename…** item. If a name is too long for its card, hover the title to see it in full, or raise **Preferences › Graph › Maximum node width**.

## Rename a plugin's ports

<p align="center">
  <img src="https://raw.githubusercontent.com/lemonxah/zestbay/main/docs/screenshots/port-menu-crop.png" alt="The port menu on an LSP Mixer input: Rename port… and Disconnect" width="420">
</p>

1. Right-click the port's **name** on a plugin node, or right-click its pin and let go without dragging.
2. Choose **Rename port…**.
3. Type the new name in the **Rename port** dialog and press **Enter** or click **Rename**.

To go back to the original name, open the dialog again, clear the field and click **Rename** (the field says "Port name (empty restores the original)").

Renamed ports:

- keep the place in the port list they had before you renamed them,
- show the new name on the card, in the pin tooltip and in search,
- leave wires and rules alone: PipeWire still knows the port by its original name, and so do other patchbays.

Port names are saved with the plugin in `plugins.json`, so they come back after a restart.

### LSP mixers

For the LSP Mixer plugins (x4, x8 and x16, mono and stereo), ZestBay shows each input under the channel name you gave it inside the plugin, with **L** and **R** added for stereo channels, for example "Comms L" and "Comms R". A port name you set yourself in ZestBay wins over the plugin's channel name.

## Port names and presets

Port names can be saved in a [plugin preset](Plugin-Presets), so a preset for a mixer can bring its channel labels with it.

- **Saving** a preset saves the plugin's current port names with it.
- **Applying** a preset that has port names replaces the plugin's port names with the preset's. A port the preset has no name for goes back to its original name.
- **Applying** a preset saved without port names (including every preset from before this feature) leaves your names alone.
- A preset shows the modified **\*** marker when its saved port names differ from the plugin's, and its menu lists **Port names** under **Changed:**.
- **Ctrl+S** writes every plugin's current settings, port names included, back into the preset it has selected, for the plugins that differ from it. Plugins with no preset selected are skipped; nothing new is created.

## The rest of the port menu

The same port menu has **Disconnect**, which removes every wire on that port (**Disconnect n links** when there are several). It is greyed out when nothing is connected. On device and app ports, **Disconnect** is the only item.

Right-dragging from a pin to another node still draws a block, as everywhere else (see [Blocking connections](Graph-View#blocking-connections)).
