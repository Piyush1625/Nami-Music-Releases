<div align="center">

<img src="assets/nami_banner.svg" alt="Nami Music v9.7.5 — Flagship 120Hz AMOLED Audiophile Player" width="100%"/>

<br/>

[![Download Latest APK](https://img.shields.io/github/v/release/Piyush1625/Nami-Music-Releases?label=Download%20APK&style=for-the-badge&color=00B8D4)](https://github.com/Piyush1625/Nami-Music-Releases/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Piyush1625/Nami-Music-Releases/total?label=Downloads&style=for-the-badge&color=7C4DFF)](https://github.com/Piyush1625/Nami-Music-Releases/releases)
[![Android](https://img.shields.io/badge/Android-7.0%2B%20ARM64-12121A?style=for-the-badge&logo=android&logoColor=00E5FF)](#installation)
[![Engine](https://img.shields.io/badge/Engine-C%2B%2B%20USB%20DAC%20%2B%2064--Bit%20DSP-FF4081?style=for-the-badge)](#direct-usb-dsd)
[![Privacy](https://img.shields.io/badge/Privacy-Zero%20Tracking-00C853?style=for-the-badge)](#data-privacy)
[![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-000000?style=for-the-badge)](#license)

<br/>

**Nami Music** is a flagship **120Hz AMOLED & Material You audiophile music player for Android** created by **Piyush Kumar (`Piyush1625`)** — featuring a native **C++ Direct USB UAC2 & Native DSD engine**, **64-bit 32-biquad Studio Parametric EQ with live 5,000+ AutoEQ**, **UPnP/DLNA Cast**, **SMBv2/v3 & Subsonic/Jellyfin Network Hi-Fi**, and a blazing-fast **SQLite v8** offline library with zero ads or tracking.

<br/>

[![⬇️ Download v9.7.5](https://img.shields.io/badge/⬇️%20Download-v9.7.5%20ARM64%20APK-00B8D4?style=flat-square)](https://github.com/Piyush1625/Nami-Music-Releases/releases/latest)
[![📋 Changelog](https://img.shields.io/badge/📋%20Changelog-v9.7.5-1E1E2E?style=flat-square)](CHANGELOG.md)
[![🐛 Bug Report](https://img.shields.io/badge/🐛%20Report%20Bug-Issues-1E1E2E?style=flat-square)](https://github.com/Piyush1625/Nami-Music-Releases/issues/new?template=bug_report.md)
[![💡 Feature Request](https://img.shields.io/badge/💡%20Feature%20Request-Issues-1E1E2E?style=flat-square)](https://github.com/Piyush1625/Nami-Music-Releases/issues/new?template=feature_request.md)

⭐ **Star this repository** if you enjoy Nami Music!

</div>

---

## ✨ What's New in `v9.7.5 Stable`

> - **Native C++ Async UAC2 & DSD Engine (`libnami_usb_audio.so`):** Companion IN feedback endpoint clock tracking, 16-tap Kaiser-windowed sinc resampling, Studio TPDF / High-Pass TPDF dither, **DSP-Through-Direct-USB**, and **Native DSD `RAW_DATA`** + DoP v1.1 streaming.
> - **Interactive Studio Parametric EQ & Live 5,000+ AutoEQ:** Touch-draggable logarithmic curve editor supporting all 7 RBJ filter types (`PK`, `LSC`, `HSC`, `HPF`, `LPF`, `NOTCH`, `BPF`, `APF`), **Independent L/R Channel EQ**, and live `jaakkopasanen/AutoEq` search.
> - **UPnP/DLNA Cast & Zero-Dep SMBv2/v3 Network Hi-Fi:** Cast lossless files straight to DLNA/UPnP speakers & AVRs, browse SMBv2/v3 Windows/NAS shares (Guest & NTLMv2), and sync Subsonic/Navidrome, Jellyfin, WebDAV, and SMB libraries into SQLite v8.
> - **MusicBrainz Auto-Tagger, Full-Format Tag Writer & Native Last.fm:** Auto-tag tracks & fetch Cover Art Archive artwork, write tags + ReplayGain across **FLAC, MP3, M4A/ALAC, OGG, Opus, WAV, and AIFF**, and scrobble natively to **Last.fm** & **ListenBrainz**.
> - **Car Mode HUD, Light / Material You Theme & 5-Language i18n:** Oversized high-contrast Car Mode, AMOLED Pitch-Black + Deep Obsidian + Light themes, English/Hindi/Japanese/Spanish/German UI, Bluetooth A2DP Codec Inspector (LDAC/aptX Lossless/LHDC), `"Open With Nami"`, Launcher Shortcuts, and Android SAF backups.

---

## 🧭 Quick Navigation

- [🎛️ Audio Signal Chain & Output Modes](#signal-chain)
- [🎉 Feature Showcase](#features)
  - [🔌 Direct USB DAC, Async UAC2 & Native DSD](#direct-usb-dsd)
  - [🎚️ 64-Bit Studio PEQ, AutoEQ & Audiophile DSP](#sound-dsp)
  - [🌐 Network Hi-Fi, Cast/DLNA & SMBv2/v3](#network-cast)
  - [🗂️ Library, SQLite v8, Tagging & Scrobbling](#library-indexing)
  - [🎤 Lyrics Pro, 0ms PCM Waveform & 120Hz UI](#lyrics-ui)
  - [🚗 Car Mode, Android Auto, Widgets & OS Integration](#system-integration)
  - [📺 YouTube Pro & Mornye Extensions](#streaming)
- [🏷️ Supported Formats & Tags](#formats-tags)
- [⬇️ Installation & Updating](#installation)
- [🔐 Android Permissions](#android-permissions)
- [🛡️ Data & Privacy](#data-privacy)
- [📜 License](#license)

---

<a id="signal-chain"></a>
## 🎛️ Audio Signal Chain & Output Modes

| Output Mode | Signal Path | Highlights |
|---|---|---|
| **Direct USB Bit-Perfect** | Decoder → Native C++ `usbdevfs` Isochronous URBs → USB DAC | Bypasses Android AudioFlinger completely; Async UAC2 feedback clock tracking, exact native sample-rate switching, zero-copy bit-exact output. |
| **Direct USB + 64-Bit DSP** | Decoder → 64-Bit 32-Biquad DSP → Optional TPDF Dither → `usbdevfs` | Apply Studio PEQ, AutoEQ, BS2B Crossfeed & FIR Convolver directly over exclusive USB DAC output without leaving Direct USB mode. |
| **Native DSD & DoP v1.1** | `.dsf` / `.dff` → UAC2 `RAW_DATA` (DSD32) / DoP v1.1 → USB DAC | Bit-exact DSD64 / DSD128 / DSD256 pass-through with automatic fallback to DoP v1.1 or clean 88.2 kHz PCM. |
| **Jetpack Media3 + Offload** | Media3 / FFmpeg → 64-Bit DSP → Android AudioTrack / Hardware Offload | 0ms dual-deck gapless playback & equal-power crossfade, Android 14+ Bit-Perfect Mixer, ReplayGain EBU R128. |
| **UPnP / DLNA Cast** | Embedded HTTP/1.1 Range Server → UPnP `AVTransport` Renderer | Zero-transcoding lossless streaming straight to Hi-Fi network streamers, AVRs, and smart speakers on your LAN. |
| **Bluetooth A2DP Inspector** | Live `BluetoothA2dp` Hardware Readout | Displays real active codec (**LDAC 990/660/330/ABR, aptX/HD/Adaptive/Lossless, LHDC, AAC, SBC, LC3**), sample rate, and bit depth in Audio Path. |

---

<a id="features"></a>
## 🎉 Feature Showcase

*(Tap any category to expand or collapse)*

<a id="direct-usb-dsd"></a>
<details open>
<summary><strong>🔌 Direct USB DAC, Async UAC2 & Native DSD</strong></summary>

- **Custom Native C++ USB Audio Driver (`libnami_usb_audio.so`):** Streams PCM & DSD directly over Linux `usbdevfs` isochronous URBs—bypassing Android's 48 kHz resampler and mixer completely.
- **Async UAC2 / UAC1 Feedback Clock Sync:** Polls the DAC's companion IN feedback endpoint so audio timing stays locked to your DAC's crystal clock.
- **16-Tap Kaiser Sinc Resampler & Studio TPDF Dither:** High-precision double-precision resampling (`β = 7.0`) when a track's sample rate isn't natively supported by a DAC, plus selectable **Off / TPDF / High-Pass TPDF** dither on bit-depth reduction.
- **DSP-Through-Direct-USB:** Keep exclusive Direct USB hardware routing active even when using Parametric EQ, AutoEQ, Crossfeed, or FIR Convolution.
- **Native DSD `RAW_DATA` & DoP v1.1:** Direct `.dsf` and `.dff` playback (DSD64 / DSD128 / DSD256) with automatic Native DSD → DoP v1.1 → PCM negotiation.
- **Safe USB Start Volume Clamp & Per-DAC VID:PID Profiles:** Automatically clamps dangerously loud UAC2 hardware start volume on sensitive IEMs, pauses immediately on DAC unplug, and remembers independent EQ/DSP profiles per USB DAC.
- **Live Audio Path Verdict & FFT Spectral Verifier:** Color-coded signal-chain diagnostics plus built-in FFT spectrogram & FLAC integrity auditing to spot fake upscales.

</details>

<a id="sound-dsp"></a>
<details open>
<summary><strong>🎚️ 64-Bit Studio PEQ, AutoEQ & Audiophile DSP</strong></summary>

- **Interactive Studio Parametric EQ (32 Biquads, 7 Filter Types):** Drag bands directly on a logarithmic 20 Hz – 20 kHz canvas with live frequency response curves supporting **Peaking (`PK`), Low Shelf (`LSC`), High Shelf (`HSC`), High-Pass (`HPF`), Low-Pass (`LPF`), Notch (`NOTCH`), Band-Pass (`BPF`), and All-Pass (`APF`)**.
- **Independent Left / Right Channel EQ:** Route any PEQ band to `BOTH`, `L`, or `R` to correct driver imbalance or hearing asymmetry.
- **Live 5,000+ AutoEQ Database:** Search, download, and cache official `jaakkopasanen/AutoEq` `ParametricEQ.txt` curves for thousands of IEMs and headphones (Moondrop, Truthear, Sennheiser, Sony, Hifiman, Kiwi Ears, 7Hz, etc.) in one tap.
- **FIR `.wav` Impulse Response Convolver:** Load custom studio room, tube amp, or speaker `.wav` IR files with adjustable wet/dry mix.
- **BS2B Binaural Crossfeed, 8D Spatializer & Algorithmic Freeverb:** Reduce headphone listening fatigue or expand soundstage in 64-bit floating-point precision.
- **ReplayGain & EBU R128 Loudness Normalization:** Reads embedded Track/Album/Opus `R128` ReplayGain tags, scans local tracks on-device, and applies true-peak limiting with zero clipping.

</details>

<a id="network-cast"></a>
<details>
<summary><strong>🌐 Network Hi-Fi, UPnP/DLNA Cast & SMBv2/v3</strong></summary>

- **Subsonic / OpenSubsonic (Navidrome, Airsonic, Gonic) & Jellyfin:** Stream lossless libraries straight into Nami's DSP & Direct USB pipeline, sync full remote libraries into SQLite v8, pin tracks offline, and sync favorites bidirectionally.
- **Native Zero-Dep SMBv2/v3 & WebDAV Shares:** Mount Windows/Mac/Linux/NAS shared folders directly (supporting both Guest and NTLMv2 authentication) with an embedded loopback HTTP Range proxy for instant seeking.
- **UPnP / DLNA Cast & MediaRouter:** Discover LAN DLNA renderers automatically via SSDP and cast local lossless audio via Nami's built-in HTTP/1.1 `206 Partial Content` server with full play/pause/seek/volume control.

</details>

<a id="library-indexing"></a>
<details>
<summary><strong>🗂️ Library, SQLite v8, Multi-Format Tagging & Scrobbling</strong></summary>

- **SQLite v8 + FTS5 Instant Search & Background Isolate Scanner:** Sub-millisecond full-text search across titles, artists, albums, composers, and genres with non-blocking isolate scanning.
- **MusicBrainz + Cover Art Archive Auto-Tagger:** One-tap metadata lookup and high-resolution cover art retrieval right inside the Tag Editor.
- **Universal Multi-Format Tag Writer:** Permanently write metadata, embedded artwork, synced lyrics, and ReplayGain tags to **FLAC, MP3, M4A/ALAC/MP4, OGG Vorbis, Opus, WAV, and AIFF**.
- **Power Library Tools:** Physical Folder Browser with Blacklist rules, Duplicate Track Finder (keeps highest-res FLAC), Searchable Chronological Listening History, 5-Star Track Ratings, Track Notes & Named Timestamp Bookmarks, Multi-Disc & `.cue` sheet support, and 10+ sort modes (including Play Count, Rating, BPM, and File Size).
- **Native Last.fm & ListenBrainz Scrobbling:** Full Last.fm mobile session auth + Now Playing + offline retry queue with Android Keystore-encrypted credential storage (`NamiSecureVault`).
- **Smart Radio, Stats & Portable `.nami-backup`:** Offline 3-mode Smart Radio (*For You*, *Deep Cuts*, *Hi-Res*), interactive Listening Stats charts, `.m3u8`/`.pls` import/export, and Android SAF backup/restore.

</details>

<a id="lyrics-ui"></a>
<details>
<summary><strong>🎤 Lyrics Pro, 0ms Real PCM Waveform & 120Hz AMOLED / Light UI</strong></summary>

- **0ms Real Decoded-PCM Waveform Seekbar:** Pre-extracts true audio peaks cached in SQLite so switching tracks renders genuine song waveforms on Frame 0.
- **Interactive Tap-to-Sync Lyrics Editor & Offline Romanizer:** Stamp `[mm:ss.xx]` timestamps in real time, auto-romanize Hindi/Japanese/Korean lyrics offline, render Enhanced `<mm:ss.xx>` word-by-word Karaoke, and persist per-track sync offsets (`±0.1s` / `±0.5s`) in SQLite.
- **120Hz Impeller Motion & Adaptive Themes:** Switch cleanly between **AMOLED Pitch-Black**, **Deep Obsidian**, and **Light / Material You** themes, custom GPU shader backdrops, live FFT visualizer, smooth Mini-Player ↔ Now Playing artwork morph, card-sliding gestures, and **5-language i18n** (English, Hindi, Japanese, Spanish, German).

</details>

<a id="system-integration"></a>
<details>
<summary><strong>🚗 Car Mode, Android Auto, Widgets & OS Integration</strong></summary>

- **Car Mode Driving HUD:** Oversized, high-contrast landscape & portrait driving interface with large accessible touch targets.
- **Android Auto MediaBrowser Tree:** Full in-car browsing across Library, Albums, Artists, Playlists, Smart Playlists (*Most Played*, *Unplayed Gems*, *FLAC Lossless*, *Top Rated 4+★*), and Folders.
- **Deep Android OS Integration:** `"Open With Nami"` (`ACTION_VIEW`) from any file manager, 4 Long-Press Launcher Shortcuts (*Shuffle All*, *Resume Last*, *Search*, *Liked Songs*), native `FileProvider` audio sharing, and crash-proof 4×1 & 2×2 AMOLED Home Widgets.
- **Upgraded Sleep Timer & Queue Power Actions:** Custom minutes, quick `+5m` / `+10m` extend, **Stop After N Tracks**, **Stop at End of Album**, Shake-to-Extend, **Shuffle Up Next Only**, **Deduplicate Queue**, and **Save Queue as Playlist**.

</details>

<a id="streaming"></a>
<details>
<summary><strong>📺 YouTube Pro & Mornye Extensions</strong></summary>

- **YouTube Pro Discover Suite:** Ad-free InnerTube search & playback, SponsorBlock segment skipping, Return YouTube Dislike, Video Chapters, WebVTT/SRT captions, local taste engine, custom playlists, and Multi-Account YouTube Profiles.
- **Mornye `.sflx` Extensions & Local Video Library:** Plug in community `.sflx` catalog extensions with built-in download manager, plus local `.mp4`/`.mkv` video playback.

</details>

---

<a id="formats-tags"></a>
## 🏷️ Supported Formats & Tags

| Category | Supported Standards |
|---|---|
| **Lossless & DSD** | `FLAC` (up to 32-bit / 384 kHz), `DSF` / `DFF` (DSD64 / 128 / 256), `ALAC` (`.m4a`), `WAV`, `AIFF`, `WavPack (.wv)`, `APE` |
| **Lossy Audio** | `MP3`, `AAC` / `M4A`, `OGG Vorbis`, `Opus`, `WMA`, `MKA` |
| **Read & Write Tags** | **FLAC / OGG / Opus:** Vorbis Comments + `METADATA_BLOCK_PICTURE` + `REPLAYGAIN_*` / `R128_TRACK_GAIN`<br/>**MP3 / AIFF:** ID3v2.3 / ID3v2.4 (`TIT2`, `TPE1`, `TPE2`, `TCOM`, `TALB`, `TCON`, `TDRC`, `TRCK`, `TPOS`, `USLT`, `APIC`, `TXXX`)<br/>**M4A / ALAC / MP4:** `ilst` atoms (`©nam`, `©ART`, `aART`, `©alb`, `©gen`, `©day`, `covr`)<br/>**WAV:** `LIST/INFO` metadata chunks |
| **Companion Files** | `.lrc` (Standard & Enhanced `<mm:ss.xx>` Karaoke), `.cue` sheets, `.m3u8` / `.pls`, AutoEQ `.txt`, `.wav` FIR IR, `.nami-backup`, `.sflx` |

---

<a id="installation"></a>
## ⬇️ Installation & Updating

1. Open [**Latest Release (`v9.7.5`)**](https://github.com/Piyush1625/Nami-Music-Releases/releases/latest) and download **`nami-arm64-v8a.apk`**.
2. Install on Android **7.0+** (`arm64-v8a`). *Connect a USB-C DAC/dongle to unlock native C++ Direct USB UAC2 & Native DSD playback.*
3. *(Optional)* Verify your APK integrity against **`SHA256SUMS.txt`**.
4. **Seamless Updates:** All official releases share the same signing key — install right over your existing version to preserve playlists, SQLite library, ratings, lyrics offsets, and EQ profiles.

> ⚠️ **Official Source Only:** Download Nami Music exclusively from [`Piyush1625/Nami-Music-Releases`](https://github.com/Piyush1625/Nami-Music-Releases). Third-party mirrors and repackaged APKs are unauthorized.

---

<a id="android-permissions"></a>
## 🔐 Android Permissions

| Permission | Purpose |
|---|---|
| **Music & Audio (`READ_MEDIA_AUDIO`)** | Scans and plays your local audio library. |
| **Notifications (`POST_NOTIFICATIONS`)** | Powers the persistent media notification card, lockscreen controls, and download progress. |
| **USB Host / DAC** | Enables native C++ Direct USB UAC1/UAC2/DSD streaming, DAC inspection, and unplug pause. |
| **Bluetooth Connect *(Optional, Android 12+)*** | Reads live A2DP hardware codec telemetry (LDAC bitrate, aptX Lossless/HD, LHDC) for Audio Path. |
| **Wi-Fi / Multicast *(Optional)*** | Discovers LAN UPnP/DLNA Cast renderers and connects to local SMBv2/v3, Subsonic, or Jellyfin servers. |
| **All Files Access *(Optional, Android 11+)*** | Required for direct tag writing, sidecar `.lrc`/`.cue` files, and custom folder browsing. |

---

<a id="data-privacy"></a>
## 🛡️ Data & Privacy

- **Zero ads, zero analytics, zero background telemetry.**
- Your SQLite v8 library, ratings, listening history, AutoEQ profiles, and encrypted Last.fm/ListenBrainz/server credentials stay **100% on your device**.
- Network requests occur **only when you explicitly trigger them** (update checks, AutoEQ search, MusicBrainz lookup, scrobbling, LAN Cast/NAS, or YouTube/Mornye streaming).

---

## 💬 Community & Feedback

- 🐛 **Found a bug?** Open a [**Bug Report**](https://github.com/Piyush1625/Nami-Music-Releases/issues/new?template=bug_report.md)
- 💡 **Have a suggestion?** Submit a [**Feature Request**](https://github.com/Piyush1625/Nami-Music-Releases/issues/new?template=feature_request.md)
- 📋 **Full release history:** Read [**CHANGELOG.md**](CHANGELOG.md)

---

<a id="license"></a>
## 📜 License

**Copyright © 2026 Piyush Kumar (`Piyush1625`). All Rights Reserved.**

Nami Music is **closed-source, proprietary software**. Official signed APK builds are free for personal, non-commercial use. Redistribution, re-uploading, modification, reverse engineering, or commercial use without written permission is prohibited. See [`LICENSE`](LICENSE) and [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
