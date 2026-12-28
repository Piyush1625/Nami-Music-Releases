# Changelog

## v9.7.69 Stable — Phase 1–3 Unified Overhaul: Zero-MediaKit Engine, Android 17 Guards, 64-Band PCM FFT, LUFS/DR14, Mastering Tube/M-S, Target Sim, Bottom-Docked Multi-Queue, Chromecast & Story PNG Cards

### Phase 1 — Foundation, Stability & Modular Architecture
- **Zero Legacy `media_kit` Footprint:** Retired all legacy `MediaKit` / `NamiNativePlatformShim` / `libmpv` shims and ProGuard keep rules in favor of `NamiUnifiedEngine` + native Media3 & C++ `libnami_usb_audio.so`.
- **Modular Shell Slices & Unified `NamiTrackNavigation`:** Extracted cold-boot hydration (`nami_cold_boot_cache.dart`), incoming OS intent routing (`nami_intent_router_ext.dart`), and unified Artist/Album/Library navigation (`nami_track_navigation.dart`).
- **Android 17 LAN / Nearby Wi-Fi / Bluetooth Runtime Guards (`NamiAndroid17OsGuards`):** Dynamic runtime protection for Android 17 `ACCESS_LOCAL_NETWORK`, Android 13+ `NEARBY_WIFI_DEVICES`, and Android 12+ `BLUETOOTH_CONNECT`.

### Phase 2 — Audiophile Core, Studio Metering & Smart Blend
- **C++ Direct USB Endpoint Stall Self-Healing & Hot-Plug Auto-Resume:** Automatic `USBDEVFS_CLEAR_HALT` URB recovery on `EPIPE`/`EPROTO`/`ETIME` stalls plus optional USB DAC hot-plug auto-resume.
- **Per-DAC Clock-Lock Reconfiguration Delay (`0–500 ms`) & Allowed Sample Rates Whitelist:** Configurable per-DAC hardware clock policy (`44.1 – 384 kHz`) paired with the 16-tap Kaiser sinc resampler.
- **Real 64-Band Lock-Free PCM FFT Spectrum & Live EBU R128 LUFS / TT-DR14 Meter:** 512-point Hann-windowed radix-2 FFT tap inside `NamiDspAudioProcessor.kt` driving live visualizer bars, plus real-time Momentary/Short-Term LUFS, True Peak dBTP, and TT-DR14 Dynamic Range readout in Audio Path.
- **Mastering Stereo Stage, Analog Tube Warmth, Headphone Target Simulator & Auto-EQ Rules:** Added Mid/Side Stereo Width (`0–160%`), 2nd-order even-harmonic Tube Warmth (`0–100%`), `L↔R` Channel Swap, `180°` Polarity Invert, 6-curve Headphone Target Simulator (`Harman IE 2019 v2`, `Harman OE 2018`, `JM-1 Meta`, `IEF Neutral`, `Diffuse Field`, `Warm Tilt`), and Per-Track / Per-Album / Per-Genre Auto-EQ rules.
- **On-Device Nami Smart Blend & PCM Trailing-Silence Trimmer:** Tempo-aware equal-power S-curve transitions (preserving 0ms gapless on sequential album tracks) and decoded-PCM waveform tail trimming for dead 3–9s album outros.

### Phase 3 — Everywhere Ecosystem, Bottom-Docked Multi-Queue & Flagship UX
- **Bottom-Docked Queue Sheet & Multi-Queue Workspaces:** Moved both the **Save Playlist / Queue Power Actions bar** and the **Queue Search bar** to a thumb-friendly bottom dock, paired with independent **Multi-Queue Workspaces** (`Main`, `Commute`, `Late Night`, `Hi-Fi`, custom).
- **Android Auto Official Registration, Chromecast mDNS & Multi-Mode Quick Settings Tile:** Added `automotive_app_desc.xml` + `com.google.android.gms.car.application` manifest registration, Chromecast `_googlecast._tcp` mDNS + MediaRouter casting, and configurable Quick Settings Tile modes (`Play/Pause`, `Shuffle`, `Car Mode`).
- **Unified Server Offline Audio Cache & Scheduled Local / WebDAV Auto-Backup:** 2 GB LRU + pinned offline cache for remote Hi-Fi streams and scheduled weekly `.nami-backup` snapshots to `/Download/NamiBackups` & WebDAV.
- **Dual-Language Synced Lyrics, Smart Batch Tag Cleaner, 3× PNG Story Cards, Artist Bio & Dual-Pane UI:** Duplicate-timestamp bilingual LRC merger + cached line translator, batch filename-to-tag parser & junk stripper, 3× PNG Story Share Cards, MusicBrainz/Wikipedia Artist Bio & Origin cards, full Light Mode / Wallpaper Monet dynamic accent contrast pass, live 5-language `NamiL10n` navigation, and Adaptive Landscape/Tablet/Foldable Dual-Pane Now Playing.

---

## v9.7.5 Stable — Direct USB Async UAC2 & Native DSD, Studio 7-Filter PEQ + 5,000+ AutoEQ, Cast/DLNA, SMBv2/v3, Last.fm, SQLite v8, Light Theme & 120Hz Motion Polish

### Native C++ USB Audio, DSP & DSD Engine
- **Async UAC2/UAC1 IN Feedback Clock Tracking (`libnami_usb_audio.so`):** Parses companion IN feedback endpoints and dynamically tracks DAC master clock rates (16.16 / 10.14 fixed-point with ±1.5% sanity clamp) for ultra-low-jitter isochronous USB streaming.
- **16-Tap Kaiser-Windowed Sinc Resampler & Studio TPDF Dither:** High-precision double-precision Kaiser sinc resampling (`β = 7.0`) when a track's sample rate isn't natively supported by a DAC, paired with selectable **Off / TPDF / High-Pass TPDF** dither on bit-depth truncation (keeping bit-exact zero-copy untouched when bypassed).
- **DSP-Through-Direct-USB:** Runs Nami's 64-bit DSP + Mono processor inline before `nativeWritePcm` so EQ, AutoEQ, BS2B, and Convolver work directly over exclusive USB DAC output without falling back to Android AudioFlinger.
- **Native DSD `RAW_DATA` + DoP v1.1:** Streams bit-exact Native DSD (`ENC_DSD_NATIVE_32`) to UAC2 `RAW_DATA`-capable DACs with LSB→MSB bit-reversal LUT for `.dsf`, falling back smoothly to DoP v1.1 → 88.2 kHz PCM.
- **32-Biquad 7-Filter Studio DSP & Independent L/R Channel EQ:** Expanded `NamiDspAudioProcessor` to 32 biquads with `PK`, `LSC`, `HSC`, `HPF`, `LPF`, `NOTCH`, `BPF`, and `APF` filters plus per-channel `BOTH` / `L` / `R` routing.
- **Real Bluetooth A2DP Codec Inspector:** Reads live LDAC bitrate (`990`/`660`/`330`/ABR), aptX/HD/Adaptive/Lossless, LHDC, AAC, SBC, and LC3 directly from Android BluetoothA2DP.

