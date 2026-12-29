# atlas-027-neuralrack

**Parallel heads** · Blend two amp heads behind a three-band EQ.

![Atlas 027 Parallel heads CLAP editor with Head-A, Head-B, Balance and Tone controls](docs/screenshot.png)

[More in Amps and pedals](https://github.com/offlineartisan/gedk-atlas#amps-and-pedals) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [brummer10/NeuralRack](https://github.com/brummer10/NeuralRack) (BSD-3-Clause) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Neural model (.nam/.json) and IR loader (VST3/CLAP/LV2)

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-027-neuralrack/releases) page:

- **Linux (`x86_64`)**: `atlas-027-neuralrack-linux-x86_64.clap.tar.gz` — extract `atlas-027-neuralrack.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-027-neuralrack-macos-arm64.clap.tar.gz` — extract `atlas-027-neuralrack.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=27 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_027_neuralrack.so` to `atlas-027-neuralrack.clap`.
On macOS, package `target/release/libatlas_027_neuralrack.dylib` into `atlas-027-neuralrack.clap/Contents/MacOS/atlas-027-neuralrack`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
