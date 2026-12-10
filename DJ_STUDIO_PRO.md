# DJ Studio Pro — source and build guide

## Source and scope

This is a modification of the real [Honeydew](https://github.com/daijro/honeydew) source, based on upstream **0.5.5**, commit `ed8fb6c6aa1cd05a6e0af93cf4f07179cda5838a`. The requested version 0.35.0 was not present in the upstream repository. Honeydew is GPL-3.0-or-later; the original license and third-party notices remain in the source.

This is a modification of the working Android application, not a mockup or a separate demo. Arrangement, piano roll, mixer, rack, instruments, automation and project management remain connected to Honeydew’s song and audio engine. The marked inner screens have been rebuilt in the DJ Studio Pro style, but this is **not** a complete rewrite of every instrument editor, workflow or upstream feature.

## Vocal and rhythm follow-on

This source also contains six additional native vocal and sidechain inserts, floating editors, audio/MIDI triggering and their limitations. See **`VOCAL_SUITE.md`** for the exact implementation, operation, latency and unverified performance targets.

## What changed

- **Android workspace:** a project bar and vertical, scrollable navigation rail reserve space around the actual editing workspace. The rail routes to Arrange, the selected clip's Editor, Compose, Mixer, Rack, FX Lab, Sounds, Projects and Settings. The bar opens a track chooser or collapses/expands the keyboard; unavailable destinations are dimmed. On short screens swipe the rail to reach its lower items. Outside the debug-only native preview (`HONEYDEW_STUDIO_PREVIEW=1`), the desktop keeps the upstream workspace layout; message boxes also adapt to narrow viewports.
- **Rebuilt Projects, Settings and pickers:** the session hub has a new project-action toolbar, project cards and settings sections. The sound and modules browsers have a horizontal toolbar, searchable cards and new section styling. The real New, Save, Import, Search, Sort, selection, settings and preset actions are retained. Dialogs and popup menus use themed surfaces rather than the old inverted panels.
- **Rack and instrument controls:** rack module headers, preset capsules, routing rows and Add actions have been restyled. Existing knobs, faders, lists, spinners, switches and tabs have new visual controls while retaining parameter bindings, long press, reset and automation. The rack’s level popup is clamped to the screen in portrait. Individual instruments still use their existing functional control groupings; not every module has a newly authored layout.
- **Other workspace editing:** arrangement track headers, clips, piano roll, keyboard, mixer and compact transport are restyled and connected to the original engine. Long-press track menus and upstream gestures remain available.
- **Brand and network behavior:** the launcher icon and in-app artwork use the new metallic fader mark; the displayed application name is DJ Studio Pro. Application-release checking and APK installation have been removed. The separately labelled Sound Library page remains for the compatible upstream assets and their credits.
- **Add Track and FX Lab:** the track chooser lists the original channel kinds, synths and plug-ins; scroll for more. FX Lab lists the six vocal/rhythm inserts followed by the six Studio effects and links to the full module library. Picking an effect inserts it into the captured channel's real rack, marks the project changed, rebuilds the audio and opens the rack at that effect. Tap its preset name to browse presets; on a narrow rack the previous/next preset shortcuts are hidden to make the module name readable. Android Back dismisses the chooser before the panel underneath.
- **Theme system:** 100 coordinated palettes in five groups of 20: Cinematic Midnight, Neon Cyber Studio, Amapiano & Afro House, Premium Analog Hardware, and Minimal Light & Pastel. The original nine themes, including the high-contrast themes, are retained, giving **109 built-ins**. Legacy built-in IDs 0–8 are unchanged; the new palettes use IDs 9–108. A fresh install starts on Cinematic Midnight · DJ Studio (the same palette/ID as before). Custom themes are stored as full JSON and take precedence over a built-in ID, including old custom themes whose ID was 9. The new saved-user-theme ID is 109.
- **Composition:** Compose opens the real piano-roll Generate panel (select a notes clip first). It has Amapiano, Afro House, Deep House, Hip-Hop, R&B, Gospel and Cinematic presets, optional scale-safe bass notes, and arpeggios repeated across the bar. Melody-led fitting accounts for the actual key. Generation remains seeded and editable with preview/apply/cancel and undo. Bass notes are placed in the **same clip**, not on a new instrument track. These are deterministic musical templates, not machine-learning models.
- **Chord keyboard:** the existing chord editor and chord-set parser accept the 13th extension (21 semitones) in addition to the existing extensions.
- **Six integrated effects:** the modules browser, rack controls, parameter registry, audio engine and project format include the processors below. They use the existing rack bypass, common gain/mix and automation infrastructure. Controls are normalized, with smoothing for continuous changes; processing buffers are allocated before audio processing.

| Effect | Processing and controls |
|---|---|
| **GrainSpace** | Overlapping windowed grains in a stereo history buffer; size 20–250 ms, density 1–30/s, pitch ±12 semitones, spray up to 200 ms, feedback up to 85%, stereo and mix. Feedback is bounded and softly saturated. |
| **MetalMorph** | Ring-style oscillator modulation, sine/square/triangle/saw, 20–2000 Hz, optional gated zero-crossing pitch tracking, depth and mix. Tracking is intended for clean monophonic material, not polyphonic pitch detection. |
| **CrushLab** | 2–16-bit quantization, 1–64× sample/hold reduction, jitter, low-pass filter and mix. |
| **Harmonic Forge** | Eight tuned, damped resonant modes; tuning, scale, decay, damping, spread and mix. |
| **SpectraFreeze** | Stereo 1024-point, four-times-overlapped FFT capture and resynthesis, freeze, smear, decay, spectral shift and mix. Its internal and rack dry paths are aligned. |
| **Harmonic Glow** | Complementary three-band saturation, crossover, tone and output; the rack provides the common mix. |

## Quick start

1. Tap **+ ADD TRACK**, choose an instrument or drums, and pick a sound (or close the sound picker to keep the default). A note/drum clip is created on that track.
2. Select the track and open **Editor**. In a piano-roll clip, choose **Compose** to preview a generated phrase, then **Apply** or **Cancel**.
3. Tap **FX Lab**, select an effect and adjust it in the opened rack. Scroll in the chooser to see the other effects and the full module library link. The new vocal/rhythm editors open as floating windows.
4. Use **Arrange**, **Mixer**, **Rack**, **Projects**, or **Settings** on the rail. The top **KEYS** button collapses or restores the keyboard panel. Scroll the rail on a short display.

## Important limitations

- The four requested areas and their shared controls have been restyled and reorganized, but some instrument layouts, advanced dialogs and workflows still derive from the upstream app. The editing/audio engine is not an original independent implementation. Some requested creative-tool refinements remain future work.
- Audio-to-MIDI is **not implemented**; no nonworking control has been added for it.
- SpectraFreeze adds **1024 samples of latency** (about 21.3 ms at 48 kHz). The overall song engine does not provide verified automatic plug-in delay compensation across tracks, so parallel tracks can be misaligned. Bypass/live switching and spectral shifting can produce audible discontinuities or artifacts. Use an aligned render or adjust timing manually when necessary.
- The effects' numerical and integration tests are not a substitute for listening, stress/performance profiling or latency measurements on real phones. Low-end Android performance, battery use and real-device touch layout still need testing.
- Old projects using existing modules should retain their existing IDs and file representation, but universal compatibility with every third-party FLM has not been established. Projects using the **new** effect IDs require this build to reproduce those effects. Older Honeydew versions may reject a chord set containing the new 13th extension. Keep backups before editing important projects.
- A debug Android build is for evaluation, not a production-signed release. Its package ID is `dev.daijro.honeydew.debug`; it installs separately from the release package and keeps the old debug storage identity. The delivered APK uses the same signing certificate as the preceding debug APK, so an in-place replacement should preserve its data. Back up projects first. A source rebuild that generates a different debug key cannot update it in place. No signing key is included.
- The app requests internet and network-state access for the sound library, microphone permission when recording, and broad file-access permission for the upstream library-folder feature. Android may ask for your approval; the package does not request permission to install APKs.

## Sounds and rebuilding

The delivered source intentionally omits the large upstream `sounds/honeydew-sounds.zip.000` through `.016` fragments; `sounds/release.txt` remains. A **base** APK does not need those fragments to build. On Android the app automatically starts the missing sound-library download, normally waiting for Wi-Fi; progress is in the main menu’s **Library** tab. Restart after it finishes. Upstream describes the download as roughly 740 MB. The desktop instead asks whether to download or install from a file. Full bundled-sound builds require restoring the fragments from the same upstream commit first. The sound library and its own credits are separate from this source bundle. The Android download has not been tested on a device. The compatible 0.1.4 index and credits endpoints returned HTTP 200 during host validation; the index lists 742,417,920 bytes of sound parts. The app verifies the downloaded parts using the upstream content installer.

Prerequisites for the upstream Android script: Rust 1.91.0 with `aarch64-linux-android` and `armv7-linux-androideabi`, `cargo-ndk`, Java 21, Android SDK platform 36, build-tools 36.0.0 and NDK 28.0.13004108. Set `ANDROID_HOME` to the SDK. Then:

```sh
cargo install cargo-ndk --locked
rustup target add aarch64-linux-android armv7-linux-androideabi
tools/android-dist.sh --base
```

The script builds a debug APK for arm64-v8a and armeabi-v7a, verifies its signature and 16 KB alignment, and writes it under `target/` (or `$CARGO_TARGET_DIR`). Install a compatible device build with `adb install path/to/the.apk`. A release build requires the separate keystore environment variables described in the upstream README.

Representative checks, from the source root:

```sh
cargo test --locked -p honeydew-audio --test studio_flow --test studio_rt
cargo test --locked -p honeydew-audio --test vocal_suite --test vocal_rt
cargo test --locked -p honeydew-audio --lib
cargo test --locked -p honeydew --test studio_flow_integration --test vocal_suite_integration
cargo test --locked -p honeydew --lib
```

The accompanying delivery report and logs give the actual run results and distinguish tests from device verification.

## Compatibility and attribution

The Android package/class names, document-provider authority, stored project formats and the legacy Honeydew data-directory identifier are retained intentionally for compatibility; those are not app-update services. Honeydew and its contributors remain credited in the source, `LICENSE`, and the in-app About/credits. Compatible sound-library downloads are hosted by the Honeydew project. FL Studio and Image-Line are separate trademarks; this project is not affiliated with or endorsed by them.