### Flagship Features & Network Hi-Fi
- **Interactive Studio Parametric EQ & Live 5,000+ AutoEQ Database:** Touch-draggable logarithmic frequency canvas with live curve rendering and on-demand search/caching of `jaakkopasanen/AutoEq`'s 5,000+ measured IEM/headphone profiles.
- **UPnP/DLNA Cast & MediaRouter (`NamiDlnaCastManager`):** Pure-Kotlin zero-dependency SSDP renderer discovery, embedded HTTP/1.1 `206 Partial Content` range server, and SOAP `AVTransport` / `RenderingControl`.
- **Native SMBv2/v3 Network Shares & Full Library SQLite Sync:** Pure-Kotlin SMBv2/v3 client (Guest + NTLMv2 auth + loopback HTTP range proxy) and unified Subsonic/Navidrome, Jellyfin, WebDAV, and SMB sync into SQLite v8 with offline pinning and bidirectional favorites.
- **MusicBrainz + Cover Art Archive Auto-Tagger & Full-Format Tag Writer:** One-tap MusicBrainz lookup in the Tag Editor, plus native tag writing for **FLAC, MP3, M4A/ALAC/MP4, OGG Vorbis, Opus, WAV, and AIFF** along with embedded **ReplayGain** tag writing & reading.
- **Native Last.fm Scrobbling:** Full `auth.getMobileSession`, `track.updateNowPlaying`, `track.scrobble`, offline retry queue, and encrypted `NamiSecureVault` credential storage alongside ListenBrainz.
- **Car Mode Driving HUD, Light/Material You Theme & 5-Language i18n:** Oversized high-contrast Car Mode screen, adaptive Pitch-Black / Deep Obsidian / Light Material You themes, and live localization (`en`, `hi`, `ja`, `es`, `de`).
- **Android OS Integration & Power Utilities:** `"Open With Nami"` (`ACTION_VIEW`), 4 Launcher Shortcuts (`Shuffle All`, `Resume Last`, `Search`, `Liked Songs`), `FileProvider` audio sharing, Android SAF `.nami-backup` export/import, Android Auto Playlists/Smart Playlists/Folders tree, upgraded Sleep Timer (custom minutes, `+5m`/`+10m`, Stop After N Tracks, Stop at End of Album, Shake-to-Extend), Queue Power Actions (`Shuffle Up Next`, `Deduplicate`, `Save Queue as Playlist`), per-track SQLite lyrics sync offset, and 4 new Track sorts (`Play Count`, `5-Star Rating`, `Tempo BPM`, `File Size`).

### Unified Architecture & 120Hz Motion Polish
- **SQLite Schema v8 Migration:** Migrated Pack A ratings, notes, timestamp bookmarks, chronological listening history, per-track lyrics offsets, and remote tracks into SQLite v8 with automatic one-time SharedPreferences migration.
- **Zero-`setState` 120Hz Motion & Unified Registries:** Converted lyrics scrolling, mini-player drag, and swipeable track rows to `ValueListenableBuilder`, wired `NamiMorphOriginTracker` into `NamiUnifiedPageRoute`, gated all animated shaders/visualizers on `NamiUxPrefs.animationsEnabled`, unified 144 haptic sites behind `NamiHaptics`, and consolidated audio format & CUE parsing into single canonical registries.

---

## v9.0 – v9.7.43 Stable — YouTube Pro Suite, Morph Engine, 0ms PCM Waveform & Navigation Polish

- **YouTube Pro & Discover Overhaul:** 50+ upgrades including SponsorBlock, Return YouTube Dislike, Video Chapters, WebVTT/SRT captions, offline taste engine, background audio & custom YouTube playlists.
- **0ms Real Decoded-PCM Waveform Seekbar:** Native PCM peak extraction cached in SQLite with instant RAM hydration and background neighbor pre-warming.
- **Unified Mini-Player ↔ Now Playing Morph & Card-Slide Gestures:** Single shared album artwork morph, hardware-accelerated card-sliding next/previous transitions, customizable Tracks floating action button, and clean Audio Path telemetry sheet.

## v8.0 – v8.9 Stable — Packs A, B & C, Isolate Library Scanner & Keystore Vault

- **Pack A (Library Power):** Physical Folder Browser + Blacklist, Duplicate Track Finder & Cleaner, Searchable Listening History Timeline, 5-Star Ratings, Track Notes & Timestamp Bookmarks.
- **Pack B (Lyrics & Visuals):** Interactive Tap-to-Sync Lyrics Editor, Offline Lyrics Romanizer (Hindi/Japanese/Korean), 8D Spatializer, Algorithmic Freeverb, Live FFT Visualizer & Pitch-Black GPU Shader Wallpapers.
- **Pack C (Network Hi-Fi & Multi-Profile):** Subsonic/Navidrome, Jellyfin, WebDAV, Local Video Library, and Multi-Account YouTube Profiles.
- **Architecture Hardening:** Background Isolate library scanner (`NamiIsolateScanner`), encrypted `NamiSecureVault`, and Unicode-safe SQLite FTS5 query sanitization.

## v6.0 – v7.5 Stable — Modular Controllers, USB DAC Safety Clamp & Material 3 Expressive

- **Modular Reactive Controllers (`NamiControllers`):** Decoupled Playback, Library, Settings, DAC, and Shell controllers with VID:PID per-DAC hardware profiles and Safe USB Start Volume Clamping.
- **Build Flavors & Unified Icon System:** Added `full` / `playstore` compile-time flavor gating, unified custom iconography, and standardized header geometry across all tabs.

---

## v5.4.1 Stable — Full-Width Mini-Player, Tracks Gestures, Collapsible Header & Audio Path Fix

- **Full-Width Docked Mini-Player:** Switched the mini-player from a floating pill to a clean full-width docked bar flush above the navigation bar with an edge-to-edge progress indicator.
- **Tracks-Only Tab Swipe Lock & Row Swipe Fix:** Disabled horizontal tab swiping exclusively on the Tracks tab so swiping left/right on track rows reliably triggers **Play Next** and **Track Info** instead of switching tabs.
- **Collapsible Tracks Header Bar:** Smoothly collapses the Play/Shuffle controls and filter chips while scrolling down in Tracks, and expands them on upward scroll.
- **Floating Tracks Search Button:** Added a 1-thumb AMOLED glass Search button just above the mini-player in the Tracks section.
- **Audio Path Bit-Depth & PCM Bitrate Fix:** Synchronized the Audio Path header pill, verdict banner bit-depth, and uncompressed PCM bitrate calculation with the true active output format (`outBits`).

## v5.4.0 Stable — Modern Nami UI, Equalizer Bars Removal, Audit Fixes & Settings Overhaul

