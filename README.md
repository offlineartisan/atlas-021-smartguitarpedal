# atlas-021-smartguitarpedal

**Pedal imprint** · Tune pedal asymmetry, drive and tone.

![Atlas 021 Pedal imprint CLAP editor with Grind, Symmetry, Tone and Body controls](docs/screenshot.png)

[More in Amps and pedals](https://github.com/offlineartisan/gedk-atlas#amps-and-pedals) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [GuitarML/SmartGuitarPedal](https://github.com/GuitarML/SmartGuitarPedal) (Apache-2.0) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Neural-network guitar pedal modeler

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-021-smartguitarpedal/releases) page:

- **Linux (`x86_64`)**: `atlas-021-smartguitarpedal-linux-x86_64.clap.tar.gz` — extract `atlas-021-smartguitarpedal.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-021-smartguitarpedal-macos-arm64.clap.tar.gz` — extract `atlas-021-smartguitarpedal.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=21 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_021_smartguitarpedal.so` to `atlas-021-smartguitarpedal.clap`.
On macOS, package `target/release/libatlas_021_smartguitarpedal.dylib` into `atlas-021-smartguitarpedal.clap/Contents/MacOS/atlas-021-smartguitarpedal`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
