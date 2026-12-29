# atlas-027-neuralrack

**Parallel heads** · Blend two amp heads behind a three-band EQ.

![Atlas 027 Parallel heads Mastering Rack CLAP editor with Head-A, Head-B, Balance and Tone controls](docs/screenshot.png)

[More in Amps and pedals](https://github.com/offlineartisan/gedk-atlas#amps-and-pedals) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [brummer10/NeuralRack](https://github.com/brummer10/NeuralRack) (BSD-3-Clause) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Mastering Rack UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Neural model (.nam/.json) and IR loader (VST3/CLAP/LV2)

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-027-neuralrack/releases) page:

- **Linux (`x86_64`)**: `atlas-027-neuralrack-linux-x86_64.clap.tar.gz` — extract `atlas-027-neuralrack.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-027-neuralrack-macos-arm64.clap.tar.gz` — extract `atlas-027-neuralrack.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Editor

The **Mastering Rack** panel uses GEDK’s native controls. Drag vertically to adjust a macro, hold Shift for finer changes, scroll to step, or right-click to restore its default.

## Build from Source

Use Rust 1.95+ and the [Atlas build kit](https://github.com/offlineartisan/gedk-atlas/tree/6544bfecb5038a3be0ee7e4e5ea670ba800785c5/build-kit) for the matching GEDK controls, DSP and fonts. From this checkout, run

```bash
git clone --depth 1 https://github.com/offlineartisan/gedk-atlas.git ../gedk-atlas
bash ../gedk-atlas/build-kit/build.sh .
```

The native CLAP file or Apple Silicon bundle is written to `dist/`. Mac builds are ad hoc signed.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