### Visual Redesign & Bars Removal
- **Zero Equalizer Bars Clutter:** Removed `AnimatedPlayingBars` and the dark cover scrim from active track tiles, plus removed `NamiMiniEqBars` from both the floating Mini-Player and secondary tracks bar so album artwork stays completely unobstructed.
- **Modern Nami-Native Track Rows (`lib/screens/tabs/tracks_tab.dart`):** Replaced boxy bordered per-row cards and the vertical accent bar with seamless AMOLED list rows, a subtle liquid-glass accent surface for the currently playing track, glowing artwork rim, and cleaner micro-glass codec/kHz pills.
- **Liquid-Glass Floating Mini-Player (`lib/core/nami_shell_ui_ext.dart`):** Upgraded the mini-player to a `22px`-rounded floating liquid-glass capsule with subtle top-to-bottom tint gradient, accent-tinted squircle play/pause button, and a slim inset rounded progress bar.

### Codebase Audit & Bug Fixes
- **Media3 Progress Stream Fix:** Wired `_buildReactiveMiniPlayer()` progress bar directly to `NamiMedia3AudioBridge.instance.positionStreamFor(_audioPlayer)` so local Media3 playback progress never lags or stalls.
- **Structured Diagnostic Logging:** Replaced 27 silent `catch (_) {}` blocks in `lib/core/nami_playback_dac_ext.dart` with `NamiLogger.warn(...)`.
- **Repo Hygiene:** Removed stale `audit_report.txt` from repository root.

### Settings Overhaul
- **Removed Clutter & Duplicates:** Removed the duplicate *Sync AMOLED Home Screen Widget* tile, *Auto-Fetch Online Metadata*, *Tasker / MacroDroid Broadcasts*, *Enable Search Cleanup*, and *In-Memory Image Cache Limit*.
- **Added Useful Controls:** Added **Keep Screen On in Now Playing** (native Android `FLAG_KEEP_SCREEN_ON`) and **Show Album & Release Year in Track Rows** under *Theme & Appearance*.

## v4.9.0 Stable — All-Phases UI/UX Polish, Seamless Settings & 120Hz Impeller Overhaul

### Phase 1: Unified AMOLED Design System & Shell Cleanup
- **Unified Design Tokens (`lib/core/nami_design_tokens.dart`):** Standardized pitch-black `#000000` canvas, `#0E0E14` elevated cards, `7%` hairline borders, 3 corner radii (`12/18/26 dp`), `48 dp` minimum touch targets, and accessible `≥4.5:1` text contrast.
- **Settings Studio Cleanup:** Removed the faint background wave watermark and duplicate bottom-right floating `Search` button (keeping the top-bar Search icon), cleaned up internal copy (*"India-First portraits"* → *"Local metadata & artist artwork"*), and updated Settings subtitles to include all v4.7–v4.9 controls.
- **Full-Screen Settings Route:** Opening Settings now pushes onto the root navigator (`useRootNavigator: true`) so the bottom navigation bar and Mini-Player never crowd Settings rows.

### Phase 2: Seamless Settings Sync, Unified Track Rows & Live Resume Pills
- **Atomic Native Sync (`NamiSettingsController`):** Upgraded `NamiSettingsController` with `syncAudioPolishToNative()` + error logging so toggling Micro-Fade or Skip Silence pushes to Media3 immediately with zero silent failures.
- **Live-Updating Resume Pills:** Wrapped Album, Artist, and Playlist **Resume** pills in `ValueListenableBuilder(NamiV47Prefs.instance.bookmarksVersion)` so resume timestamps refresh immediately without leaving the screen.
- **Unified Track Row Component (`lib/core/nami_track_actions.dart`):** Added `NamiUnifiedTrackRow` with consistent 48 dp touch targets, `Semantics` labels, Heart toggle, Three-Dots menu, and Swipe-Left-to-Play-Next.

### Phase 3: Expressive Audio Path Verdict Banner
- **1-Line Signal-Chain Verdict (`lib/widgets/nami_audio_path_verdict_banner.dart`):** Added color-coded top verdict banner (*Green = Hardware Bit-Perfect Active*, *Blue = 64-Bit Studio DSP Active*, *Amber = Android Audio Mixer Active*) inside the Audio Path sheet.

### Phase 4: 120Hz Impeller Performance & Accessibility
- **Downsampled Artwork (`lib/widgets/nami_perf_cover.dart`):** Added `NamiPerfCover` (`RepaintBoundary` + 2× `cacheWidth`/`cacheHeight` downsampling) so 4K embedded FLAC covers never stall 120Hz scrolling.
- **Automated Pre-Push Verification & Tests:** Bumped `NamiBuildInfo` + `pubspec.yaml` to `4.9.0+131`, expanded unit tests, and verified cleanly with `scripts/nami_prepush_check.py`.

## v4.8.5 Stable — Architecture & Reliability Overhaul

### 1. Decoupled Controller Layer (Breaking Up Monolithic `main.dart`)
- Added modular `ChangeNotifier` controllers under `lib/core/controllers/`: `NamiPlaybackController`, `NamiLibraryController`, and `NamiSettingsController` with a unified `NamiControllers.init()` bootstrapper for granular UI updates.

### 2. Single-Source-of-Truth SQLite Persistence (Ending Split-Brain Drift)
- Added `lib/services/nami_unified_persistence.dart` (`NamiUnifiedPersistence`) storing authoritative favorites, play counts, and per-list resume bookmarks in WAL-mode SQLite while automatically keeping the `tracks` table synchronized via runtime `PRAGMA table_info(tracks)` introspection and migrating legacy `SharedPreferences` bookmarks cleanly.

### 3. Structured Diagnostic Logging (Eliminating Silent `catch (_) {}`)
- Added `lib/services/nami_logger.dart` (`NamiLogger` 250-entry ring buffer), replaced silent `catch (_) {}` blocks across services with structured `NamiLogger.warn(...)` calls, and wired `NamiLogger.exportText()` directly into exported Debug Bundles.

### 4. Single Version Source (`NamiBuildInfo`) & Legacy `libmpv` Cleanup
- Centralized all version labels, build numbers, public repo URLs, and User-Agent strings inside `lib/core/nami_build_info.dart` (`NamiBuildInfo`), replacing scattered hardcoded version strings and renaming legacy `libmpv` telemetry symbols to clean Media3 audio names.

### 5. Local Pre-Push Verification & Git Hook (Ending Blind Patching)
- Added `scripts/nami_prepush_check.py`, `.githooks/pre-push`, and `scripts/install_git_hooks.sh` to validate Dart/Kotlin syntax balance, `part of` imports, Kotlin function types, MethodChannel parity, and version consistency in under 1 second in Termux before pushing to CI.

## v4.8.0 Stable — Lyrics Pro (TTML/SRT/ASS/Duets/Translations), Harmonic BPM/Key Mix Mode, Mono Downmix, Semitone Pitch & Tasker Automation

