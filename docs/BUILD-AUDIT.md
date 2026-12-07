# Build & Parity Audit — School Days HQ v1.02 (Kotonoha Port v1.00 — DIST)

This document records the exact provenance, binary verification, CI pipeline evidence, and honest testing status of every clean player (`DIST`) package published in Release `v1.00`.

## 1. Source Provenance (`tsubaki-0x/Kotonoha`)

- **Source Branch:** `hybrid` (`6505ed9327e091bc16b210e6b89cb19b0e191d55` — unified across ALL 5 platforms: OP/ED forced-subtitle synchronization across acceleration/pause/Options/seek, 165 localized OP `.ass` credits across `en`/`es`/`ru`/`zh-CN`/root, and full 5-platform super-audit hardening with zero Kotonoha Engine `lib/`/`modules/` regressions)
- **Build Profile (`DIST`):** `KOTONOHA_DISTRIBUTION_BUILD=ON`, `KOTONOHA_ENABLE_MCP=OFF`, `KOTONOHA_DEV_CONTROL=OFF`, `KOTONOHA_ENABLE_PLAYER_DUBBING=OFF`, `EngineSplashCompiled = false` (`SPLASH.PNG` excluded), `DebugOverlay` and diagnostic CLI options compiled out.

## 2. Package Architecture & Standardization

All 7 release packages follow a single technical specification:
- **Naming convention:** `SchoolDaysHQ-v1.00-<OS>-<Architecture>-DIST.zip`
- **Self-contained runtime assets &amp; Display Options overlay:**
  - **Windows (`x86_64`):** embedded in `SchoolDays.exe` (50 runtime files + 10 Options resources; `WINDOWS_GUI` subsystem; embedded Win32 `<activeCodePage>UTF-8</activeCodePage>` manifest for non-ASCII paths; vetted renderer allowlist + automatic fallback).
  - **Android (`arm64-v8a`):** embedded in the signed APK (`me.hirameki.kotonoha.schooldays.dist`, `signer_sha256: 5fd02870...`), with 219 auto-provisioned `game-assets/` + `translations/` files (including all 165 localized OP `.ass` tracks), 100% 16 KiB `PT_LOAD` ELF alignment, and Discord Social SDK `1.11.24259`.
  - **Linux (`x86_64` &amp; `arm64`):** embedded inside the `SchoolDays` ELF64 binary via `KTNH_ASSETS_V1` (56 entries, `SPLASH.PNG` excluded; 0 exposed `assets/` or `overlay/` directories; `RUNPATH=$ORIGIN/libs:$ORIGIN`; 16 POSIX symlinks preserved in `libs/`; `glibc 2.35+` / `GLIBCXX 3.4.30`; `libSDL3.so` dynamically loads PipeWire, PulseAudio, ALSA, JACK, sndio, OSS, Wayland+`libdecor`, and X11 via `dlopen()` with zero hard `DT_NEEDED` audio/display deps).
  - **macOS (`arm64` &amp; `x86_64`):** embedded inside `SchoolDays.app/Contents/MacOS/SchoolDays` Mach-O `__LINKEDIT` before `LC_CODE_SIGNATURE` via `KTNH_ASSETS_V1` (56 entries, `SPLASH.PNG` excluded; `Contents/Resources/assets/` removed; public `school-days-hq.ktnroute` + `styles.ass` bundled inside `Contents/Resources/game-assets/`; ad-hoc Apple signature verified with `codesign --verify --deep --strict --verbose=4`).
  - **iOS (`arm64`):** bundled inside `SchoolDays.app` (`me.hirameki.kotonoha.schooldays.dist`, `SPLASH.PNG` excluded, 219 auto-provisioned `game-assets/` + `translations/` files including all 165 localized OP `.ass` tracks, isolated `SchoolDaysGpkArchive` launcher BGM + `AVAudioSession` interruption/route recovery, background pause/resume).
