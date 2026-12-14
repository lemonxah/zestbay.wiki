Tempo-synced plugins, such as delays, tremolos, LFO filters, gates and arpeggiators, need to know the tempo. ZestBay gives all of them one shared tempo, so a synced delay and a synced tremolo always agree. You set it once with the tempo button in the toolbar.

This is only a tempo for plugins. ZestBay is a patchbay: there is no play, stop, record, timeline or MIDI clock.

## The tempo button

The tempo button sits in the toolbar and shows the current tempo and time signature, for example **120 BPM · 4/4**. That is also the default.

Click it to open the **Plugin tempo** panel:

| Control | What it does |
|---|---|
| **−** / **+** | Lowers or raises the tempo by 1 BPM |
| BPM field | Type a tempo from 20 to 400, with one decimal if you like, and press **Enter**. **Up** and **Down** step it by 1 BPM |
| **Tap** | Click it on each beat to set the tempo by tapping |
| **2/4**, **3/4**, **4/4**, **5/4**, **6/8**, **7/8**, **12/8** | Picks the time signature. The current one is highlighted |
| **Follow the PipeWire graph tempo** | Uses a tempo another app has put on the PipeWire graph instead of your own. On by default. See [Following the PipeWire graph](#following-the-pipewire-graph) |

Changes apply to every plugin straight away. Click the button again, or anywhere outside the panel, to close it.

### Tap tempo

1. Open the tempo panel.
2. Click **Tap** on each beat, at least twice.

The tempo follows from the second tap. ZestBay averages your last five taps and rounds to a tenth of a BPM. Pause for more than two seconds and the next tap starts a new count.

## What plugins get

Every plugin format gets the shared tempo:

| Format | How |
|---|---|
| CLAP | Transport info: tempo, time signature, beat and bar position, playing |
| VST3 | Process context: tempo, time signature, beat and bar position, playing |
| VST2 | Time info: tempo, time signature, beat and bar position, playing |
| LV2 | A `time:Position` event for plugins that ask for it, and control ports marked as tempo, time signature, speed, bar, beat in bar or beat |
| LADSPA | Nothing. LADSPA has no notion of tempo |

How the position works:

- Plugins are always told the music is playing, so synced LFOs and arpeggiators run.
- The beat position is counted from the audio clock, so every plugin shares the same beat grid.
- Changing the tempo moves the beat position once.

## Following the PipeWire graph

Another app can put a tempo on the PipeWire graph. With **Follow the PipeWire graph tempo** on (the default), plugins use that tempo instead of yours:

- The tempo button shows the graph tempo and turns the accent colour.
- The panel says, for example, *Plugins follow 98 BPM, 4/4 from the graph.*
- Only the tempo and time signature are taken from the graph, not its position.
- Your own tempo is kept. It is used again as soon as the graph tempo goes away, or when you switch following off.

With following off, the panel tells you the graph tempo it is ignoring: *The graph has 98 BPM; plugins use the tempo above instead.* When no app sets a graph tempo, it reads *Only used when another app sets a tempo on the PipeWire graph.*

ZestBay reads the graph tempo while plugins are processing audio, so it only notices one while at least one plugin is running.

## Saving

The tempo, time signature and the follow switch are saved with the [session](Sessions), in `tempo.json` in the session folder. Each session can have its own tempo. See [Configuration Files](Configuration-Files).

## Remote control

The tempo can also be set from a terminal with [`zbctl tempo`](zbctl):

```sh
zbctl tempo                    # show the tempo, and the graph tempo if there is one
zbctl tempo 128                # set 128 BPM
zbctl tempo +2                 # 2 BPM faster
zbctl tempo -0.5               # half a BPM slower
zbctl tempo --signature 6/8    # change the time signature
zbctl tempo --follow off       # ignore the graph tempo (on, off, or toggle when left out)
zbctl tempo --tap              # one tap; run it on each beat
```

`--signature` takes 1 to 32 beats per bar and a beat unit of 1, 2, 4, 8, 16 or 32, so you can set signatures the panel doesn't offer, such as 9/8.

Over [OSC](OSC-Remote-Control), `/zestbay/tempo` with a number sets the BPM, and `/zestbay/tempo/tap` taps.
