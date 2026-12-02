<div align="center">

# 🎵 Nami Music

**Pitch-Black 120Hz AMOLED Audiophile Music Player for Android** ⚡🎧

[![Download Latest APK](https://img.shields.io/github/v/release/Piyush1625/Nami-Music-Releases?label=Download%20APK&style=for-the-badge&color=E53935)](https://github.com/Piyush1625/Nami-Music-Releases/releases/latest)
[![Platform](https://img.shields.io/badge/Android-7.0%2B%20(ARM64)-121218?style=for-the-badge&logo=android&logoColor=white)](#installation)
[![Engine](https://img.shields.io/badge/Engine-Media3%20%2B%2064--Bit%20DSP-2962FF?style=for-the-badge)](#sound-dsp)
[![Privacy](https://img.shields.io/badge/Privacy-Zero%20Tracking-00C853?style=for-the-badge)](#data-privacy)
[![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-000000?style=for-the-badge)](#license)

Don't forget to ⭐ **star the repo** if you enjoy Nami Music!

</div>

---

<a id="intro"></a>
## 👋 Intro

**Nami Music** is a pitch-black 120Hz AMOLED audiophile player created by **Piyush Kumar (`Piyush1625`)** — combining a native **Jetpack Media3 + FFmpeg** audio engine, **64-bit studio DSP**, **Android 14+ Bit-Perfect USB DAC** output, and a fast offline library with zero bloat or tracking.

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

Everything you expect from a modern flagship music player, plus the audiophile extras below *(tap any category to expand/collapse)*:

<a id="library-indexing"></a>
<details open>
<summary><strong>🗂️ Library & Indexing</strong></summary>

* ⚡ **SQLite v4 + FTS5 Instant Search:** Indexes your whole library in WAL-mode SQLite for instant BM25 full-text search across titles, artists, albums, and genres, paired with smart initials matching (e.g. typing `pk` finds *Piyush Kumar*).
* 🏷️ **Single-Track & Batch Album Tag Editor:** Edit and permanently write titles, artists, albums, genres, years, synced lyrics, and embedded artwork directly into local `.flac` and `.mp3` files—either one song at a time or across an entire album in one tap.
* 💿 **Multi-Disc & `.cue` Sheet Support:** Automatically reads `DISCNUMBER` / `TPOS` tags and sidecar `.cue` sheets from lossless CD rips, sorting multi-disc albums cleanly under **Disc 1 / Disc 2** headers.
* 🎨 **100% User-Controlled Artwork:** Preserves your genuine embedded FLAC/MP3/M4A covers and folder images (`cover.jpg`) in persistent storage with zero silent online overwrites—swap any song cover or artist portrait manually whenever you choose.
* 🤝 **Smart Artist Hub:** Splits multi-artist tags cleanly (`feat.`, `ft.`, `&`, `,`), automatically merges spaced-dot/case duplicates (e.g. *P. Kumar* and *P.Kumar*), supports custom artist aliases, and switches between `List` and `2x`–`6x` grid views.
* 🧹 **Clean Folder Scanner & Junk Filter:** Choose exact scan/exclude folders with live background folder watching, short-clip filtering, and automatic blocking of non-music system/app/game `.ogg` files.
* 🔍 **Instant Filters & Full-Collection Queueing:** Filter tracks in 1 tap (*FLAC, Lossless, 24B, >48kHz, Favorites, Untagged, No Cover, Duplicates*), scrub with a magnetic A–Z bar, and queue every song when hitting **Play All** or **Shuffle** on any artist, album, or playlist.

</details>

<a id="look-feel"></a>
<details open>
<summary><strong>✨ Look & Feel</strong></summary>

* 🖤 **Pitch-Black 120Hz AMOLED Design:** Locks to your display's highest refresh rate with true `#000000` AMOLED blacks, dynamic cover-art auto-coloring, and a custom 2D HSV hue picker for any accent color.
* 🌊 **Zero-Flicker Expandable Player:** Finger-tracked 1:1 spring morphing between the Mini-Player and Now Playing screen, plus a real audio-envelope waveform scrubber with a live timestamp preview tooltip.
* 🌌 **120Hz GLSL Aurora & Mini-Spectrum:** Optional GPU fragment shader backdrop and 5-band live Mini-Spectrum visualizer that react smoothly in real time to bass, mid, and treble DSP energy.
* 🌙 **Time-of-Day Audiophile Vibes:** Real-clock rotating Home headers (*"Lights low. Volume up"*, *"Clock out. Tune in"*, *"No sleep? No skips"*, *"Late night sessions"*) with customizable Home shelves and an optional personal profile badge.
* 👆 **Tactile Gestures & Zero-Overlap Sheets:** Swipe any track row to queue *Play Next* or inspect track details, swipe cover art to skip tracks, pull to refresh, and enjoy floating rounded sheets that never hide behind the Mini-Player or navigation bar.

</details>

<a id="sound-dsp"></a>
<details open>
<summary><strong>🔊 Sound & 64-Bit DSP</strong></summary>

* 🚀 **Unified Jetpack Media3 + FFmpeg Engine:** Plays lossless and lossy audio (`FLAC, ALAC, WAV, AIFF, Opus, OGG, MP3, M4A`) natively with **0 ms gapless** preloading so live albums and mixes never break flow.
* 🎚️ **64-Bit Double-Precision DSP:** Processes EQ and effects internally in 64-bit `Double` precision—and engages true zero-copy bit-transparent bypass (`AudioFormat.NOT_SET`) whenever DSP is off.
* 📈 **10-Band ISO EQ & 20-Band Parametric AutoEQ:** Comes with tuned presets (*Hi-Fi Master, Harman IE, IEM Neutral, Studio DF, Vocal Clear* & more) plus full `.txt` **AutoEQ** import (`GraphicEQ` and arbitrary-frequency `PK`/`LSC`/`HSC` PEQ bands).
* 🎧 **Per-Device Auto-Switching Profiles:** Save separate EQ, preamp, and crossfade settings for each USB DAC, IEM, Bluetooth pair, or Phone Speaker—Nami switches profiles automatically the moment you connect.
* 🌀 **BS2B Crossfeed & `.wav` FIR Convolver:** Built-in 64-bit headphone crossfeed reduces IEM fatigue, while the partitioned FFT convolver loads stereo/mono `.wav` impulse responses (up to 8,192 taps) with adjustable Wet/Dry mix.
* 🔀 **True Dual-Deck Crossfade:** Uses a secondary Media3 deck with equal-power `cos`/`sin` gain curves (0–8 s) so outgoing and incoming tracks genuinely overlap smoothly without abrupt drops.
* 📊 **Native LUFS / ReplayGain & Offload:** Single-track and background batch `-18 LUFS` scanner computes peak-safe **Track** and **Album** ReplayGain inside the 64-bit DSP, plus optional SoC Hardware Audio Offload to save battery.
* ⏱️ **Fine Playback Controls:** Adjust tempo (`0.5x–2.0x`), pitch (`0.75x–1.25x`), stereo L/R balance, double-tap seek duration, and a gentle fade-out **Sleep Timer** (minutes or *End of current track*).

</details>

<a id="usb-dac"></a>
<details>
<summary><strong>🔌 USB DAC & Audio Verification</strong></summary>

* 🎯 **Android 14+ Bit-Perfect USB DAC Output:** Negotiates Android's `MIXER_BEHAVIOR_BIT_PERFECT` audio path at each song's exact sample rate and bit depth—even re-negotiating mid-album on gapless rate shifts—and locks output directly to your USB DAC.
* 🔧 **UAC1 / UAC2 Hardware Inspector & Volume:** Reads live USB Audio Class descriptors (`VID:PID`, UAC version, max bit depth, discrete hardware sample rates) and provides direct **hardware DAC volume control** when exposed by your DAC.
* 🛑 **Instant Hardware Unplug Protection:** Immediately pauses playback the millisecond a USB DAC, 3.5 mm cable, or Bluetooth device disconnects—even while locked or running in the background.
* 🔬 **Live Audio Path & 4096-pt FFT Spectral Verifier:** Inspect your exact active signal chain (source format, decoder, DSP status, output rate & bit-perfect verdict) and run a native 4096-point Hann FFT scan to verify genuine Hi-Res FLACs vs. upsampled lossy files.

</details>

<a id="lyrics"></a>
<details>
<summary><strong>🎤 Synced & Karaoke Lyrics</strong></summary>

* 🌟 **Dual Lyrics Engine (Karaoke + Smooth):** Automatically lights up **Enhanced Word-Timed Karaoke** (`<mm:ss.xx>` progressive word glow + live Mini-Spectrum) when available, or lets you toggle **Smooth Synced Lyrics** with a razor-sharp active line and softly blurred inactive lines.
* 🎯 **Effortless Sync & Editing:** Jumps directly to the playing line on open, supports tap-to-seek, double-tap cover art to toggle lyrics, live ±0.5 s timestamp shifting, embedded & sidecar `.lrc` files, and a built-in LRC editor.

</details>

<a id="streaming"></a>
<details>
<summary><strong>📡 Streaming & Online</strong></summary>

* ▶️ **Unified YouTube Music & Video Hub:** Account-free HLS/DASH Media3 playback with a docked mini-player and draggable floating PiP, SponsorBlock auto-skip, video chapters, Return YouTube Dislike, offline chunk caching, and audio/video downloads.
* 🧩 **Mornye Extensions & ListenBrainz Scrobbling:** Supports modular catalog extensions plus automatic ListenBrainz "Playing Now" and play scrobbling with an offline retry queue.

</details>

<a id="system-integration"></a>
<details>
<summary><strong>📱 System Integration & Widgets</strong></summary>

* 🔔 **Android 13–16 Media Notification Card:** Displays full album cover art, live wavy seekbar, transport buttons, plus bidirectional **Heart (Like/Unlike)** and **Cross (Stop & Dismiss)** controls.
* 🚗 **Native `MediaLibraryService`:** Exposes your Favorites, Hi-Res 24-Bit, Recently Added, Albums, and Artists tree directly to **Android Auto, WearOS, SystemUI, and Bluetooth browsers**.
* 🧱 **Two Native AMOLED Home Screen Widgets:**
  * **4×1 Bar Widget:** Translucent matte pill with rounded cover art, live ticking song timer (`Chronometer`) + duration, bottom progress bar, frosted skip buttons, and a crisp Play/Pause circle.
  * **2×2 Square Widget:** Minimalist rounded square with 1-tap toggle between **Full-Bleed Album Cover** (edge-tap Prev/Play/Next, soft paused scrim & live timer) and a dark **Track Details Card**.

</details>

<a id="others"></a>
<details>
<summary><strong>🧠 Smart Radio, Stats & Backup</strong></summary>

* 📻 **3-Mode Offline Smart Radio (Right on Home):** Launch *For You* (balances play history, 14-day recency, favorites & skip-learning), *Deep Cuts* (loved tracks unplayed for 30+ days), or *Hi-Res Radio* (24-bit / >48 kHz studio masters) in one tap.
* 📈 **Listening Statistics & Charts:** Explore interactive donut charts, a 7-day listening bar graph, 28-day activity heatmap, listening streaks, format share (`24-Bit FLAC / 16-Bit / ALAC / Lossy`), and release-era breakdowns.
* 🎒 **Portable `.nami-backup`, `.m3u8` & Debug Bundle:** Back up and restore playlists, favorites, AutoEQ/device profiles, artist aliases, and settings in one `.nami-backup` file, export `.m3u8` playlists, or save a sanitized diagnostics bundle to `/Download`.
* 🔄 **Built-In Official Updater:** Checks `Piyush1625/Nami-Music-Releases` directly for new signed ARM64 APK releases.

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
