ZestBay sees every LV2, LADSPA, VST2, VST3 and CLAP plugin installed in the usual places, and you can point it at your own folders too. This page covers ZestBay's own plugins, where to put plugins, how scanning works, and what each format can and can't do. Adding a plugin to your setup is on [Plugin Hosting](Plugin-Hosting#adding-a-plugin).

## Zestins: ZestBay's own LV2 plugins

Zestins are small, dependency-free LV2 plugins that come with ZestBay and also work in any other LV2 host. Each has an X11 UI.

| Plugin | What it does |
|---|---|
| Utility | Gain, balance, mute, polarity flip, mono sum |
| Meter | Peak and RMS meters (audio passes through) |
| EQ | Low cut, low shelf, mid peak, high shelf |
| Gate | Noise gate with attack, hold, release, range |
| Compressor | Stereo-linked, soft knee, gain reduction meter |
| Delay | Stereo echo up to 2 s, tone, ping-pong |
| Reverb | Stereo room reverb with size, damping, width, freeze |
| Push to Talk | Silent until **Talk** is held (or live until it is held), with a short fade and tail |
| Tone Generator | Sine, square, saw, white and pink noise |
| Synth | 16-voice synth with ADSR, sustain pedal, pitch bend |
| MIDI Switch | All MIDI to one of four outputs |
| MIDI Utility | Channel filter/remap, transpose, velocity |

They are a separate package, `zestins`, so install it alongside ZestBay (see [Installation](Installation)), or build them from the repository:

```sh
make -C zestins            # build/zestins.lv2
make -C zestins install    # into ~/.lv2; ZestBay finds them on its next plugin scan
```

Details and the list of plugin URIs are in [`zestins/README.md`](https://github.com/lemonxah/zestbay/blob/main/zestins/README.md). The [level meters](Level-Meters) are different: they are built into ZestBay itself and need no package.

## Where to put plugins

- **Plugins from your distro** (for example `pacman -S lsp-plugins x42-plugins`) go to the system folders and are found automatically.
- **Paid or custom plugins** (Pianoteq, commercial VST3s, your own builds): put the plugin in the folder for your user below, or install it system-wide with the vendor's installer.

| Format | Your plugins | System-wide |
|---|---|---|
| LV2 | `~/.lv2/` | `/usr/local/lib/lv2/`, `/usr/lib/lv2/`, `/usr/local/lib64/lv2/`, `/usr/lib64/lv2/` |
| LADSPA | `~/.ladspa/` | `/usr/lib/ladspa/`, `/usr/local/lib/ladspa/`, `/usr/lib64/ladspa/`, `/usr/local/lib64/ladspa/` |
| VST2 | `~/.vst/`, `~/.vst2/` | `/usr/lib/vst/`, `/usr/local/lib/vst/`, `/usr/lib64/vst/`, `/usr/local/lib64/vst/`, and the same four with `vst2` |
| VST3 | `~/.vst3/` | `/usr/lib/vst3/`, `/usr/local/lib/vst3/`, `/usr/lib64/vst3/`, `/usr/local/lib64/vst3/` |
| CLAP | `~/.clap/` | `/usr/lib/clap/`, `/usr/local/lib/clap/`, `/usr/lib64/clap/`, `/usr/local/lib64/clap/` |

Subfolders are searched too, so a vendor folder inside `~/.vst3/` is fine.

What ZestBay looks for in those folders:

| Format | Looks for |
|---|---|
| LV2 | `.lv2` bundles, read from their descriptions without loading the plugin's code |
| LADSPA | `.so` libraries |
| VST2 | `.so` libraries |
| VST3 | `.vst3` bundle folders with a Linux build inside |
| CLAP | `.clap` files or bundles |

### Your own folders

To keep plugins somewhere else (for example one folder of plugins per DAW):

1. Open **Preferences › Plugin folders**.
2. Find the format, for example **CLAP**.
3. Type a folder in the field (for example `~/plugins/clap`) and press **Add**, or press **Browse…** to pick one.

The plugin list is rescanned right away. Your folders are kept in `preferences.json`. A folder that no longer exists is marked **missing**; remove it with its bin button.

Each format also has a switch, **Also search the standard *format* locations**. Switch it off to search only the folders you list. The standard folders are shown under the switch while it is on.

### Command line and environment variables

For one run, add folders from the command line instead. They are not saved:

```sh
zestbay --clap-path ~/audio/bitwig/clap --vst3-path ~/audio/reaper/vst3:/opt/vst3
zestbay --lv2-path ~/my-lv2 --no-standard-plugin-paths   # only this folder
zestbay --list-plugin-paths                              # show what is searched, then exit
```

The options are `--lv2-path`, `--clap-path`, `--vst3-path`, `--vst2-path` (or `--vst-path`) and `--ladspa-path`. Each takes one folder or several separated by colons. `--no-standard-plugin-paths` skips the standard folders of every format for this run.

The usual environment variables also work, colon-separated: `LV2_PATH`, `LADSPA_PATH`, `VST_PATH` (VST2), `VST3_PATH` and `CLAP_PATH`.

Folders are searched in this order: command line, your folders from Preferences, the environment variable, then the standard folders. A folder listed twice is searched once.

`LV2_PATH` is the exception: it *replaces* the standard LV2 folders, so include the defaults you still want:

```sh
LV2_PATH="$HOME/.lv2:/usr/lib/lv2:/opt/my-plugins/lv2" zestbay
```

**Preferences › Plugin folders** tells you when `$LV2_PATH` is set, and lists the folders that came from an environment variable or from the command line.

## Scanning

ZestBay scans for plugins when it starts. Plugins you saved in your session don't wait for the scan:

- Saved plugins start directly from their stored descriptions and library paths. LV2 plugins use their saved URIs.
- Older configs and missing paths fall back to the scan, and get updated paths automatically for the next launch.
- The scan runs in the background. The status bar shows **Discovering plugins… 40%** while it runs, and **Add plugin** shows *Discovering plugins…* if its list is still empty.

How the scan protects ZestBay:

- CLAP, VST3, VST2 and LADSPA libraries are each loaded in a separate scan process, up to four at a time.
- A library that crashes or takes longer than 10 seconds is left out and noted in the log. The rest of the scan carries on.
- Like every plugin, each one you add then runs in its own `zestbay-plugin-host` process. See [Crash protection](Plugin-Hosting#crash-protection).

### After installing a plugin

You don't need to restart ZestBay:

1. Open **Add plugin**.
2. Press **Rescan**.
3. Search for the new plugin.

Opening **Add plugin** also starts a rescan by itself when the last scan is more than 10 minutes old, and `zbctl plugins rescan` rescans from a terminal. Running plugins are not touched by a rescan.

### A plugin doesn't show up

- Check that it is in one of the searched folders: `zestbay --list-plugin-paths` prints them.
- Press **Rescan** in **Add plugin**.
- Run `zbctl plugins search name` (see [zbctl](zbctl)). A plugin marked `(unsupported)` was found but can't run in ZestBay, so it is left out of **Add plugin**. See [Plugins you won't see](Plugin-Hosting#plugins-you-wont-see).
- Check the log for a scan that failed or took too long.

More in [Troubleshooting](Troubleshooting).

## Format notes

### LV2

LV2 plugins get the most complete support: plugin state (including files the plugin keeps), worker threads, MIDI and native GTK3, X11 and external UIs. A plugin that requires a host feature ZestBay doesn't provide is left out of **Add plugin**. The full list of host features is on [Plugin Hosting](Plugin-Hosting#supported-lv2-extensions).

### LADSPA compatibility

LADSPA `.so` libraries are scanned in isolated subprocesses. Every plugin in a library is listed; many classic effects, such as SWH, TAP and CAPS, exist only as LADSPA.

- Supported: audio and control ports, port ranges (including sample-rate scaled, logarithmic, integer and toggled controls), bypass and MIDI CC learn. Control output ports are read back.
- LADSPA has no UI, MIDI or state API, so a plugin's settings are saved as parameter values and its controls appear in ZestBay's own [parameters window](Plugin-Hosting#parameters-window).
- When an LV2 build of the same plugin with a window is installed, the LADSPA plugin shows **UI in LV2 version** in **Add plugin**.
- A LADSPA plugin without any audio ports is left out of **Add plugin**.

### CLAP

CLAP plugins get parameters, saved state, audio and note ports (MIDI in and out), latency reporting and their own window with resizing and timer support.

### VST3

VST3 plugins get parameters, saved state, MIDI in and out, latency reporting and their own window with resizing. ZestBay loads the Linux build from inside the `.vst3` bundle.

### VST2 compatibility

Native Linux VST2 `.so` plugins are scanned in isolated subprocesses.

- Supported: audio effects and instruments, normalised parameters, MIDI input and MIDI learn, bypass, native X11 editors, shell plugins, and saved state (plugin chunks, or program and parameter values as a fallback).
- Audio processing supports both VST 2.4 replacing callbacks and older accumulating callbacks.
- VST2 plugins follow the shared [plugin tempo](Plugin-Tempo) through their time info, like every other format.
- VST2 receives short MIDI messages only. MIDI output from the plugin, SysEx and offline processing are not implemented.
- A library without an audio processing function is left out of **Add plugin**.

The backend declares the required C ABI locally and does not bundle Steinberg SDK headers. This implementation detail does not resolve SDK licensing or trademark obligations for distributors; see the [Steinberg VST2 licensing FAQ](https://steinbergmedia.github.io/vst3_dev_portal/pages/FAQ/Licensing.html#specific-vst-2).

### Windows VST2 plugins (yabridge)

Windows VST2 plugins need Wine and [yabridge](https://github.com/robbert-vdh/yabridge):

1. Add the Windows plugin folder to yabridge: `yabridgectl add "/path/to/your/Windows/VST2 folder"`.
2. Run `yabridgectl sync`.
3. Press **Rescan** in **Add plugin**, or restart ZestBay.

ZestBay's VST2 scan finds the Linux wrappers yabridge makes in `~/.vst/yabridge`. Loading Windows DLLs directly, or plugins built for a different CPU architecture, is not supported. How well a plugin works through yabridge depends on the plugin and the Wine version.
