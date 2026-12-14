## Dependencies

**Runtime:**
- PipeWire
- ALSA library (libasound)
- Qt6 (Base, Declarative)
- lilv, LV2
- libX11
- D-Bus
- GTK3 (optional, loaded only for LV2 plugin UIs built with GTK3)

**Build:**
- Rust (current stable toolchain, at least 1.88) and Cargo
- Clang (libclang) and a C/C++ compiler
- CMake
- pkg-config
- Development headers for the runtime libraries above. Qt must be Qt6: ZestBay does not build against Qt5

### Debian / Ubuntu

```sh
# Build dependencies
sudo apt install build-essential pkg-config cmake clang libclang-dev \
    libpipewire-0.3-dev libasound2-dev qt6-base-dev qt6-base-private-dev \
    qt6-declarative-dev qt6-declarative-private-dev liblilv-dev lv2-dev \
    libdbus-1-dev libx11-dev

# QML modules ZestBay loads when it runs
sudo apt install qml6-module-qtquick qml6-module-qtquick-controls qml6-module-qtquick-dialogs \
    qml6-module-qtquick-layouts qml6-module-qtquick-shapes \
    qml6-module-qtquick-templates qml6-module-qtquick-window \
    qml6-module-qtqml-models qml6-module-qtqml-workerscript
```

