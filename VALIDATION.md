# DJ Studio Pro — vocal-suite validation

## Scope

These checks cover the modified Honeydew 0.5.5 source, an Android **debug** base APK and Linux host previews. They do not establish Android installation or runtime behavior, a listening test, commercial plug-in equivalence, or completion of every requested performance target. See `VOCAL_SUITE.md` for operation, algorithms and limitations, and `DJ_STUDIO_PRO.md` for the base application and build instructions. The upstream commit is `ed8fb6c6aa1cd05a6e0af93cf4f07179cda5838a`; the requested upstream version 0.35.0 was not found.

## Automated checks

| Check | Result | Coverage and evidence |
|---|---:|---|
| Final application library suite, `cargo test --locked -p honeydew --lib` | **4,588 passed, 0 failed, 3 ignored** | Includes the real app-frame editor/dock tests, the audio-sidechain song-engine test, MIDI routing, automation and the pre-existing app suite. `validation/vocal-complete-final-regression.log` |
| Floating vocal editors | **6 passed** | Overlapping focus and dragging, clamping, minimize/restore/maximize/close, six-entry portrait dock, dock over an overlapping editor, modal backdrop, control drag and XY automation-axis selection. `validation/vocal-dock-modal-tests.log`; these are also counted in the full application suite. |
| Audio library | **228 passed** | `validation/vocal-final-audio-tests.log` |
| Vocal/rhythm DSP | **9 passed** | Registration, finite output, bypass, reported latency and pitch tracking, FFT profile, tremolo accent, Kick audio/MIDI trigger and band mode, stopped transport, curve tilt, dual compression and XVox tail. `validation/vocal-final-audio-tests.log` |
| Vocal real-time allocation test | **1 passed** | Parameter, bypass, reset and render paths exercised in the test; not every host path. `validation/vocal-final-audio-tests.log` |
| Vocal project/automation integration | **2 passed** | Six serial inserts, parameters and sidechain survive save/reload and engine rebuild; an automation target for each insert survives reload. `validation/vocal-polish-ui-routing-final.log` |
| Earlier Studio DSP / real-time / integration | **6 + 1 + 2 passed** | The previous six Studio processors and project integration; their audio implementation was unchanged by the later vocal UI work. `validation/vocal-final-audio-integration.log` |
| Modified/new Rust files, `rustfmt --check` | **81 passed** | Edition 2024, `skip_children=true`. `validation/vocal-final-rustfmt.log` |

The three ignored application tests are an opt-in benchmark, an icon-sheet renderer and a verification requiring a separately installed original content folder. Earlier development logs may show failures or a deliberately stopped Android build; the final logs named above supersede them.

## Visual inspection

The real native Linux application was exercised in Xvfb with the Android-style workspace enabled, at portrait 420 × 840 and landscape 1170 × 540. All six editors were inspected during development. The final dock-layer build was checked with an editor actually covering a dock chip; the chip restored the minimized editor, and a modal backdrop blocked a dock tap. There was no audio device. Screenshots and their exact build context are described in `validation/vocal-native-inspection.md`; these are **Linux previews**, not Android screenshots. The earlier base-app inspection is in `validation/native-inspection.md`.

## Android APK

`tools/android-dist.sh --base` completed for arm64-v8a and armeabi-v7a. The debug APK is `DJ-Studio-Pro-Vocal-Suite-0.5.5-debug.apk`; SHA-256:

`83608e69476442da9f73ca76dfe480966183c50b5070af0b2b15ef3861423d2a`

The package is `dev.daijro.honeydew.debug`, version `0.5.5-debug`, min SDK 26 (Android 8.0), target SDK 36. Signature, CRCs, launcher icon, archive alignment and absence of the old APK installer were checked. The six effect name markers were found in both application libraries. The signer matches the preceding debug APK, so an in-place update should be possible; **back up projects first**. The temporary signing key was removed and is not included in the source. See `validation/vocal-android-final-build.log` and `validation/vocal-apk-verification.txt`.

APK ZIP entries and ARM64 ELF LOAD segments are 16 KB aligned. The 32-bit NDK `libc++_shared.so` has 4 KB ELF LOAD alignment; runtime behavior on 16 KB devices was not tested. No Android device was attached, and no emulator run was performed.

## Sounds, latency and limitations

The base APK and source archive omit the large upstream sound archive fragments. When the library is missing the app normally downloads it on an unmetered network; check **Projects → Library**, and restart after completion. The pinned index and credits endpoints were reachable during host validation; the index lists 742,417,920 bytes. The full download and installation on Android were not tested.

At 48 kHz C-Vox's spectral processor reports 1,024 samples (about 21.3 ms); XPitch reports 1,336 samples (about 27.8 ms), so XPitch **does not meet a sub-10 ms target**. Together these algorithmic delays are roughly 49 ms, excluding device I/O. Automatic cross-track delay compensation is not established. The processors are original approximations, not the commercial products or verified sonic recreations; independent formant/throat processing and faithful retention of original vibrato have not been demonstrated. Mobile per-effect CPU, battery, thermal behavior and the under-3% target are unverified. Audio-to-MIDI remains unimplemented. Keep backups and treat the APK as an evaluation build.
