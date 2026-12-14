ZestBay can change the volume of any node that has one: hardware sinks and sources, app streams, virtual devices, and plugins once you pick which parameter is their volume. You can do it on the node itself, in the mixer, from the tray, with global keys, with [zbctl](zbctl) and over [OSC](OSC-Remote-Control). One node can be the master volume, which is the one your volume keys and the ZestBay tray icon drive.

![Node volume and hardware volume rows](https://raw.githubusercontent.com/lemonxah/zestbay/main/docs/screenshots/volume-crop.png)

## Volume on a node

A node with a volume has a volume row with a speaker icon and a slider.

| Do this | What happens |
|---------|--------------|
| Drag the slider | Sets the volume |
| Scroll on the slider | One volume step per notch (see [Volume steps](#volume-steps)) |
| Double-click the slider | Sets it to 100% |
| Click the speaker icon | Mutes or unmutes |

The level shows next to the slider in percent, or in dB with **Show volumes in dB** on (see [Showing volumes in dB](#showing-volumes-in-db)). A muted node shows **muted**.

### Hardware volume (the HW bar)

Sound cards with their own mixer control get a second row marked **HW**. This is the card's own hardware volume, the same kind of control `alsamixer` shows, and it is separate from PipeWire's volume above it. With **Show volumes in dB** on, it shows the device's own dB value.

- Drag, scroll or click its speaker icon the same way as the normal row. Double-click does nothing on the HW bar.
- Right-click the node › **Hide hardware volume** if you don't want it. **Show hardware volume** brings it back. Hidden HW bars are kept with your preferences, so they stay hidden in every session.
- From the command line, add `--hw`: `zbctl volume "Speakers" 80% --hw`, `zbctl mute "Speakers" --hw`.

## The mixer

Click the mixer button at the bottom right of the graph, next to the **?** button (its tooltip says **Volume mixer**). Click it again, or the close button in the mixer's header, to hide it.

The mixer has a strip for every node with a volume or a hardware volume, except hidden nodes. Strips are grouped in this order: sinks, sources, app playback streams, app recording streams, duplex devices, then plugins. Within a group they are sorted by name.

- Each strip has a fader and a mute button under it. Drag the fader, or scroll on it for one step per notch.
- A device with a hardware volume gets a second fader marked **HW**.
- A [virtual device](Subgraphs-and-Virtual-Devices) shows as one strip with an **IN** and an **OUT** fader.
- Hover a fader to see the node's name, its level in percent and, where it has one, in dB.
- When the strips don't fit, scroll on the strip area to move sideways.

## Plugin volumes

A plugin has no volume until you tell ZestBay which of its parameters is the volume. After that, the plugin gets a volume row on its node and a fader in the mixer, and the tray, the master volume, `zbctl volume`, `zbctl mute` and OSC can drive it.

### Pick the volume parameter

1. Click **Params** on the plugin's node, or right-click the plugin › **Choose volume parameter…**.
2. Find the parameter that sets the plugin's output level, for example **Output** volume on LSP Loudness Compensator.
3. Press **VOL** on that row. It lights up, and the line at the top of the window changes from **No volume** to **Volume:** and the parameter's name.

Only one parameter can be the volume. Press **VOL** on another row to move it there, or press the lit **VOL** again to stop using a volume. On/off parameters have no **VOL** button. Once a plugin has a volume, its right-click menu says **Volume:** and the parameter's name instead of **Choose volume parameter…**.

With `zbctl`:

```
zbctl plugin volume "LSP Loudness" volume
zbctl plugin volume "LSP Loudness" --clear
```

### How 0–100% maps onto the parameter

ZestBay looks at the parameter and picks one of three scales. You can't change it in the window; use `zbctl plugin volume PLUGIN PARAM --scale db|gain|range` to override it.

| Scale | Used for | 100% is | How the level moves |
|-------|----------|---------|---------------------|
| **db** | Parameters whose range goes below 0, such as a dB volume from −60 to +12 | 0 dB | The same cubic curve PipeWire uses for its own volumes, so 50% is about −18 dB |
| **gain** | Ranges from 0 up to at most 16 whose name has gain, level, vol, amp or dB in it | 1.0 | The same cubic curve, so 50% is a gain of 0.125 |
| **range** | Anything else | The top of the range | Straight across the whole range |

The dB scale is only used for parameters that go below 0. If you ask for it on one that doesn't, ZestBay uses gain (for ranges up to 16) or range instead.

### What 100% is

Under the volume line in the parameter window, **100% is** sets the parameter value the volume reaches at the top, in the parameter's own unit.

For example, set it to −12 on LSP Loudness Compensator. Now the whole volume sits at −12 dB and below, so the volume keys can never push it louder than that. The dB readouts show the plugin's real level, so 100% reads −12.0 dB.

- The value has to be inside the parameter's range and leave some room below it.
- If the parameter is above the new top, ZestBay pulls it down to it.
- Clear the field, or press **Reset**, to go back to the default: 0 dB, a gain of 1.0, or the top of the range.
- With `zbctl`: `zbctl plugin volume "LSP Loudness" --max -12`, and `--max default` to reset.

### What mute does

Next to **Mute** in the same row, pick what muting the plugin does:

| Choice | What mute does |
|--------|----------------|
| **Lower** (default) | Sets the volume parameter to its lowest value. Unmuting puts it back. |
| **Off** | Switches the plugin off, which makes it silent, like its **On** switch. Unmuting puts it back the way it was. |
| **Both** | Does both. |

**Also flip…** shows when the plugin has on/off parameters. Pick one (for example the plugin's own Enabled or Mute switch) and ZestBay flips it while the plugin is muted, and flips it back when you unmute. **No switch** turns that off.

While a plugin is muted with **Lower** or **Both**, changing its volume changes the level it comes back to, and it stays silent until you unmute.

With `zbctl`: `--mute-mode lower|off|both` and `--mute-switch PARAM` (or `--mute-switch none`).

## Master volume

The master volume is the node that the ZestBay tray icon, the global volume keys, `zbctl master` and the OSC `/zestbay/master` messages change.

- **Mark a node:** right-click any node with a volume › **Master volume**. In a plugin's parameter window, turn on the **Master** switch. Only one node is the master; marking another moves it.
- **No node marked:** ZestBay uses the [default node](Patchbay-Rules) (right-click a sink or plugin › **Set as default**).
- **With zbctl:** `zbctl master` shows it, `zbctl master +5%` changes it, `zbctl master --mute` toggles mute, `zbctl master --set NODE` marks a node, and `zbctl master --clear` goes back to the default node.

The master node is saved with the session, in `volume.json`.

## Volume icons in the tray

Any node with a volume can have its own icon in the system tray, next to the ZestBay icon.

- **Add one:** right-click the node › **Volume icon in tray**, or turn on **Tray** in a plugin's parameter window, or run `zbctl tray "Media Sink" on`.
- **Remove it:** the same switch, **Remove from tray** in the icon's own menu, or `zbctl tray "Media Sink" off`.
- `zbctl tray` lists the nodes that have one.

The icon only shows while its node is there, so a headset's icon comes and goes with the headset.

| On the icon | What happens |
|-------------|--------------|
| Hover | The node's name and level, and a reminder of what scroll and middle-click do |
| Scroll | One volume step per notch |
| Click or middle-click | Mute or unmute |
| Right-click | The icon's menu |

The icon's menu shows the node's name and level, then **Mute**, **Icon style**, **Icon colour**, **Show first letter**, **Show ZestBay** and **Remove from tray**.

The tray icons need a tray to show in. See [System Tray](System-Tray).

### Make the icons easy to tell apart

Each icon has its own style, colour and letter. Change them in the icon's menu, or right-click the node › **Tray icon** › **Style** / **Colour** and the letter options.

| Styles for playback | Styles for capture |
|---------------------|--------------------|
| **Speaker** | **Microphone** |
| **Headphones** | **Studio mic** |
| **Studio monitor** | **Headset** |

- **Automatic** (in the node's menu) picks Microphone for sources and recording streams, and Speaker for everything else.
- The Speaker lights up its waves as the level goes up. The other styles fill up with the level.
- A muted or silent node shows its icon's muted look.
- **Colours:** **Zest** (the two-tone default), **Orange**, **Lime**, **Red**, **Pink**, **Purple**, **Blue**, **Cyan**, **Yellow**, **White** and **Grey**. `zbctl tray NODE --color '#3b82f6'` takes any hex colour, and the menus then show it as **Custom**.
- **Letter:** a corner badge with a letter or digit. **Show first letter** (or **First letter of the name** in the node's menu) uses the first letter or digit of the node's name. `zbctl tray NODE --letter K` picks any other, and `--letter none` removes it.

With `zbctl`, `--style` takes `speaker`, `headphones`, `monitor`, `microphone`, `studio-mic`, `headset` or `auto`:

```
zbctl tray "USB Mic" --style studio-mic --color blue --letter auto
```

The tray icons and their looks are saved with the session, in `volume.json`.

## Global volume keys

ZestBay can take your keyboard's volume keys for the master volume, from any window.

1. Open **Preferences** › **Master volume** and turn on **Global volume shortcuts**.
2. ZestBay asks your desktop, through the XDG GlobalShortcuts portal, for three shortcuts: **Master volume up**, **Master volume down** and **Mute or unmute the master volume**. It suggests the volume keys for them.
3. Watch the line under the switch:
   - **Registered with the desktop.** It worked.
   - **Waiting for the desktop…** The desktop hasn't answered yet.
   - **Not available:** and the reason. Your desktop's portal has no GlobalShortcuts support, or it refused. Use the `zbctl` fallback below.

Each key press is one [volume step](#volume-steps) and shows the [volume pop-up](#the-volume-pop-up).

### KDE Plasma

Plasma already uses the volume keys for its own volume. Assign them to ZestBay in System Settings › Shortcuts.

### Hyprland

The shortcuts show up in `hyprctl globalshortcuts`. Bind the keys to them in `hyprland.conf`:

```
bindl = , XF86AudioRaiseVolume, global, zestbay:master-volume-up
bindl = , XF86AudioLowerVolume, global, zestbay:master-volume-down
bindl = , XF86AudioMute, global, zestbay:master-volume-mute
```

### Without the portal

On desktops without the portal, or if you want the key to repeat while you hold it, bind the keys to `zbctl` in your desktop's shortcut settings instead:

| Key | Command |
|-----|---------|
| Volume up | `zbctl master +5%` |
| Volume down | `zbctl master -5%` |
| Mute | `zbctl master --mute` |

On Hyprland that looks like this:

```
bindel = , XF86AudioRaiseVolume, exec, zbctl master +5%
bindel = , XF86AudioLowerVolume, exec, zbctl master -5%
bindl  = , XF86AudioMute, exec, zbctl master --mute
```

Use `+2dB` and `-2dB` instead if you prefer dB steps.

To put any other key on a plugin parameter, see [MIDI and Keyboard Control](MIDI-and-Keyboard-Control#keyboard-control).

## The volume pop-up

When a volume changes from outside the window, ZestBay shows the node's name, its new level and its tray icon on screen. That happens for:

- scrolling, clicking or **Mute** on the tray icons,
- the global volume keys,
- `zbctl master` (setting the level or muting),
- the OSC `/zestbay/master` messages.

Moving a slider in ZestBay, `zbctl volume` and `zbctl mute` don't show it.

On KDE Plasma it uses Plasma's own volume display, with a bar. If the icon has the default look (Speaker or Microphone, Zest colour, no letter), it even uses your icon theme's volume icons. On other desktops it is a notification, so you need a notification daemon running. It replaces itself while you keep scrolling instead of stacking up.

Turn it off in **Preferences** › **Master volume** › **Volume pop-up**.

## Showing volumes in dB

Levels show in percent by default. Turn on **Preferences** › **Master volume** › **Show volumes in dB** to see decibels on nodes, in the mixer, in the tray and in the pop-up.

- 100% is 0 dB, and silence is −∞ dB.
- A plugin with a different [100% value](#what-100-is) shows its real level, so 100% on a plugin capped at −12 dB reads −12.0 dB.
- Plugin volumes on the **range** scale aren't a gain, so they stay in percent.
- HW bars show the device's own dB.

## Volume steps

One scroll notch, key press or tray step changes the volume by one step. Set it in **Preferences** › **Master volume**:

| Setting | Default | Range | Used |
|---------|---------|-------|------|
| **Volume step (%)** | 5 | 1–25 | While volumes show in percent, and always for HW bars and range-scale plugin volumes |
| **Volume step (dB)** | 2 | 1–12 | While volumes show in dB |

dB steps snap to whole steps: with 2 dB steps, a volume at −6.7 dB goes to −6 dB, then −4, −2 and 0. Stepping down below −60 dB goes silent, and stepping up from silence starts at about −60 dB.

## Scroll direction in the tray

Tray hosts don't agree on which way is up. ZestBay treats a positive scroll as up on Plasma and LXQt, and the other way round everywhere else (for example Waybar on Hyprland). If scrolling on the tray icons feels backwards, turn on **Preferences** › **Master volume** › **Reverse tray scroll**. This only affects the tray icons, not the sliders in the window.

## Remember hardware volume

Some devices, wireless headset dongles in particular, come back at a low hardware volume every time they reconnect. Turn on **Preferences** › **Master volume** › **Remember hardware volume** and ZestBay puts each device's hardware volume (the HW bar) back to the level it last had.

- It happens when the device reconnects and when ZestBay starts.
- Turning it on starts from the levels your devices have right now. Changes after that, in ZestBay or in any other program, are remembered.
- A device that comes back already at the right level is sent it again anyway, because some play quietly while they report full volume. If the device doesn't take the level, ZestBay tries a few more times over the next few seconds.
- If you move the HW bar yourself right after the device appears, your level wins.
- The levels are kept in `hw_volume.json` in the main configuration folder, so they apply in every session.

## zbctl and OSC

Everything above can be scripted. A few examples:

```
zbctl volume "Media Sink" 40%        # also 0.4, +5%, -5%, +2dB, -2dB, =-6dB or 0dB
zbctl mute "Media Sink"              # toggle; or on / off
zbctl master -2dB
zbctl master --mute on
```

On a plugin with a [100% value](#what-100-is), absolute dB values are its real level: `=-18dB` on a plugin capped at −12 dB sets it to −18 dB.

See [zbctl](zbctl) for every command and [OSC Remote Control](OSC-Remote-Control) for the OSC messages.

## Where it's saved

| File | Where | What |
|------|-------|------|
| `volume.json` | The session | Plugin volume parameters, their scale, 100% and mute settings, the master node, the tray icons and their looks |
| `hw_volume.json` | The main configuration folder | Remembered hardware volumes |
| `preferences.json` | The main configuration folder | The **Master volume** preferences and hidden HW bars |

See [Configuration Files](Configuration-Files).
