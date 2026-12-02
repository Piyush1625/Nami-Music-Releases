<div align="center">

# Nami Music

**Pitch-Black 120Hz AMOLED Audiophile Music Player for Android**

[![Download Latest APK](https://img.shields.io/github/v/release/Piyush1625/Nami-Music-Releases?label=Download%20Latest%20APK&style=for-the-badge&color=E53935)](https://github.com/Piyush1625/Nami-Music-Releases/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Android%207.0%2B%20(ARM64)-121218?style=for-the-badge&logo=android&logoColor=white)](https://github.com/Piyush1625/Nami-Music-Releases/releases/latest)
[![Engine](https://img.shields.io/badge/Engine-Media3%20%2B%2064--Bit%20DSP-2962FF?style=for-the-badge)](#1-native-audiophile-audio-engine)
[![Privacy](https://img.shields.io/badge/Privacy-Zero%20Tracking-00C853?style=for-the-badge)](#data--privacy)
[![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-000000?style=for-the-badge)](#copyright--license)

*Official APK release hub & issue tracker for **Nami Music**. Source code is private and all rights are reserved.*

</div>

---

<!--
## Screenshots
Drop home.png, now_playing.png, audio_path.png, widgets.png into screenshots/ and re-run nami_public_repo_polish.py:
<table align="center" width="100%">
  <tr>
    <td align="center"><img src="screenshots/home.png" width="100%" alt="Home & Smart Radio" /><br/><sub><b>Home & Smart Radio</b></sub></td>
    <td align="center"><img src="screenshots/now_playing.png" width="100%" alt="Now Playing & Lyrics" /><br/><sub><b>Now Playing & Lyrics</b></sub></td>
    <td align="center"><img src="screenshots/audio_path.png" width="100%" alt="Audio Path & 64-Bit DSP" /><br/><sub><b>Audio Path & 64-Bit DSP</b></sub></td>
    <td align="center"><img src="screenshots/widgets.png" width="100%" alt="AMOLED Home Widgets" /><br/><sub><b>AMOLED Home Widgets</b></sub></td>
  </tr>
</table>
-->

## Download

1. Open the [**Latest Release**](https://github.com/Piyush1625/Nami-Music-Releases/releases/latest) page.
2. Download **`nami-arm64-v8a.apk`** (signed ARM64 release build).
3. Install on any Android 7.0+ (`arm64-v8a`) device *(Android 14+ recommended for Hardware Bit-Perfect USB DAC output)*.
4. *(Optional)* Verify your download against **`SHA256SUMS.txt`** attached to every release.

> **Official Source Warning:** Only download Nami Music from [`Piyush1625/Nami-Music-Releases`](https://github.com/Piyush1625/Nami-Music-Releases). Re-uploading, mirroring, or distributing modified APKs is prohibited.

---

## Complete Feature Showcase (`v4.6.1 Stable`)

### 1. Native Audiophile Audio Engine
* **Unified Jetpack Media3 + FFmpeg Pipeline:** Powered by native AndroidX Media3 (`1.11.1`) paired with the Jellyfin FFmpeg audio decoder (`1.9.0+1`) for rock-solid, low-overhead playback of lossless and lossy audio (**FLAC, ALAC, WAV, AIFF, Opus, OGG, MP3, M4A/AAC**).
* **0 ms Native Gapless Playback:** Preloads the next queued track inside Media3 so live albums and continuous mixes transition seamlessly with zero silence gaps.
* **True Dual-Deck Overlapping Crossfade:** Optional secondary Media3 deck blends outgoing and incoming tracks with equal-power `cos`/`sin` gain curves (configurable 0–8 s) with instant clean silence on pause, stop, or unplug.
* **SoC Hardware Audio Offload:** Optional battery-saving hardware DSP offload for built-in speaker, 3.5 mm, and Bluetooth playback, protected by a 15-second paused-offload watchdog that releases wake-locks cleanly.
* **Playback Controls:** Precision tempo/speed (`0.50x`–`2.00x`), pitch shift (`0.75x`–`1.25x`), stereo L/R balance, configurable double-tap seek intervals, and gentle fade-out **Sleep Timer** (preset minutes or *End of current track*).

---

### 2. 64-Bit Studio DSP & AutoEQ
* **Pure-Kotlin 64-Bit `Double` Precision DSP (`NamiDspAudioProcessor`):** Processes audio internally at 64-bit floating-point precision with zero-copy bit-transparent bypass (`AudioFormat.NOT_SET`) whenever DSP is switched off.
* **10-Band ISO Graphic EQ + 20-Band Parametric AutoEQ:** Built-in audiophile presets (*Hi-Fi Master, Harman IE, IEM Neutral, Studio DF, Vocal Clear, Rock, Bass Boost, Treble Sparkle, Flat*) plus full `.txt` **AutoEQ** import (`GraphicEQ` and arbitrary-frequency `PK` / `LSC` / `HSC` PEQ filters).
* **Per-Device Auto-Switching Audio Profiles:** Save custom EQ, preamp, and crossfade presets per output device (USB DAC, IEMs, Bluetooth headphones, Phone Speaker) and switch automatically whenever you plug or pair.
* **64-Bit BS2B Headphone Crossfeed:** Subtle interaural crossfeed presets engineered to relieve headphone/IEM listening fatigue and open up the soundstage.
* **64-Bit `.wav` FIR Convolver (Impulse Response):** Partitioned FFT convolution engine supporting mono/stereo 16/24/32-bit int and float `.wav` IR files (up to 8,192 taps) with live Wet/Dry mix.
* **Preamp & Soundstage:** Dedicated loudness boost preamp (`0` to `+10 dB`) and optional *Studio* / *Concert* soundstage shaping.

---

### 3. USB DAC Bit-Perfect, UAC2 Hardware & Audio Verification
* **Android 14+ Hardware Bit-Perfect USB DAC Output:** Automatically negotiates `AudioMixerAttributes` (`MIXER_BEHAVIOR_BIT_PERFECT`) at each track's exact sample rate and bit depth—including mid-album sample-rate shifts during gapless playback—and locks `AudioTrack` directly to your USB DAC via `setPreferredDevice()`.
* **Pure-Kotlin UAC1 / UAC2 USB Descriptor Inspector & Hardware Volume:** Reads live USB Audio Class binary descriptors (`VID:PID`, UAC version, max bit depth, discrete hardware sample rates, clock & feature unit IDs) and exposes direct **hardware DAC Feature Unit volume control** when supported.
* **Instant Hardware Unplug Protection:** Automatically pauses local and online playback the instant a USB DAC, 3.5 mm cable, or Bluetooth audio device disconnects—even when the screen is off or the app is in the background.
* **Live Audio Path Inspector:** Interactive signal-chain visualizer displaying source format, decoder (`Media3` vs. `FFmpeg`), DSP/bypass status, negotiated sample rate, PCM word depth, stream bitrate, and honest hardware bit-perfect verdicts.
* **Built-In 4096-Point FFT Spectral Verifier:** Native `MediaCodec` PCM decoder + 4096-point Hann-windowed FFT spectrum graph averaged across 3 track slices to verify genuine Hi-Res/CD lossless FLAC files vs. upsampled lossy transcodes.

---

### 4. Fast Local Library, SQLite FTS5 Search & Tagging
* **WAL-Mode SQLite v4 + FTS5 Instant Search:** Sub-millisecond BM25 full-text search across tracks, artists, albums, genres, and composers (`FTS5` badge) paired with fuzzy subsequence matching (e.g., typing initials like `gd` matches *God Damn*).
* **Smart Folder Scanner & Junk Filter:** Custom scan folders, excluded folders, reactive background folder watchers, short-clip filtering, and automatic filtering of non-music system/app/game `.ogg` junk files.
* **Multi-Disc (`DISCNUMBER`) & `.cue` Sheet Support:** Automatically reads ID3v2 `TPOS`/`TRCK`, FLAC `DISCNUMBER`, and sidecar `.cue` sheets for lossless CD rips, grouping multi-disc albums cleanly under **Disc 1 / Disc 2** headers.
* **Single-Track & Batch Album Tag Editor:** Permanently write **Title, Artist, Album, Genre, Year, Synced Lyrics, and Embedded Cover Art** directly to local `.flac` and `.mp3` files—individually or across an entire album in one tap.
* **Full User-Controlled Artwork:** Strictly preserves your genuine embedded FLAC/MP3/M4A covers and folder art (`cover.jpg`/`folder.jpg`) in persistent storage without silent online overwrites; change any track cover or artist portrait manually from your device gallery or online search whenever you choose.
* **Smart Artist Hub:** Multi-artist splitting (`feat.`, `ft.`, `&`, `,`), automatic duplicate merging (e.g., *A. R. Rahman* & *A.R. Rahman*), alias/merge manager, chronological album timelines, and 6 layout densities (`List`, `2x`, `3x`, `4x`, `5x`, `6x`).
* **Library Filters & Hygiene:** One-tap filter pills for **All, FLAC, Lossless, 24B Hi-Res, >48 kHz, Favorites, Untagged, No Cover, and Duplicates**, plus magnetic A–Z fast-scrolling.

---

### 5. Loudness (LUFS / ReplayGain), Smart Radio & Playlists
* **Native Track & Album LUFS Scanner:** Background `MediaCodec` loudness scanner measuring Integrated LUFS and sample peak across single tracks or your entire library, computing peak-safe `-18.0 LUFS` **Track Gain** and **Album Gain** (`Off / Track / Album` modes) applied inside the 64-bit DSP.
* **3-Mode Offline Smart Radio (Right on Home):**
  * **For You Smart Mix:** Balances play history, 14-day recency, favorites, and automatic early-skip penalty learning.
  * **Deep Cuts / Rediscover:** Surfaces loved tracks you haven't played in 30+ days.
  * **Hi-Res Lossless Radio:** Prioritizes 24-bit and >48 kHz studio masters with artist variety.
* **Playlists, Smart Rule Mixes & Full Collection Queueing:** Custom playlists with 4-cover collage art, drag-to-reorder & swipe-to-remove Queue sheet (auto-scrolled to the active track), full-album & full-artist queueing on **Play All / Shuffle**, Smart Rule playlists, and **`.m3u8` export / auto-sync**.
* **Listening Statistics & Charts:** Interactive donut charts, 7-day listening bar graph, 28-day activity heatmap, listening streaks, top played tracks/artists, format breakdown (`24-Bit FLAC / 16-Bit / ALAC / Lossy`), and release-era analytics.

---

### 6. 120Hz AMOLED UI, Gestures & Synced / Karaoke Lyrics
* **Locked 120Hz Fluidity & Pitch-Black AMOLED:** Automatic high-refresh-rate display mode selection, pitch-black `#000000` AMOLED theme, dynamic cover-art auto-coloring, custom 2D HSV accent picker, and zero-overlap floating sheets across every screen.
* **Zero-Flicker Expandable Player:** 1:1 finger-tracked Mini-Player ↔ Now Playing spring morphing, real audio-envelope waveform scrubber with live timestamp preview tooltip, and horizontal swipe-to-skip cover art.
* **Audio-Reactive 120Hz GLSL Aurora Backdrop & Mini-Spectrum:** Optional GPU fragment shader backdrop and 5-band live Mini-Spectrum visualizer driven directly by real-time bass/mid/treble DSP energy.
* **Time-of-Day Audiophile Vibes:** Real-clock rotating Home headers (*"Lights low. Volume up"*, *"Clock out. Tune in"*, *"No sleep? No skips"*, *"Late night sessions"*) with customizable Home shelves and optional profile name/photo.
* **Dual-Mode Synced & Word-Timed Karaoke Lyrics:**
  * **Enhanced Karaoke View:** Progressive word-by-word highlighting for `<mm:ss.xx>` Enhanced LRC files with live Mini-Spectrum header.
  * **Smooth Synced View:** Active line stays 100% sharp while inactive lines softly blur, instant auto-scroll to the active line on open, tap-to-seek, double-tap cover art to toggle lyrics, ±0.5 s live sync offset, sidecar `.lrc` import/export, and built-in LRC editor.
* **Tactile Gestures:** Swipe track rows right/left to queue *Play Next* or preview track details, pull-to-refresh library verification, and hold the Tracks Shuffle button to locate the currently playing song.

---

### 7. Android System Integration & Home Screen Widgets
* **Android 13–16 Media Notification Card:** Full album artwork, live wavy seekbar, Previous / Play-Pause / Next, plus **Heart (Like/Unlike)** and **Cross (Stop & Dismiss)** controls synchronized bidirectionally with the app.
* **Native `MediaLibraryService`:** Exposes your Favorites, Hi-Res 24-Bit, Recently Added, Albums, and Artists tree directly to **Android Auto, WearOS, SystemUI, and Bluetooth browsers**.
* **Two Native AMOLED Home Screen Widgets:**
  * **Nami Music Bar (4×1):** Matte translucent AMOLED pill with rounded album art, live ticking song timer (`Chronometer`) + duration, bottom progress bar, frosted skip pills, and high-contrast Play/Pause button.
  * **Nami Square (2×2):** Minimalist rounded-square widget with 1-tap toggle between **Full-Bleed Album Cover** (edge-tap Prev/Play/Next, soft paused scrim, live timer + progress) and **Track Details Card** (thumbnail, title, artist-album, live timer & transport controls).

---

### 8. Online Playback, Scrobbling, Backup & Diagnostics
* **Unified YouTube & Extensions Hub:** Account-free YouTube Music & Video playback (adaptive HLS/DASH via Media3, docked mini-player & draggable floating PiP, SponsorBlock auto-skip, chapters, Return YouTube Dislike, offline chunk cache, and audio/video downloads) plus modular Mornye catalog extensions.
* **ListenBrainz Auto-Scrobbling:** Automatic "Playing Now" and track scrobbling with an offline queue that syncs once back online.
* **Portable `.nami-backup` Archive & Debug Diagnostics:** One-tap backup/restore of playlists, favorites, EQ/AutoEQ profiles, per-device profiles, artist aliases, and settings; plus 1-tap sanitized **Debug Bundle** export to `/Download/nami_debug_bundle.txt`.
* **Built-In Official Release Updater:** Checks `Piyush1625/Nami-Music-Releases` directly for new signed ARM64 APK releases.

---

## Supported Audio Formats & Metadata Tags

| Category | Supported Formats & Standards |
|---|---|
| **Lossless Audio** | `FLAC` (up to 32-bit / 384 kHz), `ALAC` (`.m4a`), `WAV`, `AIFF` |
| **Lossy Audio** | `MP3`, `AAC` / `M4A`, `OGG Vorbis`, `Opus` |
| **Audio Metadata Tags** | **FLAC Vorbis Comments** (`TITLE`, `ARTIST`, `ALBUMARTIST`, `PERFORMER`, `ALBUM`, `GENRE`, `DATE`/`YEAR`, `TRACKNUMBER`, `DISCNUMBER`, `LYRICS`/`UNSYNCEDLYRICS`, `METADATA_BLOCK_PICTURE`, Picture Block 6) · **ID3v2.3 / v2.4** (`TIT2`, `TPE1`, `TPE2`, `TALB`, `TCON`, `TYER`/`TDRC`, `TRCK`, `TPOS`, `USLT`, `APIC`) · **MP4/M4A Atoms** (`©nam`, `©ART`, `aART`, `©alb`, `©gen`, `©day`, `covr`) |
| **Sidecar & Companion Files** | `.lrc` (Standard & Enhanced `<mm:ss.xx>` Word-Timed Karaoke), `.cue` (CD Rip Cue Sheets), `.m3u8` (UTF-8 Playlists), `.txt` (AutoEQ GraphicEQ & Parametric PEQ), `.wav` (FIR Convolver Impulse Responses), `.nami-backup` (Portable Settings & Library Archive) |

---

## Data & Privacy

Nami Music is built as a **100% local-first, privacy-respecting** player:

* **Zero ads, zero analytics, zero background tracking.**
* All library indexes (SQLite), play history, listening statistics, AutoEQ profiles, and exported debug logs stay **strictly on your device**.
* Network access happens **only when you explicitly trigger it** (checking for official GitHub APK updates, optional ListenBrainz scrobbling, online playback, or manual cover/lyrics lookup).

---

## Permissions & Compatibility FAQ

| Permission | Why Nami Needs It |
|---|---|
| **Music & Audio** (`READ_MEDIA_AUDIO`) | Scans and plays your local FLAC, ALAC, WAV, MP3, M4A, and Opus library. |
| **Notifications** (`POST_NOTIFICATIONS`) | Displays the Android 13–16 media playback card with artwork, Heart, Stop, and transport controls. |
| **USB Host / DAC Access** | Detects external UAC1/UAC2 USB DACs for bit-perfect rate matching, hardware volume, and instant unplug pause. |
| **All Files Access** *(Optional, Android 11+)* | Enables direct tag & embedded cover writing, sidecar `.lrc`/`.cue` reading, and custom folder scanning. |

* **Supported Devices:** Android 7.0+ (ARM64 / `arm64-v8a`). Android 14+ unlocks native `AudioMixerAttributes` bit-perfect USB DAC output.
* **Updating Safely:** New releases are signed with the same persistent release key—simply install the newer APK over your existing installation to keep all playlists, stats, and settings intact.

---

## Feedback, Bug Reports & Feature Requests

* **Found a bug?** Open a [**Bug Report**](https://github.com/Piyush1625/Nami-Music-Releases/issues/new?template=bug_report.md).
* **Have an idea?** Submit a [**Feature Request**](https://github.com/Piyush1625/Nami-Music-Releases/issues/new?template=feature_request.md) or join [**Discussions**](https://github.com/Piyush1625/Nami-Music-Releases/discussions).

---

## Copyright & License

**Copyright © 2026 Piyush Kumar (`Piyush1625`). All Rights Reserved.**

Nami Music is **closed-source, proprietary software**. All copyrights, intellectual property, source code, UI/UX design, audio DSP code, and branding belong exclusively to Piyush Kumar. Official APK releases are provided strictly for personal, non-commercial use. See [`LICENSE`](LICENSE) and [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) for full terms.
