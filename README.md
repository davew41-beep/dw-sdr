<p align="center">

## What's New in v1.0.6
- **Clean 2-Column Hardware Faceplate** — zero 3-sided clutter, one slim top bar, and a single unified Receiver Control panel on the right.
- **Quick CB Buttons** — dedicated **CB 6** (27.025 AM), **CB 19** (27.185 AM), **CB 25** (27.245 AM), and **CB 38L** (27.385 LSB) presets with active neon highlight.
- **Clearer Labels** — renamed EXT APP → **EXT AUDIO** and added **(R-click del)** hint on Bookmarks.
- **Donation Splash Screen** — matching Mr. Pimp / @Davew41 Venmo splash screen on launch.
- **Auto-Update** — silent startup check + manual **F9** check against GitHub Releases.

![DW SDR v1.0.6 Clean 2-Column Faceplate](screenshots/main-1.0.6.png)

![DW SDR v1.0.6 Donation Splash Screen](screenshots/splash-1.0.6.png)

  <img src="screenshots/dw-sdr-icon.png" width="110" alt="DW SDR Icon" />
</p>

<h1 align="center">DW SDR 1.0.3</h1>

<p align="center">
  <strong>Self-contained Windows RTL-SDR receiver with built-in Video Gate (<code>.mp4</code>) &amp; Audio (<code>.wav</code>) recording — zero OBS, zero plugins, zero shared dependencies.</strong>
</p>

<p align="center">
  <a href="https://github.com/davew41-beep/dw-sdr/releases/tag/v1.0.3"><strong>⬇ Download DW SDR 1.0.3 (Windows x64)</strong></a> &nbsp;·&nbsp;
  <a href="https://youtu.be/UMDTda_BCFo"><strong>▶ Watch Demo on YouTube</strong></a> &nbsp;·&nbsp;
  <a href="https://dwvoiceboard.com/apps.html"><strong>🌐 DW Pimp Shop</strong></a>
</p>

---

## Screenshot

<p align="center">
  <img src="screenshots/dw-sdr-neon.png" alt="DW SDR 1.0.3 DW Neon UI with glowing waterfall, S-Meter, Live Audio Scope, Record Audio/Video buttons, and Mr. Pimp hologram" width="100%" />
</p>

---

## What's New in 1.0.3

- **Built-in Record Video (`.mp4`) &amp; Record Audio (`.wav`):**
  - No OBS, no external recorder, no third-party plugins, no shared dependencies.
  - `ffmpeg.exe` is embedded right inside the app and extracted to a private temp folder only while recording — automatically cleaned up on exit.
  - **Save As dialog for both Audio &amp; Video** — always asks where to save your files.
  - **YouTube &amp; Premiere ready `.mp4`** — H.264 `yuv420p` + 48 kHz AAC (`192 kbps`, `+faststart`), capturing **only the DW SDR window itself** with clean demodulated radio audio (silence zeros written while squelched so audio/video stay 100% synced).
  - **Automatic hardware encoding** — uses **NVIDIA RTX NVENC (`h264_nvenc`, `CQ 20`, 30 fps)** when available, with automatic **`libx264`** (`CRF 20`) fallback on non-NVIDIA PCs.
  - **Resolution pills:** **`Native`** · **`1080p`** · **`720p`** · **`4K`** with proportional fit and dark obsidian padding (zero stretching or cropping).
- **DW Neon Default Theme + 6 Switchable Themes:** `DW Neon`, `Cyan`, `Amber`, `Emerald`, `Cobalt`, `Crimson`, and `Violet` (saved in `dwsdr_settings.json`).
- **Rich Glowing Waterfall + 5 LUT Palettes:** `Neon`, `Turbo`, `Fire`, `Green`, and `Ice`.
- **Spectrum Analyzer Polish:** golden Peak Hold ghost trace (**`HOLD`**), debounced floating peak callout tags (**`PINS`**), real dB grid labels, translucent passband curtain on both spectrum &amp; waterfall, and a quiet static channel strip for CB `C1..C40` &amp; VHF calling markers.
- **Dedicated Right-Side Receiver Console:** backlit analog S-Meter (`S1–S9–+40 dB` with peak-hold dot), squelch slider, spacious **Live Audio Scope**, auto-scaling transport buttons, and zero clipping at any window size.
- **Saved Bookmarks Strip:** quick favorite chips (`CB 19`, `CB 25`, `WX 162.55`, `2m Call`, `Marine 16`, `Air 121.5`) + **`+ Save`** (right-click any chip to remove).
- **Permanent Mr. Pimp Neon Hologram:** tips his hat on strong signals (`S7+ / S9+`), bounces to live received audio, spins 360° on voice peaks, and does a full swagger jig while recording.
- **32-Stage Auto Tune (`PEAK`):** receive-only SNR sweep across manual RF gain steps, tuner AGC, RTL digital AGC, and supported filter bandwidths.
- **Built-in Demo Band:** test everything even with no dongle plugged in.
- **Custom 7-size DW SDR icon** (`16–256 px` cyan-to-gold antenna &amp; RF spectrum wave).

---

## Supported Hardware &amp; Driver Notice

- **Built-in support:** All **RTL-SDR (`RTL2832U`)** USB dongles — RTL-SDR Blog V3 &amp; V4, NooElec NESDR SMArt / v5 / Mini 2+, and generic R820T / R820T2 / R828D / E4000 / FC0012 sticks — plus built-in **Demo Band** (no dongle required).
- **Driver notice:** On Windows, install the standard **WinUSB** driver for your RTL-SDR dongle once using **Zadig** (same as SDR#, SDR++, HDSDR). Other SDR hardware (SDRplay, Airspy, HackRF, LimeSDR) uses separate manufacturer drivers/APIs — use caution and install only from the official manufacturer.

---

## Install

1. Download **`DW-SDR-1.0.3-Official-win-x64.zip`** from the [Releases](https://github.com/davew41-beep/dw-sdr/releases/tag/v1.0.3) page.
2. Extract and run **`DW SDR Setup 1.0.3.exe`**.

*Binary release only — self-contained Windows x64 installer. No source code is published here.*

---

Made by **Dave White (W3VAD)** · [dwvoiceboard.com/apps.html](https://dwvoiceboard.com/apps.html)