The `rustc` package on Debian 13 and Ubuntu 24.04 is older than ZestBay needs, so install Rust with [rustup](https://rustup.rs) there.

### Fedora

```sh
sudo dnf install rust cargo clang cmake pkgconf-pkg-config pipewire-devel \
    alsa-lib-devel qt6-qtbase-devel qt6-qtdeclarative-devel lilv-devel lv2-devel \
    libX11-devel dbus-devel
```

### Arch Linux

```sh
sudo pacman -S --needed base-devel rust clang cmake pipewire alsa-lib \
    qt6-base qt6-declarative lilv lv2 libx11 dbus
```

Leave out `rust` if you manage your toolchain with `rustup`.

## Build

```sh
cargo build --release
```

The binaries are at `target/release/zestbay`, `target/release/zestbay-plugin-host` and `target/release/zestbay-ui-bridge`.

If the build stops in `cxx-qt-lib` with missing `QtQml/...` or `QtQuickControls2/...` headers and `qt5` in the include paths, it picked up Qt5 because the Qt6 development packages are not installed. Install them (see above), then run `cargo clean` and build again.

## Tests

```sh
cargo test --workspace
```

The LADSPA tests compile a small plugin against the system `ladspa.h`, which is in `ladspa-sdk` (Debian/Ubuntu), `ladspa-devel` (Fedora) or `ladspa` (Arch Linux). It is only needed for the tests, not to build or run ZestBay.

The live tests start their own PipeWire, a real ZestBay and real plugin hosts in a throwaway folder, so they never touch the audio you are listening to:

```sh
just test-live       # every plugin format, crashes, stalled hosts, PipeWire restarts, MIDI, overload, gap-free audio
just soak 10         # ten minutes of random adds, removals, crashes, restarts, period and sample-rate changes
just soak 480 30     # the same overnight, with 15 to 30 plugins loaded at all times
just bench           # 48 and 96 kHz at 256, 128 and 64 frames with 5 to 30 plugins, in a chain and side by side
just bench-baseline  # keep the last bench as the one later runs are compared with
just test-plugins    # load every plugin installed on this machine, one after the other
just test-plugins reverb   # only the plugins whose name or URI contains that word
just preflight       # what a release must pass: cargo tests, QML tests, sanitizer tests, clippy, then the live tests
```

`just release` runs `just preflight` first and stops before it changes anything if a test fails or if there are uncommitted changes.

Audio is checked by two small test plugins. One plays a tone and a running sample count; the other listens and counts every gap, every lost, repeated or zeroed sample, every silent stretch and every cycle that arrived late. A test fails when those numbers move where they should not, so "no dropouts" is measured and not assumed.

- `just soak` monitors one tone path while it adds, removes, crashes, bypasses and reconnects other plugins, restarts PipeWire and ZestBay, sends a stream of MIDI controller changes, and switches the period and the sample rate. The second number is the most plugins it loads (8 by default); it keeps at least half that many loaded. Every 20 rounds it removes them, prints memory, open files and threads, and fails if they keep growing. It prints a `ZESTBAY_SOAK_SEED`; set it to replay the same run.
- `just bench` reports, for each combination, gaps, late cycles, xruns, CPU, memory and the time spent processing against the length of a period, then how long a plugin takes to start, to come back after a crash, and how long a session takes to restore. Results go to `target/debug/live-bench/latest.json`; once a baseline is kept, a run fails when a combination that was clean no longer is or its CPU use rises by more than about 30%. `ZESTBAY_BENCH_RATES`, `ZESTBAY_BENCH_PERIODS`, `ZESTBAY_BENCH_PLUGINS` and `ZESTBAY_BENCH_SECONDS` change the grid.
- `just test-plugins` loads each plugin, passes the tone through it, moves its first parameter, bypasses it and removes it, and lists the ones that failed with the reason. Results go to `target/debug/live-sweep/latest.json`. `ZESTBAY_SWEEP_LIMIT` stops after that many plugins.

They need `pipewire`, `pw-link`, `pw-dump`, `pw-metadata`, `pw-top`, `pw-midiplay` and `pw-mididump` on the `PATH`, and a C compiler with the LV2 headers for the test plugins. Formats whose test plugin is not installed are skipped and named in the output.

## Run

```sh
./target/release/zestbay
```

Or from the project root (for development, so the tray icon theme path resolves):

```sh
cargo run --release
```

Command-line options (`zestbay --help` lists them too; an unknown option prints an error and the usage):

| Option | Effect |
|--------|--------|
| `--session <name>`, `--profile <name>` | Open the named [session](Sessions) for this run (created if it doesn't exist) |
| `--session-path <folder>` | Use a folder as the session for this run (`--session_path` and `--option=value` also work) |
| `--config-dir <folder>` | Use another configuration folder instead of `~/.config/zestbay` (also `ZESTBAY_CONFIG_DIR`) |
| `--no-save`, `--read-only` | Run without saving settings, sessions, rules or layout changes |
| `--safe-mode` | Start without restoring saved plugins (they stay in `plugins.json`) |
| `--no-rules` | Start with the patchbay rules turned off for this run |
| `--hidden`, `--daemon` | Start with the window hidden in the tray |
| `--show` | Show the window at startup even if *Start minimized to tray* is on |
| `--no-tray` | No tray icon; closing the window quits |
| `--osc-port <port>` / `--no-osc` | Turn [OSC](OSC-Remote-Control) on at this port, or off, for this run |
| `--log-level <level>` | `off`, `error`, `warn`, `info`, `debug`, `trace`, or a `RUST_LOG`-style filter such as `zestbay=debug` |
| `-v` / `-q` | Log more (`-v` debug, `-vv` trace) or less (`-q` warn, `-qq` error, `-qqq` off) |
| `--lv2-path`, `--clap-path`, `--vst3-path`, `--vst2-path`, `--ladspa-path <folder>` | Extra [plugin folder](Installing-Plugins#where-to-put-plugins) for this run; repeat it or give `a:b:c` |
| `--no-standard-plugin-paths` | Don't search the standard plugin folders for this run |
| `--list-sessions` | Print the saved sessions (`*` marks the one that opens by default) and exit |
| `--list-plugin-paths` | Print the folders searched for each plugin format and exit |
| `--completions <shell>` | Print a completion script for `bash`, `zsh`, `fish`, `elvish` or `powershell` |
| `-- <Qt options>` | Everything after `--` is left for Qt, e.g. `zestbay -- -platform xcb` |

While ZestBay runs, control it from the terminal with [`zbctl`](zbctl). Starting `zestbay` a second time shows the running window instead of opening another copy.

Options given on the command line apply to that run only and are never saved. `RUST_LOG=debug zestbay` also still works.
