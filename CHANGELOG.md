# Changelog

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
