Something not working the way you expect? Find the symptom below. Each entry says what you see, why it happens and what to do. If nothing here helps, [collect a log](#collect-a-log) and [report the issue](#report-an-issue).

ZestBay runs from the distro packages, the AppImage or a source build (see [Installation](Installation)). Flatpak is not supported and never will be.

## Plugins

### A plugin is not in Add plugin

**You see:** a plugin you installed is missing from **Add plugin**, or the list says **No plugins found**.

Work through these in order:

1. **The scan is still running.** The status bar shows **Discovering plugins…** with a percentage, and the list says **Discovering plugins…**. Wait for it to finish.
2. **You installed it while ZestBay was running.** Press **Rescan** in **Add plugin**. Opening **Add plugin** also rescans by itself when the last scan is more than 10 minutes old. Running plugins are not touched.
3. **A filter is on.** Check the format tabs (**All**, **LV2**, **VST2**, ...) and the category button. Set them to **All** and **All categories**.
4. **It is in a folder ZestBay doesn't search.** Run:

   ```sh
   zestbay --list-plugin-paths
   ```

   It prints every folder searched for each format, and marks folders that don't exist with `(missing)`. Subfolders are searched too. If your plugin's folder isn't listed, add it in **Preferences › Plugin folders**, or for one run with `--lv2-path`, `--vst3-path`, `--clap-path`, `--vst2-path` or `--ladspa-path`. Note that `LV2_PATH` *replaces* the standard LV2 folders, so include the ones you still want. Details in [Installing Plugins](Installing-Plugins#where-to-put-plugins).
5. **ZestBay can't run it.** Plugins ZestBay can't load are left out of **Add plugin**: an LV2 plugin that needs a host feature ZestBay doesn't provide, a LADSPA plugin with no audio ports, or a VST2 plugin with no audio processing. Check with:

   ```sh
   zbctl plugins search "plugin name"
   ```

   It lists every plugin found, and adds `(unsupported)` to the ones ZestBay can't use.
6. **It is a Windows plugin.** ZestBay doesn't load Windows `.dll` files or plugins built for another CPU architecture. See [Windows VST plugins](#windows-vst-plugins-through-yabridge).
7. **Its scan failed.** VST2, VST3, CLAP and LADSPA libraries are scanned in separate processes, so one that crashes while being scanned is simply left out. [Run with a log](#collect-a-log) and look for a line with `scan of`, the plugin's path and `failed`.

### Windows VST plugins through yabridge

ZestBay doesn't load Windows plugins itself. Use [yabridge](https://github.com/robbert-vdh/yabridge) with Wine:

1. Add your Windows plugin folder with `yabridgectl add "<folder>"`.
2. Run `yabridgectl sync`. It puts Linux wrappers in a `yabridge` folder inside `~/.vst` and `~/.vst3`.
3. In ZestBay, press **Rescan** in **Add plugin**, or restart it.

ZestBay searches subfolders of `~/.vst` and `~/.vst3`, so the wrappers show up as normal VST2 and VST3 plugins. How well each plugin works depends on yabridge and your Wine version.

### A plugin's UI doesn't open

Click **UI** on the plugin card, or right-click it and choose **Open UI…**. If a window is already open, it is brought to the front.

**The UI button is grey.** The plugin has no UI of its own. LADSPA plugins never have one. Use **Params** instead. In **Add plugin**, such plugins show **no UI**. When the LV2 version of the same plugin has one, the badge says so (**UI in LV2 version**), so add that one instead.

**An error says "This plugin UI needs GTK3: GTK3 is not installed".** The plugin's UI is a GTK3 UI and GTK3 is missing. Install your distro's GTK3 package (`gtk3` on Arch and Fedora, `libgtk-3-0` on Debian and Ubuntu) then restart ZestBay (`zbctl restart`) and click **UI** again. Only that plugin's UI is affected; the plugin itself keeps running.

**An error says "No supported UI found for plugin".** ZestBay opens LV2 UIs made with GTK3, X11 or as an external window. It doesn't open Qt5, GTK2 or GTK4 LV2 UIs. Use **Params**, or another format of the same plugin if it has one.

**An error says "Cannot connect to the X11 display" or "GTK3 cannot connect to the display".** Plugin UIs are X11 windows. On a Wayland desktop they open through XWayland, so XWayland must be installed and running.

LV2 UIs that don't need direct access to the plugin run in their own process, so if one of them crashes, ZestBay keeps running.

### A plugin keeps crashing

Every plugin runs in its own process. When one crashes, the rest of your setup keeps running.

**You see:** a message such as *"Zestins Reverb crashed (...) — restarting it"*. ZestBay restarts the plugin by itself.

**If it crashes twice within 30 seconds,** ZestBay stops restarting it and shows a dialog:

- **Restart** tries again.
- **Keep off** leaves it off, also after you restart ZestBay. Start it again later from **Manage plugins…** (in the menu ☰) with **Start**.

What happens to the sound going into that plugin is up to you, under **Preferences › General › When a plugin keeps crashing**:

| Choice | What happens |
|---|---|
| **Stay silent** (default) | The sound stays muted until the plugin runs again. |
| **Bypass** | The plugin is started once more with its processing off, so sound passes through it unchanged. The dialog then offers **Run again** and **Leave bypassed**. **Manage plugins** shows it as *crash bypass*. |
| **Direct** | The plugin stays stopped, and whatever fed it is connected straight to where its output went, following your patchbay rules. |

Bypass and Direct let unprocessed sound through. Keep **Stay silent** when a limiter, gate, noise suppressor or gain plugin is what protects your ears or your stream.

**ZestBay won't start properly with your saved plugins.** Start it once without them:

```sh
zestbay --safe-mode
```

Your saved plugins are not loaded and not touched: they stay in the session's `plugins.json`. Start ZestBay normally to get them back.

### Crackles or dropouts with a plugin

Open **CPU usage…** from the menu (☰), or click **CPU** in the status bar. It shows each plugin's load. A plugin that took longer than one audio cycle gets an **over budget** line with how often that happened. That plugin is the one to remove, replace or give a larger buffer.

### Plugins in parallel sound out of time

**You see:** sound split through two routes and mixed again sounds smeared, hollow or doubled.

Some plugins delay the sound a little. ZestBay holds back the quicker route so both arrive together. Check that **Preferences › Advanced › Keep parallel plugins in time** is on.

ZestBay can only hold back sound that passes through a plugin. If one of the routes is a plain wire, nothing on it can be delayed. Run:

```sh
zbctl status
```

A **Timing** line such as `sound reaches LSP Mixer up to 3.2 ms apart` names the place where routes still arrive at different times. Put a plugin that leaves the sound alone on the plain route, for example **Zestins Utility** at its defaults, and ZestBay can then delay it. The **CPU usage** window and `zbctl plugin show NAME` show each plugin's latency and how long it is held back.

## Audio

### A USB device plays slow and deep

**You see:** a USB interface in the **Pro Audio** profile plays too slow and too low in pitch, often when another device drives the clock.

Some USB devices can't keep up when PipeWire's buffer is too large for them. ZestBay spots this and limits PipeWire's maximum buffer (`clock.max-quantum`) while the device is at risk. You get a notification, **Audio buffer limited**, and a message on the canvas. The limit applies to all audio. Your old value returns about ten seconds after the risk is gone.

- Check that **Preferences › Advanced › Stop devices playing slow and deep** is on.
- If you change the maximum yourself while it is limited, ZestBay leaves your value alone.
- This protection only works while ZestBay runs. Without it, set the limit yourself, for example `pw-metadata -n settings 0 clock.max-quantum 1024`.

### PipeWire is stuck

**You see:** no sound at all, devices missing from the graph, or apps that can't open their audio.

1. Open the menu (☰) and choose **Restart PipeWire…**.
2. Press **Restart**.

This restarts PipeWire, PipeWire-Pulse and WirePlumber with `systemctl --user`. All audio stops for a few seconds, and some apps may need to reconnect or be restarted. ZestBay reconnects and restores its plugins and links by itself. If the restart fails, an error shows what `systemctl` said.

### A device or app is missing from the graph

- You may have hidden it. Right-click empty canvas and choose **Unhide all**.
- **Preferences › Advanced › Hide unnamed nodes** (on by default) leaves out nodes with no name of their own, such as pavucontrol's level-meter streams.
- Use **Search nodes and ports** (Ctrl+F) and press **Home** to fit the view. A card may be off-screen.

## Links and rules

Most surprises with links come from the [patchbay rules](Patchbay-Rules). The status bar shows their state: **Rules active**, **Rules active · non-exclusive** or **Rules off**.

### Links disappear right after you make them

**You see:** you connect an app in another tool (its own output setting, pavucontrol, your desktop's sound settings, another patchbay) and ZestBay removes the link again.

This is **Exclusive mode**, on by default. A source with rules is kept to exactly the connections its rules allow. An app stream without rules is kept on the [default node](Patchbay-Rules) when one is set.

Fix it one of these ways:

- **Make the connection in ZestBay.** A rule is learned, and the link stays.
- **Turn Exclusive mode off:** menu (☰) › **Exclusive mode**. Rules then only add links and never remove any.
- **Change the rule:** open **Rules**, find the source and turn off its switch to disable the rule, or press its bin button (**Delete rule**).

If you turned off **Preferences › General › Auto-learn patchbay rules**, links you make by hand in ZestBay are not learned either, so in Exclusive mode they are removed too for a source that already has rules. Turn learning back on, or add the rule with **Add rule** in the rules window.

When ZestBay and another tool keep fighting over the same link, ZestBay stops removing it after the third time in 30 seconds. The log then says the link `keeps being re-created`.

### Links come back after you remove them

**You see:** you disconnect something in another tool and it reconnects a moment later.

A rule still asks for that connection. Disconnect it in ZestBay instead: that removes the port pair from its rule. Or disable or delete the rule in **Rules**.

### A connection won't stay at all

**You see:** you drag a wire and nothing happens, or a link never appears.

Look for a red dashed line with a ⊘ between the two nodes. That is a block rule: a blocked source never reaches the target, not by rules, the default node or by hand. Right-click the red line and choose **Remove block**, or click it and press **Delete**. Block rules are also listed as **Blocked** in the rules window.

### Start once without rules

To see your graph without any rules acting on it, for one run only:

```sh
zestbay --no-rules
```

Or untick **Enable rules** in the menu (☰). **Apply rules now** in the same menu applies them again straight away.

If your rule set went wrong, the rules window has **Backups…** to restore an earlier set.

## The desktop

### The tray icon is missing

ZestBay's tray icon is a StatusNotifierItem, the kind KDE Plasma and Waybar's `tray` module show. Your panel needs a tray that supports it. Stock GNOME shows none without an AppIndicator extension.

- **ZestBay started before your panel.** If no tray is there when ZestBay starts, it runs without the icon. This happens when both are started at login and ZestBay wins the race. Start ZestBay after the panel (on Hyprland, put it after Waybar in `exec-once`), or run `zbctl restart` once the panel is up.
- **It was started with `--no-tray`.** Then there is no icon, and closing the window quits.

Without a tray icon you can still reach a hidden window: run `zestbay` again or `zbctl show`. See [System Tray](System-Tray).

### Global shortcuts don't work

This covers the master volume keys (**Preferences › Master volume › Global volume shortcuts**) and the **KEY** bindings in a plugin's parameter window. ZestBay asks your desktop for them through the XDG GlobalShortcuts portal.

1. Look at the line under **Global volume shortcuts** in Preferences. **Registered with the desktop.** means the desktop accepted them. **Not available:** followed by a reason means the desktop portal has no global shortcuts support, or isn't running.
2. **The desktop already uses the key.** Plasma uses the volume keys for its own volume. Assign them to ZestBay in System Settings › Shortcuts.
3. **Hyprland** needs `xdg-desktop-portal-hyprland`, and you bind the keys yourself in `hyprland.conf`. `hyprctl globalshortcuts` lists what ZestBay registered. For the master volume:

   ```
   bindl = , XF86AudioRaiseVolume, global, zestbay:master-volume-up
   bindl = , XF86AudioLowerVolume, global, zestbay:master-volume-down
   bindl = , XF86AudioMute, global, zestbay:master-volume-mute
   ```

   For a **KEY** binding, the parameter window shows the exact line under **Add this to your Hyprland config:**.
4. **No portal at all.** Bind your keys to `zbctl` in your desktop's own shortcut settings instead: `zbctl master +5%`, `zbctl master -5%` and `zbctl master --mute` for the volume, and [`zbctl param`](zbctl) for plugin parameters.

More in [Volume Control](Volume-Control) and [MIDI and Keyboard Control](MIDI-and-Keyboard-Control).

## Starting ZestBay

### "ZestBay is already running"

Only one ZestBay runs at a time. Starting it again shows the running window instead and prints:

```
ZestBay is already running; showed its window. Use zbctl to control it.
```

- `zestbay --session NAME` switches the running ZestBay to that session.
- `--session-path` only works at startup. Quit first with `zbctl quit`, or **Quit** in the menu.
- `zbctl restart` restarts it with the same session, options and window state.
- A ZestBay started with its own `--config-dir` is separate and can run alongside.

If you can't see the window, it may be hidden in the tray: `zbctl show` brings it back.

### A config file is reported corrupt

**You see:** an **Error** dialog such as *"rules.json could not be read (...). A copy was saved as .../rules.json.corrupt-&lt;date&gt;."*

ZestBay couldn't read that file. It made a copy with `.corrupt-<date>` added to the name, next to the original, and carries on without that file's contents. Your other settings are not affected.

1. Quit ZestBay.
2. Open the `.corrupt-<date>` copy in a text editor. It is JSON; often only the end is cut off.
3. Fix it and save it under the original name, or delete the original to start that part fresh.
4. Start ZestBay again.

For rules, **Backups…** in the rules window may have a recent copy.

If the dialog says the file *could not be backed up* and *will not be overwritten this session*, ZestBay couldn't even copy it. Check the free disk space and the permissions of `~/.config/zestbay/`. See [Configuration Files](Configuration-Files) for what each file holds.

## Collect a log

ZestBay writes its log to the terminal it was started from. To capture one:

1. Quit the running ZestBay (**Quit** in the menu, or `zbctl quit`). Otherwise the new one just shows the old window.
2. Start it from a terminal with more detail and save the output:

   ```sh
   zestbay -v 2>&1 | tee ~/zestbay.log
   ```

3. Do whatever causes the problem, then quit.

How much is logged:

| Option | Level |
|---|---|
| (none) | `info` |
| `-v` | `debug` |
| `-vv` | `trace` (a lot) |
| `-q`, `-qq`, `-qqq` | `warn`, `error`, off |
| `--log-level LEVEL` | `off`, `error`, `warn`, `info`, `debug` or `trace` |

`--log-level` also takes `RUST_LOG`-style filters, such as `--log-level zestbay=debug`. Without any of these options, ZestBay reads the `RUST_LOG` environment variable. The level is passed on to the plugin processes too, so their messages end up in the same log.

## Report an issue

1. In ZestBay, open the menu (☰) › **About ZestBay**.
2. Click **Report an issue**. It opens a new GitHub issue with your ZestBay version filled in.
3. Describe what you did, what you expected and what happened. Attach the log.

**Browse open issues** in the same window shows what others have reported, or go to <https://github.com/lemonxah/zestbay/issues> directly. Ideas go through **Request a feature**.
