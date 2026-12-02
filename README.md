<div align="center">

# Nami Music

**Pitch-Black 120Hz AMOLED Audiophile Music Player for Android**

[![Download Latest APK](https://img.shields.io/github/v/release/Piyush1625/Nami-Music-Releases?label=Download%20Latest%20APK&style=for-the-badge&color=E53935)](https://github.com/Piyush1625/Nami-Music-Releases/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Android%207.0%2B%20(ARM64)-121218?style=for-the-badge&logo=android&logoColor=white)](https://github.com/Piyush1625/Nami-Music-Releases/releases/latest)
[![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-000000?style=for-the-badge)](LICENSE)

*Official release & issue tracker repository for **Nami Music**. Source code is private and all rights are reserved.*

</div>

---

## Download

1. Open the [**Latest Release**](https://github.com/Piyush1625/Nami-Music-Releases/releases/latest) page.
2. Download **`nami-arm64-v8a.apk`** (signed ARM64 release build).
3. Install the APK on your Android device (Android 7.0+ / API 24+; Android 14+ recommended for Hardware Bit-Perfect USB DAC output).
4. *(Optional)* Verify integrity against **`SHA256SUMS.txt`** included with every release.

> **Official Source Warning:** Only download Nami Music from this official repository (`Piyush1625/Nami-Music-Releases`). Mirroring, re-uploading, or distributing modified APKs is strictly prohibited.

---

## Key Features (`v4.6.1 Stable`)

* **Unified Native Jetpack Media3 + FFmpeg Audio Engine:** Decodes lossless **FLAC, ALAC, WAV, AIFF, Opus, OGG, MP3, and M4A** with 0 ms gapless preloading, true dual-deck overlapping equal-power crossfade, and optional SoC Hardware Audio Offload.
* **64-Bit Studio DSP:** 10-band ISO EQ, 20-band arbitrary-frequency Parametric **AutoEQ** (`.txt` import + per-device auto-switching), **64-bit BS2B headphone crossfeed**, **64-bit partitioned FFT `.wav` FIR Convolver**, and true zero-copy bit-transparent bypass when disabled.
* **USB DAC Bit-Perfect & UAC2 Control:** Android 14+ `MIXER_BEHAVIOR_BIT_PERFECT` negotiation, UAC1/UAC2 hardware descriptor inspection & hardware volume control, instant unplug pause protection, live **Audio Path** telemetry, and built-in **4096-pt FFT Spectral Verifier**.
* **Fast Local Library & Loudness:** WAL-mode SQLite v4 + **FTS5** instant search, multi-disc (`DISCNUMBER`) & `.cue` sheet support, batch album tag editing, native Track/Album **LUFS ReplayGain** scanning, and 3-mode offline **Smart Radio** (*For You*, *Deep Cuts*, *Hi-Res*).
* **120Hz AMOLED Experience:** Smooth Mini-Player ↔ Now Playing morphing, optional 120Hz GLSL Aurora shader backdrop, 5-band Mini-Spectrum visualizer, word-timed Karaoke & smooth synced lyrics, Android Auto / WearOS `MediaLibraryService`, and **4×1 Bar** + **2×2 Square** AMOLED home screen widgets.

---

## Feedback & Bug Reports

Found a bug or have a feature suggestion? Open an issue in the [**Issues**](https://github.com/Piyush1625/Nami-Music-Releases/issues) tab with your Android version, device model, and steps to reproduce.

---

## Copyright & License

**Copyright © 2026 Piyush Kumar (`Piyush1625`). All Rights Reserved.**

Nami Music is **closed-source, proprietary software**. All copyrights, intellectual property, source code, UI/UX design, audio DSP code, and branding belong exclusively to Piyush Kumar. Official APK releases are provided strictly for personal, non-commercial use. See [`LICENSE`](LICENSE) and [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) for full terms.
