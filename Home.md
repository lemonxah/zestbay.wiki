<p align="center">
  <img src="https://raw.githubusercontent.com/lemonxah/zestbay/main/images/logo/zestbay-logo.svg" alt="ZestBay" width="360">
</p>

ZestBay is a PipeWire patchbay for Linux with plugin hosting built in. You see every audio and MIDI node on your system as a card, wire them together by dragging, drop LV2, LADSPA, VST2, VST3 and CLAP effects into any connection, and let patchbay rules put your routing back every time a device or app shows up.

This wiki is the full manual. The [README](https://github.com/lemonxah/zestbay#readme) only has the short version.

<p align="center">
  <img src="https://raw.githubusercontent.com/lemonxah/zestbay/main/docs/screenshots/main-dark.png" alt="ZestBay patchbay" width="100%">
</p>

## Start here

- [Installation](Installation): Ubuntu PPA, Debian, Arch, Fedora, AppImage and more
- [Getting Started](Getting-Started): your first hour with ZestBay, step by step
- [Troubleshooting](Troubleshooting): when something doesn't work

## The patchbay

| Page | What it covers |
|------|----------------|
| [Graph View](Graph-View) | The canvas: moving around, connecting, selecting, layout, densities and wire styles |
| [Patchbay Rules](Patchbay-Rules) | Rules that restore your routing, block rules, Exclusive mode, the default node, backups |
| [Subgraphs and Virtual Devices](Subgraphs-and-Virtual-Devices) | Group plugin chains, offer them to apps as a microphone or speaker, make virtual sinks and sources |
| [Level Meters](Level-Meters) | Built-in meters on any wire or port |
| [Renaming Nodes and Ports](Renaming-Nodes-and-Ports) | Your own names for plugins and their ports |
| [Volume Control](Volume-Control) | The mixer, master volume, tray volume icons, volume keys, hardware volume |

## Plugins

| Page | What it covers |
|------|----------------|
| [Plugin Hosting](Plugin-Hosting) | Adding plugins, their buttons and windows, native UIs, crash protection, CPU load, latency |
| [Installing Plugins](Installing-Plugins) | Zestins, plugin folders, scanning, LADSPA and VST2 notes, yabridge |
| [Plugin Presets](Plugin-Presets) | Save a plugin's settings once and reuse them on every instance |
| [Plugin Tempo](Plugin-Tempo) | One shared tempo for tempo-synced plugins |
| [MIDI and Keyboard Control](MIDI-and-Keyboard-Control) | MIDI learn and global keys for plugin parameters |

## Setups and control

| Page | What it covers |
|------|----------------|
| [Sessions](Sessions) | Several complete setups, switching live, RaySession, NSM and Agordejo |
| [OSC Remote Control](OSC-Remote-Control) | Control plugins and volumes from TouchOSC, scripts or a stage controller |
| [zbctl](zbctl) | The command-line tool for scripts, key bindings and status bars |
| [Extensions](Extensions) | Programs that add tray and node menu items and react to changes |
| [System Tray](System-Tray) | Running in the background, the tray menu |
| [Themes](Themes) | Built-in palettes and your own CSS themes, pywal and matugen |
| [Keyboard Shortcuts](Keyboard-Shortcuts) | Every shortcut on the canvas |
| [Preferences](Preferences) | Every setting, what it does and its default |
| [Configuration Files](Configuration-Files) | What is saved where |

## More

- [Screenshots](Screenshots)
- [How ZestBay compares](Comparison) with qpwgraph, Carla and Helvum
- [Building from Source](Building-from-Source), including the test suites
- [Architecture](Architecture)
- [License, name and logo](Name-and-Logo)

Found a bug or want a feature? Open an [issue](https://github.com/lemonxah/zestbay/issues), or use **Report an issue** and **Request a feature** in **About ZestBay**. Project page: [zestworx.com/zestbay](https://zestworx.com/zestbay).