### 1. Lyrics Pro Engine (`NamiLyricsProParser` + Upgraded Karaoke View)
- **Multi-Format Synced Lyrics:** Added pure-Dart support for Apple Music **`.ttml`** (word-level spans, `v1`/`v2` duet roles, background vocals), **`.srt`**, **`.ass`/`.ssa`**, Enhanced `<mm:ss.xx>` LRC, and **dual-language translation grouping** (consecutive same-timestamp lines render cleanly as primary lyric + translation subtitle), plus automatic sidecar discovery (`.ttml`, `.lrc`, `.srt`, `.ass`).
- **Duet & Background Styling:** Renders `v1` left-aligned, `v2` right-aligned, and background vocals in soft italics inside Now Playing.

### 2. BPM / Musical Key Tagging & Harmonic Mix Mode (`NamiHarmonicEngine`)
- **ID3v2 & FLAC BPM/Key Extraction:** Reads `TBPM` / `TKEY` (MP3) and `BPM` / `TEMPO` / `INITIALKEY` / `KEY` (FLAC Vorbis) directly into `AudioTrack`.
- **Camelot Wheel Harmonic Ordering:** Optional **Harmonic Mix Mode** arranges queued albums, artists, and playlists along compatible Camelot keys (`1A–12B`) and matching tempos (including half/double-time BPM).

### 3. DSP Studio Pro: 64-Bit Mono Downmix & ±12 Semitone Pitch Selector
- **Zero-Copy Bypass Mono Downmix (`NamiMonoAudioProcessor.kt`):** Clean 64-bit `Double` `(L + R) * 0.5` downmix for single-earbud listening or mono mix checks, completely bypassed (`AudioFormat.NOT_SET`) when disabled.
- **±12 Semitone Pitch Stepper:** Exact 12-TET equal-temperament semitone controls (`-12 st` to `+12 st`) wired directly to Media3 `PlaybackParameters`.

### 4. Tasker / MacroDroid Automation Bridge (`NamiAutomationBridge.kt`)
- **Opt-In Broadcasts & Control Intents:** Broadcasts `com.piyush.nami.TRACK_CHANGED` and `PLAYSTATE_CHANGED` when enabled in Settings, and accepts external `ACTION_TOGGLE` / `ACTION_PLAY` / `ACTION_PAUSE` / `ACTION_NEXT` / `ACTION_PREV` intents for hands-free automation.

## v4.7.0 Stable — Audiophile Polish & Daily-Driver Pack

### 1. Click-Free 120 ms Play/Pause Micro-Fade & Native Skip Silence
- **120 ms Play/Pause Micro-Fade (`NamiLocalAudioEngine.kt`):** Smooth cosine volume fade-in/fade-out on Play and Pause prevents abrupt clicks or pops on sensitive IEMs and USB DACs (while keeping unplug-pause instant at 0 ms).
- **Native Media3 Skip Silence:** Added a 1-tap **Skip Silence** toggle backed by Media3's native `ExoPlayer.skipSilenceEnabled` processor to trim dead air automatically.

### 2. Resume Where Left Off (Per List) & Auto-Resume on Connect
- **Per-Album, Per-Artist & Per-Playlist Resume Pills:** Nami now remembers your last played track and timestamp independently for every Album, Artist, and Playlist, showing a 1-tap **Resume** pill on each detail page.
- **Auto-Resume on USB DAC / Bluetooth Connect:** Optional toggle that resumes playback cleanly when your USB DAC, headphones, or Bluetooth audio device reconnects after an unplug-pause.

### 3. Queue & Repeat Power Upgrades
- **Shuffle All When Queue Ends:** Automatically reshuffles your library and keeps playback going when the current queue finishes.
- **Ask Before Replacing Queue:** Optional safety dialog (*Cancel / Add to End / Replace*) when starting a new album, artist, or playlist while tracks are queued.
- **Deduplicated Play Next (`_queueTrackNext`):** Moves already-queued tracks cleanly to the top instead of creating duplicates.

### 4. Smarter Search Ranking & 120Hz Mini-Player GPU Isolation
- **Typo-Tolerant, Bracket-Stripping & Play-Count Boosted Search (`NamiV47SearchRanker`):** Combines SQLite FTS5 BM25 hits with `(Remastered)`/`(feat.)` bracket stripping, 1–2 edit typo tolerance, and logarithmic `playCount` popularity boosting in Unified Search.
- **120Hz Mini-Player `RepaintBoundary`:** Isolates high-refresh Mini-Player progress repaints from the scrolling track list behind it for cooler, smoother 120Hz browsing.

## v4.6.3 Stable — Search Album Navigation, Search Row Heart/Menu/Swipe-Next & USB DAC Audio Focus Cleanup

### Unified Search Fixes (`NamiV39UnifiedSearchSheet`)
- **Open Album on Tap:** Tapping any album in Search now opens the full **Album Detail** screen (`_showAlbumDetailScreen`) instead of immediately starting playback.
- **Heart, Three-Dots & Duration on Search Track Rows:** Upgraded Search track rows with compact duration (`mm:ss`), instant 1-tap **Heart** favorite toggle, and **Three-Dots (`⋮`)** track options menu.
- **Swipe Left to Play Next:** Added smooth `Dismissible` swipe-left gesture on Search track rows to queue any track immediately as **Play Next** with gapless preloading and toast confirmation.

### USB DAC Audio Focus & Permission Cleanup (`NamiLocalAudioEngine`)
- **Wired `NamiAudioFocusManager` (package `com.piyush.nami`):** Replaced the unused `v4.6.2` stub with live AudioFocus handling inside `NamiLocalAudioEngine.kt` — cleanly pausing/resuming for phone calls and alarms while preventing distracting volume dips from short notification chimes when USB DAC Exclusive mode is enabled.
- **Removed Automatic Startup USB Permission Popup:** Stopped auto-calling `UsbManager.requestPermission()` at startup so Android no longer pops up the raw USB device warning on every launch (Android 14+ Media3 Bit-Perfect DAC output works automatically; UAC2 hardware permission is still requested on demand from Audio Path / DAC settings).

## v4.6.1 Stable — Proprietary License (All Rights Reserved), APK Obfuscation & Public Releases-Only Distribution

### Copyright, IP Protection & Private Source Architecture
- **Proprietary License (`LICENSE`):** Replaced MIT with an **All Rights Reserved** proprietary license reserving all copyrights, source code, UI/UX, DSP algorithms, and IP exclusively to Piyush Kumar (`Piyush1625`), with third-party OSS attributions documented in `THIRD_PARTY_NOTICES.md`.
- **Namida-Style Two-Repo Release Setup:** Switched in-app updater (`NamiGitHubUpdater`), About Nami links, and User-Agent headers to the public APK-only releases repo (`Piyush1625/Nami-Music-Releases`) while keeping all source code private in `Piyush1625/Nami-Music`.
- **Release APK Obfuscation:** Enabled Flutter `--obfuscate --split-debug-info` alongside R8 minification/shrinking in GitHub Actions and added automated cross-repo APK publishing via `PUBLIC_RELEASES_TOKEN`.

