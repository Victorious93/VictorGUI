# Termux:GUI

[<img src="https://img.shields.io/github/v/release/termux/termux-gui?include_prereleases"/>](https://github.com/termux/termux-gui/releases)
[<img src="https://img.shields.io/f-droid/v/com.termux.gui"/>](https://f-droid.org/packages/com.termux.gui/)

A plugin for [Termux](https://github.com/termux/termux-app) that lets command line programs build **native Android GUIs** — no VNC or X11 server needed. Your program talks to the plugin over a Unix socket; the plugin creates real Android Activities, Views, notifications and widgets on its behalf.

> This repository is a fork of [termux/termux-gui](https://github.com/termux/termux-gui). The badges above refer to the upstream releases.

**Contents:** [Installation](#installation) · [Features](#features) · [Quick start](#quick-start) · [Language bindings](#language-bindings) · [Demos](#demos) · [Comparison with native apps](#comparison-with-native-apps) · [Building](#building-from-source) · [Documentation](#documentation)

## Installation

1. Install Termux and Termux:GUI **from the same source** (both from F-Droid, or both from GitHub releases). Plugins signed with a different key than Termux will not work. See the [Termux installation notes](https://github.com/termux/termux-app#installation).
2. Optional: to use overlay windows or open windows while Termux is in the background, open the Android app settings for Termux:GUI → *Advanced* → enable **Display over other apps**.

Requires Android 7.0 (API 24) or newer.

Don't want to write code? The [`termux-gui-package`](https://github.com/tareksander/termux-gui-package) contains a collection of ready-made small programs.

## Features

### Windows and Activities
- Full-screen Activities in their own Task, with a back stack
- Dialog Activities, with optional dismiss-on-outside-touch
- [Picture-in-Picture](https://developer.android.com/develop/ui/views/picture-in-picture) mode, including automatic PiP on leave
- Lockscreen Activities, screen wake-up and unlock requests
- System overlay windows that float above other apps, with positioning and touch events
- Task label, icon and color; themes; orientation; keep-screen-on; `FLAG_SECURE`; back-button interception; drawing under display cutouts

### Views and layouts
| Category | Supported |
|---|---|
| Layouts | LinearLayout, FrameLayout, GridLayout, SwipeRefreshLayout, TabLayout, RadioGroup |
| Scrolling | NestedScrollView, HorizontalScrollView (with snapping, scroll position get/set) |
| Text | TextView (selectable text, clickable links), EditText (input types, cursor control) |
| Controls | Button, Checkbox, Switch, ToggleButton, RadioButton, Spinner, ProgressBar, Space |
| Media | ImageView, WebView (locked down by default) |

Views can be styled at runtime: text, size, color, gravity, margins, padding, background, visibility and layout parameters.

### Events
- Clicks, long clicks, focus changes, text changes, item selection, pull-to-refresh
- Multi-touch events with per-pointer data
- Activity lifecycle (create/start/resume/pause/stop/destroy) and configuration changes
- System events: screen on/off, airplane mode, locale and time zone changes
- Notification taps, dismissals and action buttons; homescreen widget clicks

### Beyond the Activity
- Custom notifications and notification channels
- Homescreen widgets built from remote layouts
- Wake-lock support

### Graphics
- Shared-memory image buffers for fast ImageView updates
- `SurfaceView` with `HardwareBuffer`s you render into directly
- GLES2 acceleration (see the es2gears and SDL demos)

### Two wire protocols
- **JSON** — easy to implement in any language that has Unix sockets and a JSON parser
- **Binary (Protocol Buffers)** — higher throughput; new features land here first

## Quick start

Using one of the [language bindings](#language-bindings) is the easiest way. The bindings handle this, but in short, a connection works like this (full details in [Protocol.md](./Protocol.md)):

1. Your program listens on two abstract-namespace Unix sockets: one for requests, one for events.
2. It asks the plugin to connect:
   ```sh
   am broadcast --user 0 -n com.termux.gui/.GUIReceiver \
       --es mainSocket <mainSocketName> --es eventSocket <eventSocketName>
   ```
3. It sends one byte to pick the protocol (`0x01` = JSON, `0x00` = binary) and gets `0` back on success.
4. It sends method calls (e.g. `newActivity`, `createTextView`) and reads events from the event socket.

New to Android UI concepts (Tasks, Activities, the lifecycle, Views)? Read the crash course in [Developing.md](./Developing.md).

## Language bindings

### Official
- [Python](https://github.com/tareksander/termux-gui-python-bindings) — includes a tutorial
- [C/C++](https://github.com/tareksander/termux-gui-c-bindings) — uses the binary protocol
- [Bash](https://github.com/tareksander/termux-gui-bash)

### Community
Not maintained by the plugin maintainer:
- [Rust](https://github.com/sweetkitty13/tgui-rs)

Your language not listed? See [Writing language bindings](./Developing.md#writing-language-bindings).

## Demos

Videos in [`examples/videos`](./examples/videos):

| Video | Shows |
|---|---|
| [PiP_and_ImageView.mp4](./examples/videos/PiP_and_ImageView.mp4) | Picture-in-Picture with an ImageView |
| [custom_dialog.mp4](./examples/videos/custom_dialog.mp4) | Custom dialog Activity |
| [es2gears.mp4](./examples/videos/es2gears.mp4) | GLES2 rendering |
| [gravity_simulator.mp4](./examples/videos/gravity_simulator.mp4) | Gravity simulator |
| [proot-distro-frontend.mp4](./examples/videos/proot-distro-frontend.mp4) | A GUI front-end for `proot-distro` |
| [sdl.mp4](./examples/videos/sdl.mp4) | SDL demo |

Sample code lives in the tutorials of the official bindings.

## Comparison with native apps

| Native app | With Termux:GUI |
|---|---|
| Has to be installed | Runs as a normal program in Termux |
| Full access to the Android API | Access through Termux:GUI and Termux:API |
| C, C++, Kotlin or Java for native development | Any language; prebuilt bindings for Python, C/C++ and Bash |
| Native performance | Some overhead from IPC |
| Termux files only reachable via SAF | Direct access to files in Termux |
| Started with `am` from Termux | Started like any other command |
| — | Takes command line arguments and can write back to the terminal |

## Building from source

Requirements: JDK 17, the Android SDK with `cmdline-tools` (compile SDK 34) and NDK `23.1.7779620`. The Gradle wrapper downloads Gradle itself. Outside GitHub Actions, the build also installs the SDK 34 sources via `sdkmanager` to regenerate the keycode enum.

```sh
./gradlew assembleDebugMinify
# output: app/build/outputs/apk/debugMinify/app-debugMinify.apk
```

The plugin shares a user ID with Termux (`android:sharedUserId="com.termux"`), so your build only works alongside a Termux build signed with the same key.

## Documentation

| Document | Contents |
|---|---|
| [Developing.md](./Developing.md) | Android UI crash course, writing bindings |
| [Protocol.md](./Protocol.md) | Connection setup, JSON methods, events |
| [GUIProt0.proto](./app/src/main/proto/GUIProt0.proto) | Binary protocol definition |
| [SECURITY.md](./SECURITY.md) | Reporting vulnerabilities |
| [TODO](./TODO) | Roadmap |

## License

[GPL-3.0](./LICENSE)
