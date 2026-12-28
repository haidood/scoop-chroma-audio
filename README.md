# scoop-chroma-audio

Official [Scoop](https://scoop.sh) bucket for **Chroma Audio**: native 64-bit Windows VST3/VST2 plugins written in C++ with zero signup, zero subscriptions, and zero hardware dongles.

> **Free Holiday Pass (Through Jan 5):** Full access to the complete Win64 + macOS suite is open through January 5, 2027 with no card and no iLok required: https://chroma-cdn.chromaaudio.workers.dev/xmas

## Quick Install (Windows PowerShell)

One-line SHA-256 verified installer for all 5 Free Forever Windows VST3 plugins (zero Scoop required):

```powershell
irm https://chroma-cdn.chromaaudio.workers.dev/install.ps1 | iex
```

Or install via Scoop:

```powershell
scoop bucket add chroma https://github.com/haidood/scoop-chroma-audio
scoop install chromawidener chromatransientshaper chromashave chromamirror chroma27
```

To install the full suite installer and updater (5 free forever Windows plugins, unrestricted 14-day zero-signup trials on paid plugins, and Holiday Pass support):

```powershell
scoop install chroma-audio-updater
```

## Packages Included

| Package | Version | License | What It Does |
| - | - | - | - |
| `chromawidener` | `3.1.0` | Free Forever (`$0`) | Comb-free stereo widener, binaural room depth, side air, 48 dB/oct mono sub-bass anchor, and 32 presets. |
| `chromatransientshaper` | `3.0.0` | Free Forever (`$0`) | Drum and percussion transient shaper with a dual-trace envelope scope and low CPU load. |
| `chromashave` | `0.2.0` | Free Forever (`$0`) | Clip-residue tuned air and adaptive sub-bass processor with 24 presets and BS.1770 loudness matching. |
| `chromamirror` | `1.1.0` | Free Forever (`$0`) | Real-time polyphonic Negative Harmony and modal audio mirror with 96 presets and transient protection. |
| `chroma27` | `1.0.0` | Free Forever (`$0`) | Single-orb futuristic multi-processor combining Negative-Mirror counterpoint, clip-residue tuned air, glass halo, and 48 dB/oct mono sub anchor (32 presets). |
| `chroma-audio-updater` | `2026.12.29` | Free Installer | Installs and updates native Win64 VST3/VST2 plugins directly from the Cloudflare R2 CDN. |

## How VST3 Installation Works

- `chromawidener`, `chromatransientshaper`, `chromashave`, `chromamirror`, and `chroma27` copy their Steinberg VST 3.8.1 validated `.vst3` binaries to `%LOCALAPPDATA%\Programs\Common\VST3\` (the standard per-user Windows VST3 directory, no administrator prompt required).
- Running `scoop uninstall <package>` removes the installed `.vst3` binary cleanly.
- Open your DAW (Ableton Live, FL Studio, REAPER, Cubase, Studio One, Bitwig) and rescan plugins.

## Licensing and Suite Overview

All Chroma Audio licenses are perpetual offline `CHRM-V2` keys valid on up to 3 Windows or macOS workstations, with zero subscriptions, zero iLok, unrestricted 14-day zero-signup trials, and a 14-day money-back guarantee:

- **5 Free Forever Plugins (`$0`)**: `ChromaWidener`, `ChromaTransientShaper`, `ChromaShave`, `ChromaMirror`, and `Chroma27` (all 5 on both Win64 and Universal macOS AUv2 + VST3), plus Chroma Pocket: https://haidood.github.io/chroma-release/free-vst-plugins/
- **Indie Mix Pack (`$5` one-time)**: `ChromaComp` + `ChromaDelay` + `ChromaVerb` + 15.97 MB Holiday WAV/MIDI Pack: https://chroma-cdn.chromaaudio.workers.dev/buy?sku=CHRM-SUPPORTER-5
- **Complete Win64 + macOS Suite (`$15` one-time)**: All 25 native Windows 64-bit VST3/VST2 and 26 Universal macOS AUv2 / 25 VST3 builds: https://chroma-cdn.chromaaudio.workers.dev/buy
- **Free Holiday Pass (Through Jan 5)**: https://chroma-cdn.chromaaudio.workers.dev/xmas

## Direct Downloads and Links

- **Official Catalog, WebAudio A/B Demos and Trials**: https://haidood.github.io/chroma-release/
- **macOS Homebrew Tap (Universal AUv2 + VST3)**: https://github.com/haidood/homebrew-chroma-audio
- **Browser DSP Bench (`/demo`)**: https://chroma-cdn.chromaaudio.workers.dev/demo
- **BandLab 2027 Migration Hub (`/bandlab`)**: https://chroma-cdn.chromaaudio.workers.dev/bandlab
- **Chroma Pocket (Free Browser and Mobile Groovebox)**: https://haidood.github.io/chroma-release/pocket/
- **Universal macOS AUv2 Suite**: https://chroma-cdn.chromaaudio.workers.dev/download/macosau
- **Universal macOS VST3 Suite**: https://chroma-cdn.chromaaudio.workers.dev/download/macosvst3
- **Free macOS ChromaWidener (AUv2 + VST3)**: https://chroma-cdn.chromaaudio.workers.dev/download/macoswidener
- **GitHub Releases (Win64 + Universal macOS)**: https://github.com/haidood/chroma-release/releases
- **Chroma Audio Discord**: https://discord.gg/PkSZBJ6uTU

## Verification

Binaries are unsigned indie native C++ builds (not Authenticode signed). Every manifest in `bucket/` pins the exact SHA-256 checksum published at `https://chroma-cdn.chromaaudio.workers.dev/checksums.json`.