## v4.6.0 Stable — Pro UI Wiring (FTS5, Smart Radio, Karaoke), Dual-Deck Media3 Crossfade, Multi-Disc/CUE/Batch Tags & Codebase Diet

### Track 1 — Wired Built-In Pro Features into Main UI
- **SQLite FTS5 Instant Unified Search:** Hooked `NamiSqliteStore.searchTrackPaths()` (BM25 full-text index) directly into `NamiV39UnifiedSearchSheet` alongside fuzzy subsequence fallback, with a live `FTS5` indicator pill.
- **3-Mode Smart Radio on Home Tab:** Added a compact 1-tap **Smart Radio** shelf (**For You**, **Deep Cuts**, **Hi-Res Radio**) directly under Curated Mixes on Home.
- **Enhanced Word-Timed Karaoke Lyrics in Now Playing:** Wired `NamiEnhancedKaraokeView` (`<mm:ss.xx>` progressive word highlighting, blurred inactive lines, sharp active line, instant auto-scroll, sync shift & live 120Hz Mini-Spectrum header) into Now Playing with auto-detection and a **Karaoke / Smooth** toggle pill.

### Track 2 — Real Library & Playback Upgrades
- **True Dual-Deck Overlapping Media3 Crossfade:** Added an optional secondary `ExoPlayer` deck inside `NamiLocalAudioEngine.kt` with equal-power `cos`/`sin` gain curves (`handleAudioFocus = false` on the outgoing deck so both tracks genuinely overlap cleanly when crossfade > 0s, with instant dual-deck silence on pause, stop, or USB DAC unplug).
- **Multi-Disc (`DISCNUMBER`), `.cue` Sheet & Batch Album Tag Editor:** Added `discNumber` support (`ID3v2 TPOS`, FLAC `DISCNUMBER`), pure-Dart `NamiCueSheetParser` sidecar enrichment, **Disc 1 / Disc 2** grouping in Album Detail, and a floating **Batch Edit Album Tags** sheet writing Album, Artist, Genre, Year & Cover Art across every track in an album.
- **Listening Stats Accuracy Fix:** Capped per-track timer accumulation to real track duration, tracked actual `listenedSec` per play event, clamped Weekly Recap minutes cleanly against lifetime listen time, and computed average session length using real play counts instead of volatile session-only history.

### Track 3 — Codebase Diet & Legacy `libmpv` Cleanup
- **Removed Dead `libmpv`/`lavfi` Code Paths:** Stripped unused FFmpeg filter-graph builders and `libmpv` property/telemetry fallbacks from `_applyHardwareEqGains()`, `_applyDacAndAudioProperties()`, `_queryLiveMpvTelemetry()`, and `NamiAudiophileEngine.applyMpvProperties()`, streamlined `NamiNativePlatformShim`, and replaced remaining stale `libmpv` UI/diagnostic labels with **Media3**.

## v4.5.3 Stable — Crash-Proof Direct RemoteViews 2×2 Square Widget

### Fixed `"Can't load widget"` on 2×2 Square Widget (`NamiSquareWidgetProvider`)
- **Direct Zero-IPC `RemoteViews` Architecture:** Replaced `AdapterViewFlipper`, `RemoteViewsService` (`NamiSquareWidgetService`), and custom `@animator` XMLs (which triggered launcher inflation/IPC failures on Nothing OS & Android 14–16) with a rock-solid direct 2-face `FrameLayout` layout matching the proven 4×1 bar widget.
- **Per-Widget Cover ↔ Details Toggle:** Tap the top-right pill to switch any 2×2 widget cleanly between **Full-Bleed Rounded Album Cover** (with live song timer, progress bar, paused scrim + floating Play icon, and left/center/right Prev/Play/Next tap zones) and **Track Details** (rounded thumbnail, bold title, artist-album, live timer + progress bar, and modern transport controls).

## v4.5.2 Stable — Full-Album & Full-Artist Shuffle/Play Queueing, Clean Artist Page & Polished 2×2 Widget

### Queueing Fixes (Artists, Albums, Playlists & Home Cards)
- **Full Collection Queueing (`_playTrackCollection`):** Tapping **Shuffle** or **Play / Play All** on any Artist page, Album page, Playlist, or Home action sheet now queues the entire artist/album/playlist into `_playNextQueue` (with immediate 0 ms gapless preloading) instead of playing only a single song.

### Cleaner Artist Detail Page
- **Removed "Appears On" Split Section:** Consolidated the Artist track list into a single clean **Songs** section showing all tracks by that artist without the extra "Appears On" section, fixed `1 Album` singular grammar, and gated Artist Detail portrait fetching behind the user's `_autoFetchOnlineMetadata` preference.

### 2×2 Square Widget Polish (`NamiSquareWidgetProvider`)
- **Nothing-Style Paused Scrim & Smooth Flip Animation:** Replaced the boxed pause badge on the album cover with a clean floating Play icon over a soft translucent dim scrim, added vertical slide+fade `ObjectAnimator` flip transitions, added a 1-tap top-right Flip button alongside vertical swipe up/down, and upgraded the Details face transport controls to match the 4×1 bar widget.

## v4.5.1 Stable — CI NDK Subprojects Pin & Redesigned 4×1 Long AMOLED Widget

### GitHub Actions Build Fix (`Archive is not a ZIP archive` on NDK 28.2)
- **Pinned Runner's Preinstalled NDK Across `:app` AND All Flutter Plugins:** Updated `scripts/configure_android_native.py` to detect the preinstalled NDK (`ANDROID_NDK_LATEST_HOME` / `$ANDROID_HOME/ndk/*`), clean corrupt `.temp` archives, insert/replace `ndkVersion` in `android/app/build.gradle(.kts)`, and inject a root `subprojects` `plugins.withId` NDK override in `android/build.gradle(.kts)` so neither `:app` nor any Flutter plugin triggers a corrupted `28.2.13676358` download.

### Redesigned 4×1 Long AMOLED Bar Widget (`NamiMusicWidgetProvider`)
- **Modern Matte Pill UI & Custom Vector Icons:** Replaced legacy stock Android media icons (`ic_media_*`) with crisp rounded skip vectors (`|<` / `>|`), frosted skip-button pills, a high-contrast white circular Play/Pause button with dark glyph, rounded `Canvas`-clipped album artwork, a live ticking `<Chronometer>` song timer + duration, and a sleek bottom `2.5dp` progress bar.
- **Native Background Controls:** Added direct fallback to `NamiLocalAudioEngine.togglePlayPauseNative()` / skip callbacks so widget buttons still respond even when the Flutter UI isn't open.