- **Unified visual identity:** all 7 packages use the exact same approved retail application icon source (`SHA-256 10ca2bcbdc583505bea7bc6cdf9271ce1e0c9f13947bd358f590876fefea18b0`), converted cleanly to `.ico` (Windows), Adaptive/Launcher PNGs (Android), 1024&times;1024 multi-resolution `.icns` (macOS), 32–256px Freedesktop hicolor PNGs (Linux), and 76–1024px `AppIcon` PNGs (iOS).
- **Unified `licenses/` &amp; `README.txt`:** every ZIP includes `README.txt`, `MANIFEST.json`, `SHA256SUMS.txt`, and the unified `licenses/` folder (`LICENSE`, `THIRD_PARTY_NOTICES.md`, `README-LICENSES.txt`, and all 19 third-party notices, plus Discord Social SDK notices on Android).

## 3. Automated CI & Verification Summary

| Platform | Arch | CI Run (DIST) | Automated Verification Passed | Remaining Manual / Hardware QA |
|---|---|---|---|---|
| **Windows** | `x86_64` | Local MSVC 19.51 Release (`6505ed93`) | Focused DIST CTests (5/5 PASS incl. `SchoolDays.DistDebugAbsence`, `SchoolDays.EmbeddedAssets`, `SchoolDaysLauncherTest`, `SchoolDaysPortTest`, `PortHelp`) + DEV 67/67 CTests PASS + `WINDOWS_GUI` &amp; embedded UTF-8 manifest verified | Interactive real-GPU playthrough of updated builds |
| **Android** | `arm64-v8a` | Local Gradle 8.14.5 + NDK 28 (`6505ed93`) | Signed APK (`signer_sha256: 5fd02870...`), Discord Social SDK `1.11.24259`, 219-file auto-provisioning (0 PT leaks in EN/ES/RU/ZH-CN OP `.ass`), 100% 16 KiB `PT_LOAD` ELF compliance | Physical Android device QA of updated builds |
| **macOS** | `arm64`, `x86_64` | `47754472123` (DEV `47754468035`) | Native `macos-15` &amp; `macos-15-intel` builds, `KTNH_ASSETS_V1` Mach-O embedding, 1024px `.icns`, `codesign --verify --deep --strict --verbose=4`, `SchoolDays.DistDebugAbsence`, bundled `Contents/Resources/game-assets/` | Interactive macOS desktop + MetalFX + 29-GPK playthrough + live Discord Desktop IPC |
| **Linux** | `x86_64`, `arm64` | `47754463343` (DEV `47754459673`) | Native `ubuntu-22.04` (`x86_64`) &amp; `ubuntu-22.04-arm` (`aarch64`), `GLIBC 2.35` / `GLIBCXX 3.4.30`, `libSDL3.so` `DT_NEEDED`=`libc+libm` only, compiled drivers verified (`pipewire`, `pulseaudio`, `alsa`, `sndio`, `jack`, `dsp`, `wayland`, `x11`), headless no-audio `SDLSession` fallback PASS, all CTests + `SchoolDays.DistDebugAbsence` + relocated Xvfb/Mesa smoke | Interactive X11/Wayland GUI, real GPU shaders, live official Discord Desktop client IPC, 29-GPK playthrough |
| **iOS** | `arm64` | `47759151882` (DEV `47759147265`) | Native Xcode 16 `iphoneos` (unsigned) &amp; `iphonesimulator`, booted iPhone 17 Pro Simulator DIST `--help` zero DEV flags + DEV `--ios-selftest` `ALL_PASS`, portrait launcher (`1206x2622`), 0 crashes, `Info.plist` Discord URL/query schemes | Apple Developer signing, physical iPhone/iPad 29-GPK &amp; MetalFX QA, private linking of `discord_partner_sdk.xcframework` + Portal OAuth2 live test |

## 4. Optional Release Add-on (`LxH.GPK`)

- **Filename:** `LxH.GPK`
- **Size:** `237,329,938` bytes (`226.3 MB`)
- **SHA-256:** `772b501fc70ae89e52861378a99ff1b27d3c47eb20b2473836591069143edb64`
- **Installation:** place inside your `Packs/` directory alongside the 29 original School Days HQ `.GPK` files.
