# Build & Parity Audit — School Days HQ v1.02 (Kotonoha Port v1.0.1 — DIST)

This document records the exact provenance, binary verification, CI pipeline evidence, and honest testing status of every clean player (`DIST`) package published in Release [`v1.0.1`](https://github.com/tsubaki-0x/SchoolDaysHQ-Port/releases/tag/v1.0.1).

## 1. Source Provenance (`tsubaki-0x/Kotonoha`)

- **Source Branch:** `hybrid` (`9330a6915b05708c11d66ef8fd43529d1e07e4a7` — unified across ALL 5 platforms: 5-platform launcher dropdown/theme contrast fix + `SchoolDays.LauncherTheme` WCAG contrast regression test, unified SemVer `1.0.1` metadata, OP/ED forced-subtitle synchronization, 165 localized OP `.ass` credits across `en`/`es`/`ru`/`zh-CN`/root, and full 5-platform super-audit hardening with zero edits in Kotonoha Engine `lib/`/`modules/`).
- **Build Profile (`DIST`):** `KOTONOHA_DISTRIBUTION_BUILD=ON`, `KOTONOHA_ENABLE_MCP=OFF`, `KOTONOHA_DEV_CONTROL=OFF`, `KOTONOHA_ENABLE_PLAYER_DUBBING=OFF`, `EngineSplashCompiled = false` (`SPLASH.PNG` excluded), `DebugOverlay` and diagnostic CLI options compiled out.

## 2. Package Architecture & Standardization

All 7 release packages follow a single technical specification:
- **Naming convention:** `SchoolDaysHQ-v1.0.1-<OS>-<Architecture>-DIST.zip`
- **Synchronized Semantic Versioning (`1.0.1`):**
  - **Windows (`x86_64`):** `VS_VERSION_INFO` `FileVersion = 1.0.1`, `ProductVersion = 1.0.1`; embedded runtime assets & Display Options overlay; `WINDOWS_GUI` subsystem; Win32 `<activeCodePage>UTF-8</activeCodePage>` manifest; light Options dropdown theme (`>= 10:1` WCAG AAA contrast).
  - **Android (`arm64-v8a`):** `versionName = 1.0.1-dist`, `versionCode = 1000100`, `me.hirameki.kotonoha.schooldays.dist`, identical `signer_sha256: 5fd02870b2128e5ac57173d2b9090ae75948c63658c7e8db8cf497773eeee34f` (in-place upgrade preserving saves), `Theme.SchoolDays.Setup` light theme + explicit dark-ink-on-white Spinner layouts (`sd_spinner_item.xml`, `sd_spinner_dropdown_item.xml`), 219 auto-provisioned files (0 PT OP leaks), 100% 16 KiB `PT_LOAD` ELF alignment, Discord Social SDK `1.11.24259`.
  - **Linux (`x86_64` &amp; `arm64`):** embedded inside `SchoolDays` ELF64 via `KTNH_ASSETS_V1` (56 entries, `SPLASH.PNG` excluded; 0 exposed `assets/` or `overlay/`; `RUNPATH=$ORIGIN/libs:$ORIGIN`; POSIX symlinks preserved; `glibc 2.35+` / `GLIBCXX 3.4.30`; `libSDL3.so` dynamically loads PipeWire, PulseAudio, ALSA, JACK, sndio, OSS, Wayland+`libdecor`, and X11 via `dlopen()` with zero hard `DT_NEEDED` audio/display deps; light Options dropdown theme).
  - **macOS (`arm64` &amp; `x86_64`):** `CFBundleShortVersionString = 1.0.1`, `CFBundleVersion = 1.0.1`; embedded inside `SchoolDays.app/Contents/MacOS/SchoolDays` Mach-O (`KTNH_ASSETS_V1`, 56 entries, `SPLASH.PNG` excluded); public `school-days-hq.ktnroute` + `styles.ass` bundled in `Contents/Resources/game-assets/`; ad-hoc Apple signature verified with `codesign --verify --deep --strict --verbose=4`; light Options dropdown theme.
  - **iOS (`arm64`):** `CFBundleShortVersionString = 1.0.1`, `CFBundleVersion = 1000100`, `me.hirameki.kotonoha.schooldays.dist`; `.preferredColorScheme(.light)` on `SchoolDaysIOSLauncherView` (legible in iOS Dark Mode); 219 auto-provisioned files (0 PT OP leaks); isolated `SchoolDaysGpkArchive` launcher BGM + `AVAudioSession` recovery.
- **Unified visual identity:** all 7 packages use the exact same approved retail application icon source (`SHA-256 10ca2bcbdc583505bea7bc6cdf9271ce1e0c9f13947bd358f590876fefea18b0`).
- **Unified `licenses/` &amp; `README.txt`:** every ZIP includes `README.txt`, `MANIFEST.json`, `SHA256SUMS.txt`, and the unified `licenses/` folder.

## 3. Automated CI & Verification Summary (`v1.0.1`)

| Platform | Arch | CI Run (DIST) | Automated Verification Passed | Remaining Manual / Hardware QA |
|---|---|---|---|---|
| **Windows** | `x86_64` | Local MSVC 19.51 Release (`9330a691`) | DIST CTests PASS (`Kotonoha.BuildVersion`, `SchoolDays.LauncherTheme`, `SchoolDays.EmbeddedAssets`, `SchoolDaysPortTest`, `SchoolDays.DistDebugAbsence`) + DEV 118/118 applicable CTests PASS + `WINDOWS_GUI`, UTF-8 manifest &amp; `1.0.1` PE VersionInfo verified | Interactive real-GPU playthrough of `v1.0.1` |
| **Android** | `arm64-v8a` | Local Gradle 8.14.5 + NDK 28 (`9330a691`) | Signed APK (`versionCode=1000100`, `versionName=1.0.1-dist`, `signer_sha256: 5fd02870...`), Discord Social SDK `1.11.24259`, 219-file auto-provisioning (0 PT OP leaks), 100% 16 KiB `PT_LOAD` ELF compliance | Physical Android device QA of `v1.0.1` (Dark Mode + Spinner verification) |
| **macOS** | `arm64`, `x86_64` | `47861152078` (DEV `47858089375`) | Native `macos-15` &amp; `macos-15-intel` builds, `Info.plist` `1.0.1` verified, `KTNH_ASSETS_V1` Mach-O embedding, 1024px `.icns`, `codesign --verify --deep --strict --verbose=4`, `SchoolDays.DistDebugAbsence`, bundled `Contents/Resources/game-assets/` | Interactive macOS desktop + MetalFX + 29-GPK playthrough + live Discord Desktop IPC |
| **Linux** | `x86_64`, `arm64` | `47861145350` (DEV `47858067203`) | Native `ubuntu-22.04` (`x86_64`) &amp; `ubuntu-22.04-arm` (`aarch64`), `GLIBC 2.35` / `GLIBCXX 3.4.30`, `libSDL3.so` `DT_NEEDED`=`libc+libm` only, compiled drivers verified (`pipewire`, `pulseaudio`, `alsa`, `sndio`, `jack`, `dsp`, `wayland`, `x11`), headless no-audio fallback PASS, CTests + `SchoolDays.DistDebugAbsence` + relocated Xvfb/Mesa smoke | Interactive X11/Wayland GUI, real GPU shaders, live Discord Desktop IPC, 29-GPK playthrough |
| **iOS** | `arm64` | `47861161509` (DEV `47858109494`) | Native Xcode 16 `iphoneos` (unsigned) &amp; `iphonesimulator`, IPA `Info.plist` `1.0.1` (`1000100`) verified, booted iPhone Simulator DIST smoke + DEV `--ios-selftest` `ALL_PASS`, 0 crashes | Apple Developer signing, physical iPhone/iPad 29-GPK &amp; MetalFX QA, private linking of `discord_partner_sdk.xcframework` |

## 4. Optional Release Add-on (`LxH.GPK`)

- **Filename:** `LxH.GPK`
- **Size:** `237,329,938` bytes (`226.3 MB`)
- **SHA-256:** `772b501fc70ae89e52861378a99ff1b27d3c47eb20b2473836591069143edb64`
- **Installation:** place inside your `Packs/` directory alongside the 29 original School Days HQ `.GPK` files.
