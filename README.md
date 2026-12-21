# scoop-chroma-audio

Official [Scoop](https://scoop.sh) bucket for **Chroma Audio** -- native 64-bit Windows VST3/VST2 plugins built in C++ with zero signup, zero subscriptions, and zero dongles.

## Quick Install (Windows PowerShell)

```powershell
scoop bucket add chroma https://github.com/haidood/scoop-chroma-audio
scoop install chromawidener chromatransientshaper
```

Want the full 24-plugin installer and one-click updater (2 free forever + 14-day no-signup trials)?

```powershell
scoop install chroma-audio-updater
```

## Packages Included

| Package | Version | License | What It Does |
| --- | --- | --- | --- |
| `chromawidener` | `3.1.0` | Free Forever (`$0`) | Comb-free stereo widener, natural room depth, silky side air, mono-safe low-end anchor, and 32 studio presets. |
| `chromatransientshaper` | `3.0.0` | Free Forever (`$0`) | Drum and percussion punch/sustain shaper with a live dual-trace envelope scope and ultra-low CPU load. |
| `chroma-audio-updater` | `2026.12.27` | Free Installer | Installs and updates all 24 native Win64 VST3/VST2 plugins from the global edge CDN. |

## How VST3 Installation Works

- `chromawidener` and `chromatransientshaper` automatically copy their Steinberg-validated `.vst3` binaries to `%LOCALAPPDATA%\Programs\Common\VST3\` (the official per-user Windows VST3 directory -- no administrator prompt required).
- Uninstalling with `scoop uninstall` cleanly removes the installed `.vst3` file.
- Open your DAW (Ableton Live, FL Studio, REAPER, Cubase, Studio One, Bitwig) and run a plugin rescan.

## Full 24-Plugin Chroma Audio Suite (60% Off First 20 Buyers With FIRST20)

Perpetual one-time licenses -- instant `CHRM-V2` key in 1 second after Stripe checkout, no subscriptions, no iLok, up to 3 Windows workstations, 14-day money-back guarantee:

- **All-Access 24-Plugin Suite ($15.00 flat 48h flash with `FLASH15`, 85% off $99 -- 50 seats)**: https://buy.stripe.com/dRm7sL1zS4l86B26DZbwk00?prefilled_promo_code=FLASH15
- **Single Plugins (from $3.99 with `FIRST20`)**, live WebAudio A/B demos & 14-day free trials: https://haidood.github.io/chroma-release/
- **Free Forever VST3 Hub & DAW Setup Guides**: https://haidood.github.io/chroma-release/free-vst-plugins/
- **Chroma Pocket & Beat Arena (Free Browser + Android Groovebox)**: https://haidood.github.io/chroma-release/pocket/
- **GitHub Releases**: https://github.com/haidood/chroma-release/releases

## Verification

Every manifest in `bucket/` pins the exact SHA-256 checksum of the signed CDN binary from `https://chroma-cdn.chromaaudio.workers.dev/precompiled/`.
