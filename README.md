# scoop-chroma-audio

Official [Scoop](https://scoop.sh) bucket for **Chroma Audio**: native 64-bit Windows VST3/VST2 plugins built in C++ with zero signup, zero subscriptions, and zero dongles.

> **Christmas Gift Pass (Free Through 01/05/2027):** Claim a free All-Access `CHRM-V2` key unlocking all 26 Win64 + 12 Universal macOS plugins through January 5, 2027 (zero credit card, zero iLok): https://chroma-cdn.chromaaudio.workers.dev/xmas

## Quick Install (Windows PowerShell)

```powershell
scoop bucket add chroma https://github.com/haidood/scoop-chroma-audio
scoop install chromawidener chromatransientshaper
```

Want the full 26-plugin installer and one-click updater (free forever plugins + 14-day no-signup trials + Christmas Pass support)?

```powershell
scoop install chroma-audio-updater
```

## Packages Included

| Package | Version | License | What It Does |
| --- | --- | --- | --- |
| `chromawidener` | `3.1.0` | Free Forever (`$0`) | Comb-free stereo widener, natural room depth, silky side air, mono-safe low-end anchor, and 32 studio presets. |
| `chromatransientshaper` | `3.0.0` | Free Forever (`$0`) | Drum and percussion punch/sustain shaper with a live dual-trace envelope scope and ultra-low CPU load. |
| `chroma-audio-updater` | `2026.12.27` | Free Installer | Installs and updates all native Win64 VST3/VST2 plugins directly from the global Cloudflare R2 edge CDN. |

## How VST3 Installation Works

- `chromawidener` and `chromatransientshaper` automatically copy their Steinberg-validated `.vst3` binaries to `%LOCALAPPDATA%\Programs\Common\VST3\` (the official per-user Windows VST3 directory, no administrator prompt required).
- Uninstalling with `scoop uninstall` cleanly removes the installed `.vst3` file.
- Open your DAW (Ableton Live, FL Studio, REAPER, Cubase, Studio One, Bitwig) and run a plugin rescan.

## Complete 38-Plugin Win64 + Universal macOS Suite ($15.00 Flat Automatic)

Perpetual one-time licenses with instant `CHRM-V2` key delivery in 1 second after Stripe checkout, zero subscriptions, zero iLok, up to 3 Windows or macOS workstations, and a 14-day money-back guarantee:

- **Free Christmas All-Access Pass (Active Through 01/05/2027)**: https://chroma-cdn.chromaaudio.workers.dev/xmas
- **Complete 38-Plugin Win64 + Universal macOS Suite ($15.00 Flat Lifetime, Zero Subscription)**: https://chroma-cdn.chromaaudio.workers.dev/buy
- **Zero-Install Browser DSP Bench (`/demo`)**: https://chroma-cdn.chromaaudio.workers.dev/demo
- **BandLab Jan 22 Escape Kit (`/bandlab`)**: https://chroma-cdn.chromaaudio.workers.dev/bandlab
- **Private Engineer Room Discord (Real Proven Engineers Only, No Scrubs)**: https://discord.gg/PkSZBJ6uTU
- **Official Storefront, Live WebAudio A/B Demos & 14-Day Trials**: https://haidood.github.io/chroma-release/
- **Free Forever VST3 Hub & DAW Setup Guides**: https://haidood.github.io/chroma-release/free-vst-plugins/
- **Chroma Pocket & Beat Arena (Free Browser + Android Groovebox)**: https://haidood.github.io/chroma-release/pocket/
- **GitHub Releases (Win64 + Universal macOS AU/VST3)**: https://github.com/haidood/chroma-release/releases

## Verification

Every manifest in `bucket/` pins the exact SHA-256 checksum published by Chroma Audio LLC at `https://chroma-cdn.chromaaudio.workers.dev/checksums.json`.