## v4.5.0 Stable — Vibe Greetings, Interactive 2×2 Square Home Widget & Updated Repo Page

### Interactive 2×2 Square Home Screen Widget (`NamiSquareWidgetProvider`)
- **2-Page Flipper Widget (Swipe Up/Down):** Added a minimalist matte AMOLED 2×2 square home screen widget (`AdapterViewFlipper` + `NamiSquareWidgetService`). Swipe up/down to flip between full-bleed rounded album artwork and a dark Track Details card (small cover thumbnail, music icon, bold title, artist/album, and Prev / Play-Pause / Next buttons).
- **Live Song Time & Progress Tracking:** Added a zero-battery native `<Chronometer>` elapsed timer, total track duration, and 3dp progress bar synchronized live from both Flutter and `NamiLocalAudioEngine` (stays accurate even on lock-screen/notification skips and seeks).
- **Quick Edge-Tap Skip & Play/Pause:** Tap left/center/right on the album cover (or transport buttons on the details face) for instant Previous, Play/Pause, and Next control.

### Real-Clock Audiophile Vibe Greetings
- **Replaced Generic Greetings:** Replaced *"Good morning / afternoon / evening / night"* with real-clock audiophile vibe headers including *"Lights low. Volume up"*, *"Clock out. Tune in"*, *"No sleep? No skips"*, and *"Late night sessions"* (keeping user name blank until set).

### GitHub Repo & Release Modernization
- **Refreshed `README.md`:** Replaced stale `v3.0.3` / `libmpv` highlights with accurate `v4.5.0 Stable` documentation covering Media3, 64-bit DSP, UAC2 USB DAC, SQLite v4, Batch LUFS, MediaLibraryService, and the new 2×2 Square Widget.

## v4.4.3 Stable — Floating Sheets & Zero-Overlap UI, Real-Clock Blank Greeting & Reliable CI Builds

### Zero-Overlap Floating Sheets & Layout Polish
- **Fixed Mini-Player & Nav Bar Overlap on All 33 Modal Sheets:** Added `useRootNavigator: true` across every `showModalBottomSheet` in Nami so sheets in Settings, Equalizer, Audio Path, Lyrics, Queue, Home, Tracks, Artists, and Playlists always open above the Mini-Player and Bottom Navigation Bar.
- **Floating AMOLED Settings Cards:** Upgraded Settings sheets (Offline Smart Radio, Batch LUFS Scanner, MediaLibraryService Status, Quick Sleep Timer) to sleek floating rounded glass cards with drag pills and generous bottom scroll clearance across Settings, Home, and Artist/Album detail views.

### Real-Clock Greeting & Blank Default Name
- **Blank Until Set:** Removed the hardcoded `"Piyush"` default profile name (with a one-time migration clearing the old default) and enabled saving an empty display name in Edit Profile.
- **Accurate 24-Hour Clock Time:** Fixed `_timeGreeting()` and Home's Curated Mix time label to accurately show **Good morning** (05:00–11:59), **Good afternoon** (12:00–16:59), **Good evening** (17:00–20:59), and **Good night** (21:00–04:59).

### CI Build Reliability
- **Preinstalled NDK Reuse:** Updated `scripts/configure_android_native.py` to use the runner's already-installed NDK when present, preventing corrupted NDK zip downloads during `assembleRelease`.

## v4.4.2 Stable — Fresh-Install Permissions Fix, Instant USB DAC Disconnect Pause & Repo Sync

### Permissions & Startup
- **Fixed Skipped Storage & Audio Permission Prompts:** Removed the colliding native `POST_NOTIFICATIONS` request in `MainActivity.onCreate()` so Flutter requests Music & Audio, Notifications, Photos, and All Files Access cleanly on first launch.
- **Auto-Scan on Return from Settings:** Added `WidgetsBindingObserver` lifecycle resume detection so granting permissions in Android Settings immediately starts scanning without restarting Nami.

### USB DAC & Hardware Disconnect Protection
- **Instant Pause on USB DAC / Wired / Bluetooth Unplug:** Switched disconnect `BroadcastReceiver` to `Context.RECEIVER_EXPORTED` on Android 13+, added `ACTION_HEADSET_PLUG` & Bluetooth `ACL_DISCONNECTED` listeners, added synchronous `NamiLocalAudioEngine.pauseOnHardwareDisconnect()` + `NamiAudiophileAudioSink.clearPreferredDevice()`, paused YouTube playback natively on disconnect, and prevented post-unplug EQ profile swaps from auto-resuming playback on the phone speaker.

### Repository & Stable v4.4 Branding
- **Updated Repo & Updater Endpoints:** Prioritized `Piyush1625/Nami-Music` in `NamiGitHubUpdater`, updated all `User-Agent` repo links to `https://github.com/Piyush1625/Nami-Music`, and bumped version to `v4.4.2 Stable (4.4.2+117)`.

## v4.4.1 — Full User Control for Song Covers & Artist Photos

### Artwork & Metadata Control
- **Stopped Silent Online Overwrites:** Disabled automatic online cover/metadata fetching by default (`_autoFetchOnlineMetadata = false`) and removed automatic background artist-photo fetching from `_buildRoundArtistAvatar()`. Songs and artists now strictly keep their embedded local tags/artwork unless you manually change them.
- **Fixed Disk-Thumbnail Check:** Pass 2 and `_playSong()` now verify `File(thumbPath).existsSync()` before treating artwork as missing, preventing iTunes/online lookups from overwriting genuine embedded FLAC covers.
- **One-Time Embedded Art Recovery:** On first launch after upgrading to `v4.4.1`, Nami clears auto-downloaded `artist_photos/` (preserving any custom user-picked photos) and performs a local-only embedded metadata/cover re-extraction so genuine embedded album art is restored immediately.

## v4.4.0 — Full-Repo Audit: Freeze & Junk-OGG Fix, Notification Listeners, Persistent Cover Art & Video-Audit UI Polish

### Critical Stability & Performance Fixes
- **Eliminated 13,537 `.ogg` Junk Flood:** Added smart non-music path filtering (blocking `/Android/`, `/WhatsApp/`, `/Telegram/`, `/Notifications/`, `/Ringtones/`, hidden folders, tiny `.ogg` SFX, and numeric `.ogg` clips) during both cache load and device scans, purging junk entries immediately on startup.
- **Eliminated Tap Freezes & SQLite Write Storms:** Added `writeSettingsAndPlaylistsOnly()` with a non-overlapping write lock so lightweight taps (play/pause, tab switch, favorite) save in <3 ms without wiping/rebuilding the entire `tracks` & `tracks_fts` tables, and memoized `_buildArtistGroupsMap()` out of `build()`.
- **Fixed Dead Notification & Auto-Advance Listeners:** Moved all 6 Media3 stream subscriptions (Heart Like, Cross Stop, Skip Next/Prev, Gapless, Auto-Complete) out of `onAudioBecomingNoisy` so they register immediately on launch, and synced Now Playing favorite taps to the notification Heart icon.

