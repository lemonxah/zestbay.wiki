You can control any plugin parameter from a MIDI controller or from a key on your keyboard. Both work for every plugin format ZestBay hosts (LV2, LADSPA, VST2, VST3 and CLAP), and you set them up in the plugin's parameter window: **MIDI** for a controller, **KEY** for a keyboard key.

To open the parameter window, click **Params** on the plugin's node.

## MIDI control

### Connect your controller first

A MIDI mapping listens on the plugin's own MIDI input. Every plugin node has one, called `midi_in`.

1. Find your controller in the graph. It shows up as a node with a MIDI output port.
2. Drag a wire from the controller's MIDI output to the plugin's `midi_in` port.

Do this for every plugin you want to control. One controller can feed several plugins. A [patchbay rule](Patchbay-Rules) for the connection makes ZestBay reconnect it whenever the controller and the plugin are both there.

### Learn a mapping

1. Connect the controller to the plugin (see above).
2. Open the plugin's parameter window.
3. Press **MIDI** on the parameter you want to control. The row shows **Listening…**.
4. Move a knob or fader, or press a button or key, on your controller.

That's it. The first control change (CC) or note that arrives on the plugin's MIDI input is mapped, and the row shows a chip such as **CC 7 ch1** or **Note 36 ch10**. Note-offs are ignored while listening, so pressing and releasing a pad learns the pad.

- To stop listening without mapping anything, press **MIDI** again.
- Pressing **MIDI** on another parameter, or **KEY**, also stops the first one listening.
- Press **MIDI** on a mapped parameter to learn a different control for it. Each parameter has one MIDI control; the new one replaces the old one.
- To remove a mapping, click its chip.

From a terminal, `zbctl plugin learn PLUGIN PARAM` starts listening the same way, and `zbctl plugin learn --cancel` stops it. See [zbctl](zbctl).

### How a control moves the parameter

ZestBay picks how a control drives the parameter from the kind of parameter it is.

**Parameters with a range** (sliders) follow the control directly. The 0–127 of the control is spread over the parameter's whole range.

- Parameters with fixed steps, such as a mode or a number of voices, snap to those steps.
- LV2 and LADSPA parameters marked as logarithmic, such as many frequency controls, follow a logarithmic curve, so every doubling of the value gets the same amount of knob travel.
- A note mapped to a slider uses its velocity, and goes back to the bottom when you let go.

**On/off parameters** have a **Momentary** switch under their MIDI chip:

| Momentary | What a button press does |
|-----------|--------------------------|
| Off (default) | Each press switches the parameter on or off. Releasing does nothing. |
| On | The parameter is on while you hold the button, and off when you let go. |

