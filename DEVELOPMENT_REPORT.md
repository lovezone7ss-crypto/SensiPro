# SensiPro 2.0 – Development Report

## IMPORTANT: build status
The environment used to write this code had **no Kotlin compiler, Gradle, Android SDK or network**.
The code was reviewed by hand but **has NOT been compiled or run**. Expect to fix a few small compile
errors on first build. Run in Android Studio, or push to GitHub (workflow runs tests + debug + release).

## Problems found in the original project
- Score rewarded Android version, CPU core count and free storage (not performance related); could reach 100 from incomplete data.
- Only 3 play styles; no scopes/limits config; recommend() formula used ad-hoc constants with no explanation.
- Unavailable battery temp was shown as 0.0 (fabricated zero).
- No chipset/GPU/frequency/touch/display-mode detection; no distinction between detected / measured / estimated.
- Play-style change re-ran the whole device scan; selected style was lost on restart.
- No tests; no Free Fire detection; no calibration.

## Files
Modified: DeviceScanner.kt, SensiEngine.kt, MainActivity.kt, AndroidManifest.xml, app/build.gradle.kts, .github/workflows/build.yml
New: Models.kt, Chipset.kt, Analysis.kt, Scoring.kt, Benchmark.kt, Storage.kt, Ui.kt, ProbeViews.kt,
tests: ChipsetAndParsingTest, AnalysisTest, ScoringTest, SensiEngineTest

## Features
- Status on every value: Available / Measured / Estimated / Not Available / Restricted / Not Supported.
- SoC: Build.SOC_MANUFACTURER/SOC_MODEL (API 31+) with fallback to /proc/cpuinfo + Build.HARDWARE; code->name table (only well-known codes, marked Estimated); ABI/64-bit; core clusters from /proc/cpuinfo CPU part; min/max/current frequency from sysfs when readable.
- GPU: off-screen EGL context -> vendor/renderer/GL version, Vulkan level, texture size, extensions; GPU class is a name lookup, marked Estimated.
- RAM: total/avail/used (= total - avail, explained)/%/low-memory/threshold/pressure (derived, Estimated).
- Display: logical DPI, system default DPI (ro.sf.lcd_density), override detection (only "possible override"; "Not available" if default unreadable), physical dpi, size (Estimated), refresh, modes, resolution scaling.
- Touch: touchscreen/multitouch features, input device ranges; touch rate via optional test pad (Estimated, 1 ms timestamp resolution).
- Live performance: bounded CPU benchmark (user-started, ~1 s), 3 s frame-stability test of the app's own animation, CPU load (/proc/stat) only if readable.
- Thermal status/headroom, battery temp, battery saver, sustained-performance support.
- Free Fire / Free Fire MAX install detection through <queries> (no permission).
- Scores: CPU, GPU, RAM, Display, Thermal, Overall (capped 95; 80 if inputs missing; none if <3 inputs).
- Sensitivity: 6 scopes x 5 styles, configurable ModelConfig, bounded device nudges, explanations list, confidence, per-game slider limits, calibration feedback offsets, custom profiles with comparison.
- Detailed scan vs Refresh buttons; style/game change only recomputes the recommendation. Settings are persisted.
- Settings/permission guide card (no permission is required by the app).

## Not possible due to Android restrictions
- Live CPU load/frequency on many phones (Android 8+/10+ block /proc/stat and sysfs).
- GPU load, in-game FPS, in-game thermal behaviour of Free Fire.
- Direct touch sampling rate (only approximated).
- Reliable DPI-modified flag (only compare with system default).
- Headshot accuracy measurement.

## Known uncertainties / remaining work
- Slider limits 0-100 are an assumption: verify on each Free Fire / MAX version (SensiLimits in GameProfiles).
- Anchor values per play style, model weights and benchmark thresholds are PROVISIONAL starting points; they need real-device testing and feedback to tune.
- Chipset/GPU lookup tables are small and approximate.
- Not compiled/run; tests not executed. No Gradle wrapper in the project (workflow uses Gradle 8.7).
- Release build is signed with the debug key for testability; use your own keystore to publish.
- Not implemented: GPU benchmark, background-memory-pressure history, Game Mode API, drag/aim-specific feedback questions beyond per-scope "too high/too low".

---

## Update 2.0.1 (audit + first implementation tranche)

**Build status: still NOT compiled, NOT tested.** This environment had no Kotlin compiler, Gradle, Android SDK or network, so nothing below was built or run. First real build/test result will come from the GitHub Actions workflow.

Audit result: the 2.0.0 base (scanner, chipset/GPU classifiers, scoring, engine, calibration, CPU benchmark, tests) is coherent and was preserved unchanged.

| Item | Status |
|---|---|
| DPI Before/After card (save baseline, compare DPI/resolution/Hz/recommended values) – DpiTracker.kt, Storage.kt, MainActivity.kt | Implemented but Not Tested |
| Re-detect live values when returning from Settings (onResume) | Implemented but Not Tested |
| DpiTrackerTest (8 tests) | Implemented but Not Run |
| Release signing from env vars only; unsigned if absent (debug-key signing removed) | Implemented but Not Tested |
| gradle-wrapper.properties + CI generates wrapper, runs tests, builds debug/release, uploads reports | Implemented but Not Run |
| gradlew / gradle-wrapper.jar | Not Implemented (binary; CI step generates it, then commit it) |
| GPU benchmark, Game Mode API, Device Access Center screen, onboarding/splash/icon, multi-screen redesign | Not Implemented |
| Google sign-in + Firebase backup/sync | Not Implemented (needs your Firebase project + google-services.json) |
| Drag/aim-specific calibration feedback, profile comparison history | Not Implemented / Partially (existing per-scope feedback only) |

Release keystore: set SENSIPRO_KEYSTORE_PATH, SENSIPRO_KEYSTORE_PASSWORD, SENSIPRO_KEY_ALIAS, SENSIPRO_KEY_PASSWORD (CI: secrets, plus SENSIPRO_KEYSTORE_B64). Never commit the .jks.