### Permanent Cover Art & Video-Audit UI Fixes
- **Persistent Artwork Storage:** Moved cached thumbnails from volatile `Directory.systemTemp` to `getApplicationSupportDirectory()/nami_thumbs_v5` with automatic migration and missing-file re-extraction.
- **Synced Lyrics Auto-Scroll & Sharp Active Line:** Fixed off-screen lyric jumping so opening Lyrics mid-song centers immediately on the active line, keeping the active line 100% sharp while only inactive lines blur.
- **Smooth 120Hz Mini-Player <-> Now Playing Cover Morph:** Fixed `NamiFullArtRectReporter` live rect measurement and aligned `miniArtRect` (`12px` / `48px`) to eliminate cover snap-back.
- **Artists Tab `3x` Grid, Deduplication & Grammar:** Restored `3x` density (`List -> 2x -> 3x -> 4x -> 5x -> 6x`), merged spaced-dot/case duplicates (`A. R. Rahman` / `A.R. Rahman`), improved avatar cover fallback, and fixed `1 track` / `1 album` grammar.
- **Queue & Tracks Polish:** Auto-scrolled Queue to the active track on open, tucked the Tracks Shuffle FAB clear of row buttons, removed duplicate `setRepeatOne`, and updated About Nami to `v4.4.0`.

## v4.3.1 — Frame-by-Frame Video Audit & UX Polish Release

### Android Media Notification Widget (Blank Card Fix + Heart & Cross Buttons)
- **Fixed Blank Notification Card:** Replaced full-color adaptive `applicationInfo.icon` with a proper monochrome status vector (`ic_stat_nami_music.xml`), explicitly created `nami_playback_channel` (`IMPORTANCE_LOW`), attached `NamiPlaybackService` AFTER `setMediaItem` + `prepare()`, and added a live `Player.Listener` so metadata & artwork always populate immediately.
- **Heart (Like) & Cross (X Stop) Notification Controls:** Added native Media3 `CommandButton` actions (`SLOT_BACK_SECONDARY` Heart + `SLOT_FORWARD_SECONDARY` Cross Stop with `ic_nami_close_stop.xml`) synchronized bidirectionally with Flutter's favorite state and stop-and-dismiss behavior.

### Smooth Mini-Player ↔ Now Playing Cover Transition
- **Eliminated Cover-Art Snap-Back Glitch:** Removed conflicting `Hero` flight around album cover art that fought with the Now Playing slide transition, giving a unified, stutter-free 120Hz glide on open and dismiss.

### Synced Lyrics Blur & Auto-Scroll Fixes
- **Active Line Always Sharp:** Fixed lyrics blur so ONLY inactive lines (`i != activeIndex`) are softly blurred while the currently playing line stays 100% sharp and highlighted (and zero lines blur when no active line is matched or while scrolling).
- **Instant Auto-Scroll on Open:** Opening Lyrics mid-song now jumps/centers immediately onto the actively playing line instead of starting at line 0.

### Artists Tab & Extra Video-Audit Fixes
- **Added Missing `3x` Artists Grid Mode:** Updated the Artists grid cycle to `List → 2x → 3x → 4x → 5x → 6x`.
- **Artist Deduplication & Grammar:** Normalized artist grouping keys (merging `A. R. Rahman` / `A.R. Rahman` and case/whitespace duplicates like `AP Dhillon`) and fixed `1 tracks` / `1 albums` singular labels.
- **UI Polish:** Updated stale `v3.8.0 Stable` About Nami text to `v4.3.1 Stable` and auto-scrolled the Queue sheet to the active track on open.

## v4.3.0 — Stage 11: MediaLibraryService System Browser, Karaoke Lyrics & Visualizer UI, Modular Settings & Flutter 3.50 Readiness

### Track 1 — Enhanced Word-Timed Karaoke Lyrics & 120Hz Mini-Spectrum Visualizer
- **Word-by-Word Karaoke Renderer (`NamiKaraokeLineText` & `NamiEnhancedKaraokeView`):** Renders `<mm:ss.xx>` Enhanced LRC progressive word highlights with smooth scrolling and tap-to-seek, with automatic fallback to crisp line-synced `.lrc`.
- **120Hz Live Mini-Spectrum Visualizer:** Embedded `NamiMiniSpectrumBar` directly into the Mini-Player and Lyrics header (driven by 64-bit `NamiDspAudioProcessor` live bass/mid/treble energy) with a toggle in Settings.

### Track 2 — Native Media3 `MediaLibraryService` (Android Auto, WearOS & System Media Browser)
- **Upgraded `NamiPlaybackService` to `MediaLibraryService`:** Added `NamiMediaLibraryTree` reading Nami's SQLite v4 database in read-only mode to expose **Favorites**, **Hi-Res Lossless (24-Bit)**, **Recently Added**, **Albums**, and **Artists** plus live search (`onSearch` / `onGetSearchResult`) and playable URI resolution (`onAddMediaItems`).
- **Manifest Broadcast Readiness:** Registered `MediaLibraryService`, `MediaSessionService`, and `MediaBrowserService` intent filters in `AndroidManifest.xml`, and added a live **MediaLibraryService Status** inspector in Settings.

### Track 3 — Modular Settings Architecture
- **Extracted `nami_audiophile_settings_section.dart`:** Moved the Pro Audio/DSP, Batch LUFS Scanner, 3-Mode Smart Radio, GLSL Aurora, Visualizer, Offload, and MediaLibraryService settings into a dedicated part file (`_buildAudiophileProSettingsRows`), trimming ~200 lines out of `nami_settings_subpage.dart`.

### Track 4 — Platform Modernization (Flutter 3.50 / Dart 3.14 & Media3 1.12 Ready)
- **Flutter 3.50 CI Compatibility:** Updated `analysis_options.yaml` for Flutter 3.50's Material library deprecation notices while preserving `--fatal-warnings`, and added `NamiAdaptiveSheetShape` for edge-to-edge modal sheet rounding.

## v4.2.0 — Stage 10: Notification Widget Fix, Batch LUFS & Album Gain, 64-Bit `.wav` FIR Convolver & Enhanced Word-Timed LRC

### Critical Fix — Android Media Notification Widget
- **Fixed Missing Media Notification Card:** Explicitly called `addSession(session)` inside `NamiPlaybackService.onCreate()`, configured `DefaultMediaNotificationProvider` with `nami_playback_channel` + app icon, added tap-to-open `setSessionActivity(...)`, embedded compressed album artwork bytes (`setArtworkData`) directly into Media3 `MediaMetadata`, and added Android 13+ `POST_NOTIFICATIONS` runtime permission request in `MainActivity.onCreate()`.

