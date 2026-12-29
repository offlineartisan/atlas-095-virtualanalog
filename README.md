# atlas-095-virtualanalog

**Twin ramp** · Blend pulse, saw and triangle waves.

![Atlas 095 Twin ramp CLAP editor with Shape, Drift, Cutoff and Resonance controls](docs/screenshot.png)

[More in Bass and leads](https://github.com/offlineartisan/gedk-atlas#bass-and-leads) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [FigBug/VirtualAnalog](https://github.com/FigBug/VirtualAnalog) (BSD-3-Clause) as a real-time stereo CLAP plugin (Instrument / Synth) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — SocaLabs subtractive virtual analog synth

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-095-virtualanalog/releases) page:

- **Linux (`x86_64`)**: `atlas-095-virtualanalog-linux-x86_64.clap.tar.gz` — extract `atlas-095-virtualanalog.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-095-virtualanalog-macos-arm64.clap.tar.gz` — extract `atlas-095-virtualanalog.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=95 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_095_virtualanalog.so` to `atlas-095-virtualanalog.clap`.
On macOS, package `target/release/libatlas_095_virtualanalog.dylib` into `atlas-095-virtualanalog.clap/Contents/MacOS/atlas-095-virtualanalog`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
