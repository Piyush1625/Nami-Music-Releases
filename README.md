<div align="center">

# 🎵 Nami Music

**Pitch-Black 120Hz AMOLED Audiophile Music Player for Android** ⚡🎧

[![Download Latest APK](https://img.shields.io/github/v/release/Piyush1625/Nami-Music-Releases?label=Download%20APK&style=for-the-badge&color=E53935)](https://github.com/Piyush1625/Nami-Music-Releases/releases/latest)
[![Platform](https://img.shields.io/badge/Android-7.0%2B%20(ARM64)-121218?style=for-the-badge&logo=android&logoColor=white)](#installation)
[![Engine](https://img.shields.io/badge/Engine-Media3%20%2B%2064--Bit%20DSP-2962FF?style=for-the-badge)](#sound-dsp)
[![Privacy](https://img.shields.io/badge/Privacy-Zero%20Tracking-00C853?style=for-the-badge)](#data-privacy)
[![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-000000?style=for-the-badge)](#license)

Don't forget to ⭐ **star the repo** if you love high-res audio!

</div>

---

<a id="intro"></a>
## 👋 Intro

**Nami Music** is a fast, pitch-black AMOLED audiophile player built for Android — powered by native **Jetpack Media3 + FFmpeg**, a **64-bit studio DSP**, **Android 14+ Bit-Perfect USB DAC** output, and locked **120Hz** animations.

[![⬇️ Download](https://img.shields.io/badge/⬇️%20Download-Latest%20APK-E53935?style=flat-square)](https://github.com/Piyush1625/Nami-Music-Releases/releases/latest)
[![📋 Changelog](https://img.shields.io/badge/📋%20Changelog-v4.6.1-1E1E2E?style=flat-square)](CHANGELOG.md)
[![🐛 Bug Report](https://img.shields.io/badge/🐛%20Report%20Bug-Issues-1E1E2E?style=flat-square)](https://github.com/Piyush1625/Nami-Music-Releases/issues/new?template=bug_report.md)
[![💬 Discussions](https://img.shields.io/badge/💬%20Community-Discussions-1E1E2E?style=flat-square)](https://github.com/Piyush1625/Nami-Music-Releases/discussions)

---

<a id="sections"></a>
## 🧭 Sections

* [🎉 Features](#features)
  * [🗂️ Library & Indexing](#library-indexing)
  * [✨ Look & Feel](#look-feel)
  * [🔊 Sound & 64-Bit DSP](#sound-dsp)
  * [🔌 USB DAC & Audio Verification](#usb-dac)
  * [🎤 Synced & Karaoke Lyrics](#lyrics)
  * [📡 Streaming & Online](#streaming)
  * [📱 System Integration & Widgets](#system-integration)
  * [🧠 Smart Radio, Stats & Backup](#others)
* [🏷️ Supported Formats & Tags](#formats-tags)
* [📸 Screenshots](#screenshots)
* [⬇️ Installation](#installation)
  * [🔐 Android Permissions](#android-permissions)
* [🛡️ Data & Privacy](#data-privacy)
* [💬 Community & Feedback](#community)
* [📜 LICENSE](#license)

---

<a id="features"></a>
## 🎉 Features

Everything you expect from a flagship music player, plus the audiophile extras below *(tap any section to expand/collapse)*:

<a id="library-indexing"></a>
<details open>
<summary><strong>🗂️ Library & Indexing</strong></summary>

* ⚡ **SQLite v4 + FTS5 Instant Search:** Sub-millisecond full-text BM25 search + fuzzy initials matching (e.g. `gd` → *God Damn*).
* 🏷️ **Tag & Batch Album Editor:** Permanently write tags, lyrics & covers into `.flac`/`.mp3` files — per song or whole album at once.
* 💿 **Multi-Disc & `.cue` Sheets:** Reads `DISCNUMBER` / `TPOS` & sidecar `.cue` files, grouping multi-disc albums into **Disc 1 / Disc 2**.
* 🎨 **100% User-Controlled Artwork:** Keeps genuine embedded FLAC covers untouched — swap track or artist photos manually anytime.
* 🤝 **Smart Artist Hub:** Multi-artist splitting (`feat.`, `&`, `,`), auto-merging duplicates (*A. R. Rahman* / *A.R. Rahman*), and `List` → `6x` grid views.
* 🧹 **Clean Folder Scanner:** Custom scan/exclude folders, reactive folder watchers, short-clip filter & automatic junk `.ogg` filtering.
* 🔍 **Quick Filters & Queueing:** 1-tap pills (*FLAC, Lossless, 24B, >48kHz, Favorites, Untagged, No Cover, Duplicates*) + full-artist/album shuffle queues.

</details>

<a id="look-feel"></a>
<details open>
<summary><strong>✨ Look & Feel</strong></summary>

* 🖤 **Pitch-Black 120Hz AMOLED:** Locked high-refresh motion, dynamic cover-art auto-coloring & custom 2D HSV hue picker.
* 🌊 **Zero-Flicker Expandable Player:** 1:1 finger-tracked Mini-Player ↔ Now Playing spring morphing + real waveform scrubber with timestamp tooltip.
* 🌌 **120Hz GLSL Aurora & Mini-Spectrum:** Audio-reactive GPU Aurora shader backdrop & 5-band live DSP energy spectrum bar.
* 🌙 **Time-of-Day Vibe Headers:** Real-clock Home phrases (*"Lights low. Volume up"*, *"Clock out. Tune in"*, *"No sleep? No skips"*) + customizable shelves.
* 👆 **Tactile Gestures:** Swipe rows to queue *Play Next* or preview info, swipe cover art to skip, pull-to-refresh & floating zero-overlap sheets.

</details>

<a id="sound-dsp"></a>
<details open>
<summary><strong>🔊 Sound & 64-Bit DSP</strong></summary>

* 🚀 **Unified Jetpack Media3 + FFmpeg Engine:** Native lossless playback (`FLAC, ALAC, WAV, AIFF, Opus, OGG, MP3, M4A`) with **0 ms gapless** preloading.
* 🎚️ **64-Bit Double-Precision DSP:** Zero-copy bit-transparent bypass when off; 10-band ISO EQ + **20-band Parametric AutoEQ** (`.txt` import).
* 🎧 **Per-Device Audio Profiles:** Automatically switches EQ, preamp & crossfade when switching between USB DAC, IEMs, Bluetooth & Speaker.
* 🌀 **BS2B Crossfeed & `.wav` FIR Convolver:** 64-bit headphone crossfeed + partitioned FFT impulse-response convolver (up to 8,192 taps) with Wet/Dry mix.
* 🔀 **True Dual-Deck Crossfade:** Equal-power `cos`/`sin` overlapping fades (0–8 s) between tracks.
* 📊 **Native LUFS / ReplayGain:** Single-track & background batch `-18 LUFS` scanner with peak-safe **Off / Track / Album** gain + SoC Audio Offload.
* ⏱️ **Playback Controls:** Tempo (`0.5x–2.0x`), pitch (`0.75x–1.25x`), stereo balance, double-tap seek & fade-out **Sleep Timer**.

</details>

<a id="usb-dac"></a>
<details>
<summary><strong>🔌 USB DAC & Audio Verification</strong></summary>

* 🎯 **Android 14+ Bit-Perfect USB DAC:** Negotiates `MIXER_BEHAVIOR_BIT_PERFECT` at exact track sample rate/depth (even across gapless rate changes).
* 🔧 **UAC1 / UAC2 Hardware Control:** Live USB descriptor inspector (`VID:PID`, discrete hardware rates, bit depth) + direct **DAC hardware volume**.
* 🛑 **Instant Unplug Pause:** Immediately pauses playback on USB DAC, 3.5 mm, or Bluetooth disconnect — even with the screen off.
* 🔬 **Audio Path & 4096-pt FFT Verifier:** Live signal-chain inspector + native Hann-windowed FFT spectrogram to spot real Hi-Res vs. lossy transcodes.

</details>

<a id="lyrics"></a>
<details>
<summary><strong>🎤 Synced & Karaoke Lyrics</strong></summary>

* 🌟 **Dual Lyrics Engine:** Switch between **Enhanced Word-Timed Karaoke** (`<mm:ss.xx>` progressive word glow) and **Smooth Synced Lyrics** (sharp active line + softly blurred inactive lines).
* 🎯 **Smart Controls:** Instant auto-scroll on open, tap-to-seek, double-tap cover art to toggle, live ±0.5 s sync shift, sidecar `.lrc` support & built-in LRC editor.

</details>

<a id="streaming"></a>
<details>
<summary><strong>📡 Streaming & Online</strong></summary>

* ▶️ **YouTube Music & Video Hub:** Account-free HLS/DASH Media3 playback, docked mini-player & draggable PiP, SponsorBlock auto-skip, chapters, Return YouTube Dislike, offline audio cache & downloads.
* 🧩 **Mornye Extensions & ListenBrainz:** Modular catalog extensions + automatic ListenBrainz scrobbling with offline retry queue.

</details>

<a id="system-integration"></a>
<details>
<summary><strong>📱 System Integration & Widgets</strong></summary>

* 🔔 **Android 13–16 Media Card:** Full album art, wavy seekbar, transport controls, bidirectional **Heart (Like)** & **Cross (Stop)** buttons.
* 🚗 **Native `MediaLibraryService`:** Browse Favorites, Hi-Res 24-Bit, Recently Added, Albums & Artists on **Android Auto, WearOS & Bluetooth**.
* 🧱 **Two Native AMOLED Widgets:**
  * **4×1 Bar Widget:** Rounded art, live ticking song timer, progress bar & crisp Play/Skip pills.
  * **2×2 Square Widget:** 1-tap flip between full-bleed rounded album cover (with edge-tap skip & paused scrim) and matte Track Details card.

</details>

<a id="others"></a>
<details>
<summary><strong>🧠 Smart Radio, Stats & Backup</strong></summary>

* 📻 **3-Mode Offline Smart Radio (on Home):** *For You* (play history + recency + skip learning), *Deep Cuts* (30+ days unplayed) & *Hi-Res Radio*.
* 📈 **Listening Stats & Charts:** Donut charts, 7-day bar graph, 28-day heatmap, listening streaks, format split & release-era breakdown.
* 🎒 **Portable `.nami-backup` & `.m3u8`:** 1-tap backup/restore of playlists, favorites, AutoEQ/device profiles & settings, plus `.m3u8` playlist export and sanitized Debug Bundle export.
* 🔄 **Built-In Updater:** Checks this official repo for new signed ARM64 APK releases.

</details>

---

<a id="formats-tags"></a>
## 🏷️ Supported Formats & Tags

| Type | Supported Standards |
|---|---|
| 🎵 **Lossless Audio** | `FLAC` (up to 32-bit / 384 kHz), `ALAC` (`.m4a`), `WAV`, `AIFF` |
| 🎧 **Lossy Audio** | `MP3`, `AAC` / `M4A`, `OGG Vorbis`, `Opus` |
| 🏷️ **Embedded Tags** | **FLAC Vorbis:** `TITLE`, `ARTIST`, `ALBUMARTIST`, `PERFORMER`, `ALBUM`, `GENRE`, `DATE`/`YEAR`, `TRACKNUMBER`, `DISCNUMBER`, `LYRICS`, `METADATA_BLOCK_PICTURE`, Picture Block 6<br/>**ID3v2.3/v2.4:** `TIT2`, `TPE1`, `TPE2`, `TALB`, `TCON`, `TYER`/`TDRC`, `TRCK`, `TPOS`, `USLT`, `APIC`<br/>**MP4/M4A:** `©nam`, `©ART`, `aART`, `©alb`, `©gen`, `©day`, `covr` |
| 📄 **Companion Files** | `.lrc` (Standard & `<mm:ss.xx>` Karaoke), `.cue`, `.m3u8`, `.txt` (AutoEQ), `.wav` (FIR IR), `.nami-backup` |

---

<a id="screenshots"></a>
## 📸 Screenshots

> 📸 *Screenshots coming soon!* Drop `home.png`, `now_playing.png`, `audio_path.png`, and `widgets.png` into `screenshots/` and re-run `nami_public_repo_polish.py` to render the live 4-column showcase here.

---

<a id="installation"></a>
## ⬇️ Installation

1. Open [**Latest Release**](https://github.com/Piyush1625/Nami-Music-Releases/releases/latest) and download **`nami-arm64-v8a.apk`**.
2. Install on Android **7.0+** (`arm64-v8a`) — *Android 14+ unlocks hardware bit-perfect USB DAC output*.
3. *(Optional)* Verify your APK checksum against **`SHA256SUMS.txt`**.
4. **Updating:** Releases share the same signing key — install right over your existing version to keep all playlists, stats & EQ profiles.

> ⚠️ **Official Source Only:** Download Nami Music exclusively from [`Piyush1625/Nami-Music-Releases`](https://github.com/Piyush1625/Nami-Music-Releases). Mirrors and modified APKs are unauthorized.

<a id="android-permissions"></a>
### 🔐 Android Permissions

| Permission | Purpose |
|---|---|
| 🎵 **Music & Audio** (`READ_MEDIA_AUDIO`) | Scans and plays your local music library. |
| 🔔 **Notifications** (`POST_NOTIFICATIONS`) | Powers the media notification card (artwork, Heart, Stop & controls). |
| 🔌 **USB Host / DAC** | Enables UAC1/UAC2 DAC inspection, bit-perfect routing & unplug pause. |
| 📂 **All Files Access** *(Optional, Android 11+)* | Direct `.flac`/`.mp3` tag writing, sidecar `.lrc`/`.cue` files & custom folders. |

---

<a id="data-privacy"></a>
## 🛡️ Data & Privacy

* 🚫 **Zero ads, zero analytics, zero background tracking.**
* 📱 Your SQLite library, play history, stats, AutoEQ profiles, and debug logs stay **100% on your device**.
* 🌐 Network requests happen **only when you trigger them** (update checks, optional ListenBrainz, online streaming, or manual artwork/lyrics search).

---

<a id="community"></a>
## 💬 Community & Feedback

* 🐛 **Found a bug?** Open a [**Bug Report**](https://github.com/Piyush1625/Nami-Music-Releases/issues/new?template=bug_report.md)
* 💡 **Have an idea?** Post a [**Feature Request**](https://github.com/Piyush1625/Nami-Music-Releases/issues/new?template=feature_request.md)
* 💬 **Chat & EQ setups:** Join [**Discussions**](https://github.com/Piyush1625/Nami-Music-Releases/discussions)

---

<a id="license"></a>
## 📜 LICENSE

**Copyright © 2026 Piyush Kumar (`Piyush1625`). All Rights Reserved.**

Nami Music is **closed-source, proprietary software**. Official APK builds are free for personal, non-commercial use. Redistribution, re-uploading, modification, reverse engineering, or commercial use without written permission is prohibited. See [`LICENSE`](LICENSE) and [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