### Track A — Batch Library LUFS Scanner & Album Gain (SQLite v4)
- **SQLite Schema v4:** Added `album_gain_db` and `peak_dbfs` columns with safe migration and snapshot persistence.
- **Background Batch LUFS Scanner (`NamiBatchLoudnessService`):** Scans unscanned local FLAC/ALAC/WAV/MP3 tracks in the background with Pause/Resume/Cancel controls and automatically computes energy-averaged **Album Gain** across every scanned album.
- **Selectable ReplayGain Mode:** Switch between `Off`, `Track` (level every track to -18 LUFS), and `Album` (preserve dynamic differences inside albums) right inside Settings.

### Track B — Native 64-Bit `.wav` FIR Convolver
- **Partitioned Overlap-Add FFT Convolver (`NamiFirConvolver`):** Pure-Kotlin 64-bit `Double`-precision `.wav` impulse-response convolver (mono/stereo 16/24/32-bit int & float, up to 8,192 taps) integrated directly into `NamiDspAudioProcessor` with Wet/Dry mix, `/Download` `.wav` IR file picker in Equalizer, and 100% zero-copy bit-transparent bypass when disabled.

### Track C — Enhanced Word-Timed LRC & 120Hz Mini-Spectrum Bar
- **Enhanced LRC Parser (`NamiEnhancedLrcParser`):** Parses `<mm:ss.xx>` word-by-word karaoke timestamps alongside standard line-synced `.lrc` lyrics.
- **120Hz Audio-Reactive Mini-Spectrum Widget (`NamiMiniSpectrumBar`):** Lightweight GPU-friendly 5-band visualizer driven directly by `NamiDspAudioProcessor` live energy telemetry.

## v4.1.0 — Stage 9: UAC1/UAC2 Hardware Control, Native LUFS ReplayGain & 3-Mode Smart Radio

### Hardware USB DAC & Media3 AudioSink
- **Direct USB Audio Class (UAC 1.0 / UAC 2.0) Descriptor Parser & Volume Control (`NamiUsbUacController`):** Parses live USB DAC binary descriptors (`VID:PID`, UAC version, Clock Source, Feature Unit, max PCM bit depth, discrete UAC2 sample rates) and adds direct UAC2 hardware volume (`SET_CUR`/`GET_RANGE` in 1/256 dB fixed-point) without detaching kernel audio.
- **Hardware-Aware `NamiAudiophileAudioSink` (`ForwardingAudioSink`):** Locks `AudioTrack` output directly to the attached USB DAC (`setPreferredDevice`), negotiates Android 14+ `MIXER_BEHAVIOR_BIT_PERFECT` before `AudioTrack` opens on every track & gapless format shift, and reports exact `bitPerfectVerdict` and `bitPerfectBlocker` diagnostics inside Audio Path.

### Native LUFS Loudness & 64-Bit ReplayGain
- **Native MediaCodec Loudness Scanner (`NamiLoudnessScanner`):** Measures track Integrated Loudness (LUFS), sample Peak (dBFS), and peak-safe ReplayGain (-18 LUFS target, -1 dBFS headroom cap), cached in SQLite v3 and applied live in 64-bit `Double` precision inside `NamiDspAudioProcessor`.

### SQLite v3 & 3-Mode Offline Smart Radio
- **Skip-Penalty Learning (`skip_events`):** Tracks early skips (`<25%` playback) so offline radio automatically adapts to your listening sessions.
- **3 Selectable Offline Smart Radio Modes:** Choose between **For You Mix**, **Deep Cuts / Rediscover** (30+ day unplayed favorites), and **Hi-Res Lossless Radio** (24-bit / >44.1 kHz studio masters) with artist de-clumping.

## v4.0.0 — Unified Media3 & Reference Audiophile Milestone

### Architecture & Playback Engine (Path A Complete)
- **Single Unified Jetpack Media3 Engine (`1.11.1`):** Replaced dual `media_kit`/`libmpv` + Media3 split with one native Media3 pipeline (`NamiLocalAudioEngine` + `NamiPlaybackService` `MediaSessionService`), cutting ~15–25 MB from ARM64 release APKs.
- **Universal Lossless Decoding:** Integrated `org.jellyfin.media3:media3-ffmpeg-decoder` (`EXTENSION_RENDERER_MODE_ON`) with R8 keep rules for seamless 24-bit FLAC, ALAC, WAV, Opus, and MP3 playback across all Android OEMs.
- **Native Gapless & SoC Hardware Offload:** Added true 0 ms native Media3 `preloadNext` gapless playback, automatic Android 14+ USB DAC bit-perfect sample-rate renegotiation on gapless transitions, and optional SoC Hardware Audio Offload with a 15-second paused wake-lock guard.
- **Single Media3 Notification & Instant Disconnect Pause:** Retired `audio_service` overlap and moved `ACTION_AUDIO_BECOMING_NOISY`, `USB_DEVICE_DETACHED`, and `AudioDeviceCallback` into application-scoped `NamiAudioHardwareManager`.

### Pro 64-Bit Native DSP & Audio Authenticity
- **True Arbitrary-Frequency Parametric AutoEQ (PEQ):** Upgraded `NamiDspAudioProcessor` to run up to 20 64-bit `Double`-precision EqualizerAPO biquads (`PK`, `LSC`, `HSC`) alongside the 10-band ISO graphic EQ, preamp, ReplayGain, stereo balance, Studio width, and soft-knee `tanh` true-peak limiter—with zero-copy bit-transparent bypass (`AudioFormat.NOT_SET`) when disabled.
- **BS2B Headphone Crossfeed:** Added native 64-bit Bauer stereophonic-to-binaural crossfeed presets (`Off`, `Default`, `Chu Moy`, `Jan Meier`) for natural IEM soundstage.
- **AutoEQ Manager & Unified Backup:** Added `/Download` `.txt` picker, long-press Rename/Delete on custom profiles, per-device DAC profile auto-switching, and Unified Backup export/import.
- **4096-Point FFT Spectral Verifier & Honest Audio Path:** Native `MediaCodec` + FFT frequency-shelf verifier and unified hardware-verified Audio Path telemetry.

### Database, UI & Developer Hygiene
- **SQLite v2 WAL + FTS5 Search & Local Smart Radio:** Added `tracks_fts` virtual table, incremental track upserts/deletes, and zero-login offline **Smart Radio Mix** ranked by play history, recency, favorites, and artist diversity.
- **Audio-Reactive 120Hz GLSL Aurora Backdrop:** Upgraded `shaders/nami_aurora.frag` with live bass/mid/treble energy uniforms and Appearance Settings toggle + intensity slider (with AMOLED Pitch Black mode).
- **CI Hardening:** Zeroed analyzer warnings (`--fatal-warnings`), expanded Dart unit test suite (`flutter test`), grouped weekly Dependabot PRs, and added one-tap Debug Bundle export.