A CC counts as pressed above 63 and released at 63 or below. A note counts as pressed on note-on and released on note-off. Use **Momentary** for push to talk, for example with the [Zestins](Installing-Plugins#zestins-zestbays-own-lv2-plugins) Push to Talk plugin. A momentary parameter always starts off when a session opens.

The MIDI mappings window shows these three ways as **Continuous**, **Toggle** and **Momentary**.

### MIDI channels

A learned mapping listens on the channel you used when you learned it, so the same CC on another channel can control something else. The chip shows the channel, for example **ch1**.

A mapping can also listen on every channel. Those show **any ch** in the MIDI mappings window, and they only answer when no mapping for that exact channel exists. You get one by setting `"channel": null` for it in `midi_mappings.json` while ZestBay is closed (see [Configuration Files](Configuration-Files)).

### Several controllers and several plugins

Mappings belong to the plugin, not to the controller. That means:

- Every controller connected to a plugin's MIDI input can drive that plugin's mappings.
- The same CC can control a parameter in one plugin and a different parameter in another. Send the controller to both plugins and one knob moves both.
- To keep two controllers apart on one plugin, have them send on different channels, or use different CCs.

### Conflicts

Within one plugin, a control (the same CC or note on the same channel) can only drive one parameter. If you learn a control that already drives another parameter of the same plugin, ZestBay asks:

> CC 7 on channel 1 from "…" is already assigned to: "…". Reassign to the current parameter?

**Reassign** moves the control to the parameter you are learning, and the old parameter loses its mapping. **Cancel** keeps things as they were.

### The MIDI mappings window

Open it from the menu button at the right of the toolbar › **MIDI mappings…**.

It lists every mapping in the session. Each row shows:

- the plugin and parameter, such as **Zestins EQ > Low**,
- the control and channel, such as **CC 7 · ch 1**,
- the name of the plugin whose MIDI input it listens on,
- the mode: **Continuous**, **Toggle** or **Momentary**.

Type in **Filter mappings** to find a mapping by plugin, parameter or control. Click the bin button on a row to remove that mapping.

### Unplugged controllers

Unplugging a controller doesn't touch your mappings. They stay with the plugin and keep waiting. When you plug the controller back in, connect it to the plugin's MIDI input again (or let a [patchbay rule](Patchbay-Rules) do it), and the mappings work straight away.

### What gets saved

MIDI mappings are saved with the [session](Sessions) in `midi_mappings.json`, and come back when you restart ZestBay. Removing a plugin removes its mappings.

MIDI is read in the plugin's audio callback and the parameter is set right there, so a mapped control responds in the same audio cycle. The parameter window follows along.

## Keyboard control

Every plugin parameter also has a **KEY** button next to **MIDI**. Press it, then press a key or a key combination, and that key controls the parameter from any window, even while ZestBay is hidden.

### Bind a key

1. Open the plugin's parameter window.
2. Press **KEY** on the parameter.
   - For an on/off parameter, the row shows **Press a key…** straight away.
   - For any other parameter, first choose what the key does (see below), then the row shows **Press a key…**.
3. Press the key or combination you want, for example **F9** or **Ctrl+Alt+M**.
4. Your desktop may ask you to confirm the shortcut.

The key shows as a chip under the parameter. Click the chip to remove the key.

- Press **Escape**, or **KEY** again, to cancel.
- Modifier keys on their own don't count: hold them and press another key.
- If the row says **Try another key…**, ZestBay can't use that key. Letters, digits, F1 to F35, the keypad, arrows, editing keys such as Insert, Delete, Home, End, Page Up and Page Down, common punctuation, and the media and volume keys all work, with any mix of Ctrl, Alt, Shift and Super.

### What the key does

**On/off parameters:** each press switches the parameter. Turn on **Momentary** under the key's chip to have it on only while the key is held, for example for push to talk with the [Zestins](Installing-Plugins#zestins-zestbays-own-lv2-plugins) Push to Talk plugin. An on/off parameter has one key; binding another replaces it. A momentary parameter always starts off when a session opens.

**Other parameters:** **KEY** opens a menu.

| Choice | What a press does | The chip shows |
|--------|-------------------|----------------|
| **Step up** | Moves the parameter up by a twentieth of its range | **F9 up** |
| **Step down** | Moves it down by a twentieth of its range | **F9 down** |
| **Set to** *value* | Sets it to the value it has now | **F9 sets 0.500** |
| **Set to** *value* **while held** | Sets it to that value while you hold the key. When you let go, the parameter goes back to the value it had before you pressed. | **F9 held sets 0.500** |

For **Set to**, first move the parameter to the value you want, then press **KEY**: the menu offers the current value. Parameters with fixed steps move at least one step at a time, and logarithmic ones step along their curve.

A parameter can have several keys: one for **Step up**, one for **Step down**, one for **Set to … while held**, and as many **Set to** keys as you like, each with its own value.

### Your desktop assigns the key

ZestBay doesn't grab keys itself. It asks your desktop for a global shortcut through the XDG GlobalShortcuts portal, and suggests the key you pressed. The desktop has the last word:

- It may ask you to confirm, and you can change the key in its shortcut settings. Once the desktop tells ZestBay which key it assigned, the chip shows that key.
- Each shortcut is listed in your desktop's settings by plugin and parameter, for example **Zestins Push to Talk: Talk**, or **Zestins EQ: Low up** for a step key.

The line under the chip tells you where you stand:

| Line | What it means |
|------|---------------|
| **Waiting for the desktop…** | ZestBay has asked and the desktop hasn't answered yet |
| **Add this to your Hyprland config:** and a `bind` line | You're on Hyprland; see below |
| **If the key does nothing, choose one for ZestBay in your desktop's shortcut settings.** | The desktop took the shortcut but hasn't said which key it gave it |
| **This key does nothing yet:** and a reason | Your desktop has no GlobalShortcuts portal, or it refused. Use `zbctl` instead (see below). |

### Hyprland

Hyprland lists ZestBay's shortcuts in `hyprctl globalshortcuts`, but you bind the keys yourself. ZestBay shows the line to add under the key's chip. Select it, copy it into `hyprland.conf`, and save. For example:

```
bind = , F9, global, zestbay:zestins-push-to-talk-talk
```

The part after `zestbay:` is the shortcut's id. It is made from the plugin's and the parameter's names, with `-up`, `-down`, `-set` or `-hold-set` added for the menu choices, and a number added if the id is already taken. If you bind a different key to the same parameter later, the id can change, so copy the new line.

The global volume keys for the master volume work the same way; see [Global volume keys](Volume-Control#global-volume-keys).

### Without the portal: zbctl

If your desktop has no GlobalShortcuts portal, bind the key in your desktop's own shortcut settings to a [`zbctl param`](zbctl) command instead:

| To | Command |
|----|---------|
| Switch on, off, or flip | `zbctl param "Zestins Push to Talk" talk on` (or `off`, `toggle`) |
| Step | `zbctl param "Zestins EQ" low_gain +5%` (or `-5%`, a share of the range) |
| Set a value | `zbctl param "Zestins EQ" low_gain =-6` |
| Back to the default | `zbctl param "Zestins EQ" low_gain default` |

For a hold-to-talk key, run one command on press and another on release. On Hyprland, `bindr` runs on release:

```
bind  = , F9, exec, zbctl param "Zestins Push to Talk" talk on
bindr = , F9, exec, zbctl param "Zestins Push to Talk" talk off
```

Run `zbctl param PLUGIN` to list a plugin's parameters. Plugin names can be written as shown in ZestBay or in lowercase with `_`, such as `zestins_eq`.

### What gets saved

Key bindings are kept in `key_bindings.json` in the main configuration folder, not in a session. A key does nothing while its plugin isn't loaded. Removing a plugin removes its keys.

## Volume, too

A plugin parameter can also act as the plugin's volume, so the mixer, the tray, the master volume and the volume keys can drive it. See [Plugin volumes](Volume-Control#plugin-volumes).

The parameters can also be controlled over the network with [OSC](OSC-Remote-Control).
