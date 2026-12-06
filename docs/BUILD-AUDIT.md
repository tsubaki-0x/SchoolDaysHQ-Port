# Build & Parity Audit — School Days HQ v1.02 (Kotonoha Port v1.00)

This document records the exact provenance, binary verification, CI pipeline evidence, and honest testing status of every package published in Release `v1.00`.

## 1. Source Provenance (`tsubaki-0x/Kotonoha`)

| Track | GitHub Branch | Commit | Purpose |
|---|---|---|---|
| **DEV** | `dev` | `70819453e0dac5aa6ee023f91785728aacef7241` | Development / QA builds (Kotonoha splash retained, `DebugOverlay` &amp; DEV CLI enabled) |
| **DIST** | `hybrid` | `fcd0c940cd59442455cc1a79e0031609074b9ddd` | Clean player builds (`KOTONOHA_DISTRIBUTION_BUILD=ON`, `EngineSplashCompiled=false`, `SPLASH.PNG` excluded, `DebugOverlay` &amp; DEV CLI compiled out) |

## 2. Package Architecture & Standardization

All 14 release packages follow a single technical specification:
- **Naming convention:** `SchoolDaysHQ-v1.00-<OS>-<Architecture>-<Variant>.zip`
- **Self-contained runtime assets &amp; Display Options overlay:**
  - **Windows:** embedded in `SchoolDays.exe` (50 runtime files + 10 Options resources).
  - **Android:** embedded in the signed `arm64-v8a` APK (50 runtime files + 10 Options resources; DIST also bundles 219 auto-provisioned `game-assets/` + `translations/` files).
  - **Linux (`x86_64` &amp; `arm64`):** embedded inside the `SchoolDays` ELF64 binary via `KTNH_ASSETS_V1` (DEV: 57 entries incl. `SPLASH.PNG`; DIST: 56 entries excl. `SPLASH.PNG`; 0 exposed `assets/` or `overlay/` directories; `RUNPATH=$ORIGIN/libs:$ORIGIN`; 18 POSIX symlinks preserved in `libs/`).
  - **macOS (`arm64` &amp; `x86_64`):** embedded inside `SchoolDays.app/Contents/MacOS/SchoolDays` Mach-O `__LINKEDIT` before `LC_CODE_SIGNATURE` via `KTNH_ASSETS_V1` (DEV: 57 entries; DIST: 56 entries; `Contents/Resources/assets/` removed; ad-hoc Apple signature verified with `codesign --verify --deep --strict --verbose=4`).
  - **iOS (`arm64`):** bundled inside `SchoolDays.app` (DEV includes `SPLASH.PNG` &amp; `prov=0`; DIST excludes `SPLASH.PNG` &amp; includes `prov=219`).
- **Unified visual identity:** all 14 packages use the exact same approved retail application icon source (`SHA-256 10ca2bcbdc583505bea7bc6cdf9271ce1e0c9f13947bd358f590876fefea18b0`), converted cleanly to `.ico` (Windows), Adaptive/Launcher PNGs (Android), 1024&times;1024 multi-resolution `.icns` (macOS), 32–256px Freedesktop hicolor PNGs (Linux), and 76–1024px `AppIcon` PNGs (iOS).
- **Unified `licenses/` &amp; `README.txt`:** every ZIP includes `README.txt`, `MANIFEST.json`, `SHA256SUMS.txt`, and the unified `licenses/` folder (`LICENSE`, `THIRD_PARTY_NOTICES.md`, `README-LICENSES.txt`, and all 19 third-party notices, plus Discord Social SDK notices on Android).

## 3. Automated CI & Verification Summary

| Platform | Arch | CI Runs (DEV / DIST) | Automated Verification Passed | Remaining Manual / Hardware QA |
|---|---|---|---|---|
| **Windows** | `x86_64` | Local MSVC 19.51 Release | Full CTest regression (DEV 117/117 &amp; incremental 6/6; DIST 14/14 &amp; incremental 7/7 incl. `SchoolDays.DistDebugAbsence`) | — (Reference baseline) |
| **Android** | `arm64-v8a` | Local Gradle + NDK 28 | Signed APKs (`signer_sha256: 5fd02870...`), Discord Social SDK `1.11.24259`, DIST 219-file auto-provisioning | — (Reference baseline) |
| **macOS** | `arm64`, `x86_64` | `47579643220` / `47579646892` (re-verified `47589205184` / `47589208826`) | Native `macos-15` &amp; `macos-15-intel` builds, `KTNH_ASSETS_V1` Mach-O embedding, 1024px `.icns`, `codesign --verify --deep --strict --verbose=4`, synthetic CTests | Interactive macOS desktop + MetalFX + 29-GPK playthrough + live Discord Desktop IPC |
| **Linux** | `x86_64`, `arm64` | `47579643230` / `47579646896` &amp; `47589205158` / `47589208777` | Native `ubuntu-24.04` (`x86_64`) &amp; `ubuntu-24.04-arm` (`aarch64`), `RUNPATH`, `ldd` (0 missing), 17–18 CTests (incl. `AF_UNIX` Discord IPC lifecycle + `SchoolDaysEmbeddedBinaryTest --expect-embedded` + `SchoolDays.DistDebugAbsence`), relocated Xvfb/Mesa smoke | Interactive X11/Wayland GUI, real GPU shaders, live official Discord Desktop client IPC, 29-GPK playthrough |
| **iOS** | `arm64` | `47579643385` / `47579646988` (re-verified `47589205164` / `47589208809`) | Native Xcode 16 `iphoneos` (unsigned) &amp; `iphonesimulator`, booted iPhone 17 Pro Simulator `--ios-selftest` (`ALL_PASS` on DEV), DIST `--help` zero DEV flags, portrait launcher (`1206x2622`), 0 crashes, `Info.plist` Discord URL/query schemes | Apple Developer signing, physical iPhone/iPad 29-GPK &amp; MetalFX QA, private linking of `discord_partner_sdk.xcframework` + Portal OAuth2 live test |

## 4. Optional Release Add-on (`LxH.GPK`)

- **Filename:** `LxH.GPK`
- **Size:** `237,329,938` bytes (`226.3 MB`)
- **SHA-256:** `772b501fc70ae89e52861378a99ff1b27d3c47eb20b2473836591069143edb64`
- **Installation:** place inside your `Packs/` directory alongside the 29 original School Days HQ `.GPK` files.
