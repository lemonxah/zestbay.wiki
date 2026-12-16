ZestBay puts an icon in your system tray. From there you can show and hide the window, change the master volume, open plugin windows and switch the patchbay rules on and off. You can also give nodes their own volume icons, and keep ZestBay running in the background with no window open.

## The ZestBay icon

| On the icon | What happens |
|-------------|--------------|
| Click | Show or hide the ZestBay window |
| Scroll | Change the [master volume](Volume-Control#master-volume), one step per notch |
| Middle-click | Mute or unmute the master volume |
| Hover | Shows the master volume's node and level, when there is one |
| Right-click | The tray menu |

Scrolling and muting show the [volume pop-up](Volume-Control#the-volume-pop-up). If scrolling feels backwards, turn on **Preferences** › **Master volume** › **Reverse tray scroll** (see [scroll direction](Volume-Control#scroll-direction-in-the-tray)).

## The tray menu

| Item | What it does |
|------|--------------|
| **Show ZestBay** / **Hide ZestBay** | Shows or hides the window |
| **Plugin UIs** › | Every running plugin by name. Pick one to open its own window. Plugins without a UI are greyed out and marked **(no UI)**. |
| **Master:** name and level | Shows the master volume. Only there when a master volume node exists. |
| **Mute master volume** | Mutes or unmutes the master volume |
| **Add plugin…** | Opens the window and the plugin browser, to add a plugin in the middle of the view |
| **Patchbay rules…** | Opens the window and the [rules](Patchbay-Rules) editor |
| **Rules enabled** | Switches the patchbay rules on or off |
| **Exclusive mode** | Switches [Exclusive mode](Patchbay-Rules) on or off. Greyed out while the rules are off. |
| Extension menus | One submenu for each running [extension](Extensions) that adds tray items, named after the extension, or its items straight in the menu. Only there when an extension adds some. |
| **Preferences…** | Opens the window and [Preferences](Preferences) |
| **Quit** | Quits ZestBay |

## Volume icons

Any node with a volume can have an icon of its own in the tray, next to the ZestBay icon. Scroll it to change that node's volume, and click or middle-click it to mute. Right-click a node › **Volume icon in tray** to add one. Each icon can have its own style, colour and letter so you can tell them apart. See [Volume icons in the tray](Volume-Control#volume-icons-in-the-tray).

## Run ZestBay in the background

Two settings in **Preferences** › **General** let ZestBay live in the tray:

| Setting | Default | What it does |
|---------|---------|--------------|
| **Start minimized to tray** | Off | ZestBay starts with the window hidden. Click the tray icon to show it. |
| **Close to tray** | Off | The window's close button hides the window instead of quitting. Quit from the tray menu. |

Turn both on to run ZestBay like a background service: it starts out of sight, keeps your plugins, rules and volumes working, and the close button never quits it by accident.

## Command-line options

These change the tray behaviour for one run, without touching your preferences:

| Option | What it does |
|--------|--------------|
| `--hidden` (or `--daemon`) | Start with the window hidden, whatever **Start minimized to tray** says |
| `--show` | Start with the window showing, whatever **Start minimized to tray** says |
| `--no-tray` | Run without any tray icon. The window always shows, **Start minimized to tray** and **Close to tray** do nothing, and closing the window quits. Volume icons and the **Tray** switches are hidden too. |

`--hidden` can't be combined with `--show` or `--no-tray`.

For example, to start ZestBay with your desktop session and keep it out of the way:

```
zestbay --hidden
```

## When ZestBay is already running

Only one ZestBay runs at a time. Running `zestbay` again doesn't start a second one: it shows the window of the one that is running and exits. `zestbay --hidden` leaves the window as it is.

You can also control the window from a terminal or a key binding with [zbctl](zbctl):

| Command | What it does |
|---------|--------------|
| `zbctl show` | Show the window |
| `zbctl hide` | Hide the window |
| `zbctl toggle` | Show or hide the window |
| `zbctl quit` | Quit ZestBay |
| `zbctl restart` | Restart ZestBay with the same session, options and window state |

## Under a session manager

When a session manager such as RaySession or NSM runs ZestBay, the session manager decides whether the window shows. Show or hide it from ZestBay's entry there, or from the tray icon. The window's close button always hides it instead of quitting, whatever **Close to tray** says. See [Sessions](Sessions#session-managers-raysession-nsm-agordejo).

## Desktop notes

ZestBay's tray icons use the StatusNotifierItem standard. Your panel needs a tray that supports it.

### If no tray icon shows up

If ZestBay starts before your bar or panel, the icon appears as soon as the panel's tray comes up. You don't need to restart ZestBay or start it after the panel.

- Check that your bar has a tray that supports StatusNotifierItem (on Waybar, the `tray` module).
- With **Start minimized to tray** or **Close to tray** on and no tray icon, the window can end up hidden with nothing to click. Run `zbctl show` or `zestbay` to get it back.
- If your desktop has no tray at all, start ZestBay with `--no-tray` and use `zbctl` to show and hide it.

### Hyprland with Waybar

Waybar shows the icons when its `tray` module is in your bar. The order of your `exec-once` lines doesn't matter: if ZestBay starts first, its icons appear once Waybar is up.

On Hyprland, ZestBay treats scrolling the other way round from Plasma. If it feels backwards in your bar, turn on **Reverse tray scroll**. The [volume pop-up](Volume-Control#the-volume-pop-up) is a notification here, so it needs a notification daemon running.

To bind keys for the master volume, see [Global volume keys](Volume-Control#global-volume-keys).

### KDE Plasma

The icons show in Plasma's system tray. The volume pop-up uses Plasma's own volume display. Plasma uses the volume keys for its own volume, so if you want them to drive ZestBay's master volume, assign them to ZestBay in System Settings › Shortcuts (see [Global volume keys](Volume-Control#global-volume-keys)).
