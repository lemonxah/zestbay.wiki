ZestBay uses a multi-threaded architecture with clean separation between components:

- The **UI thread** runs the interface, written in Rust with [iced](https://iced.rs), and polls for events at a configurable interval. Windows open natively on Wayland and X11 and are drawn on the GPU through Vulkan or OpenGL, or on the CPU when neither is available
- The **PipeWire thread** owns the graph state, processes audio in RT callbacks, and handles all PipeWire API calls
- The **tray thread** runs the D-Bus StatusNotifier service independently
- The **plugin UI thread** manages native LV2 plugin UI windows that run inside ZestBay, and drives GTK3 only once a GTK3 UI has loaded it
- Each third-party plugin runs in its own **`zestbay-plugin-host` process** with its own PipeWire node, so a crashing plugin can't take ZestBay down; the **`zestbay-ui-bridge` process** hosts LV2 UIs that can run out of process
- **Subgraph edges** and **virtual devices** are PipeWire nodes ZestBay owns: pass-through filters and in-process loopback modules
- Communication uses typed channels (`mpsc`) and lock-free atomics, with no mutexes on the audio path
