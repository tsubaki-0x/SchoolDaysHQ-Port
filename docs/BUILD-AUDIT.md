# Build & Parity Audit — School Days HQ v1.02 (Kotonoha Port v1.0.2 — DIST)

This document records the exact provenance, binary verification, CI pipeline evidence, and honest testing status of every clean player (`DIST`) package published in Release [`v1.0.2`](https://github.com/tsubaki-0x/SchoolDaysHQ-Port/releases/tag/v1.0.2).

## 1. Source Provenance (`tsubaki-0x/Kotonoha`)

- **Source Branch:** `hybrid` (`db3f15b498773313049fd6a6f21c195cc5f38881` — unified across ALL 5 platforms: audited & 1:1 GPK↔JSON repaired localizations for `pt-BR`, `ru`, `zh-CN`, and `es`; safe SHA-256-matched automatic translation upgrade provisioning on Android & iOS preserving custom user edits; unified SemVer `1.0.2` metadata; plus all prior `v1.0.1` launcher dropdown contrast fixes and 5-platform super-audit hardening with zero edits in Kotonoha Engine `lib/`/`modules/`).
- **Build Profile (`DIST`):** `KOTONOHA_DISTRIBUTION_BUILD=ON`, `KOTONOHA_ENABLE_MCP=OFF`, `KOTONOHA_DEV_CONTROL=OFF`, `KOTONOHA_ENABLE_PLAYER_DUBBING=OFF`, `EngineSplashCompiled = false` (`SPLASH.PNG` excluded), `DebugOverlay` and diagnostic CLI options compiled out.

## 2. Package Architecture & Standardization

All 7 release packages follow a single technical specification:
- **Naming convention:** `SchoolDaysHQ-v1.0.2-<OS>-<Architecture>-DIST.zip`
- **Audited `v1.0.2` Translations (`translations/` — verified by SHA-256 inside all 7 DIST ZIPs, Android DIST APK `assets/school-days-provisioning/`, and iOS DIST IPA `Payload/SchoolDays.app/school-days-provisioning/`):**
  - `pt-BR` (`Script - Brazilian.GPK` `7a093b5c...` + `pt-BR.json` `2ede4da8...`): `1,032` slots fixed across `551` scenes, `22` speaker tags restored, `0` orphans.
  - `ru` (`Script - Russian.GPK` `dc984a03...` + `ru.json` `fdb6fea2...`): `670` GPK / `667` JSON slots fixed across `430` scenes (`41` choices), `0` orphans, `03-kb-d10:L29` preserved.
  - `zh-CN` (`Script - chinese-compatible.GPK` `51c28f52...` + `zh-CN.json` `51dcb4db...`): `2` shifted scenes realigned (`05-se-g00`, `05-5o-g04`), `13` kana leaks replaced, `0` orphans.
  - `es` (`Script - Spanish.GPK` `eacecd5c...` + `es.json` `0cbc378f...`): `4` shifted/swapped scenes realigned (`04-kc-e01`, `01-1s-h00`, `04-sa-l08`, `03-kb-o03`), `2` newline drifts fixed, `269` legacy LxH orphans removed.
- **Synchronized Semantic Versioning (`1.0.2`):**
  - **Windows (`x86_64`):** `VS_VERSION_INFO` `FileVersion = 1.0.2`, `ProductVersion = 1.0.2`; embedded runtime assets & Display Options overlay; `WINDOWS_GUI` subsystem; Win32 `<activeCodePage>UTF-8</activeCodePage>` manifest; light Options dropdown theme (`>= 10:1` WCAG AAA contrast).
  - **Android (`arm64-v8a`):** `versionName = 1.0.2-dist`, `versionCode = 1000200`, `me.hirameki.kotonoha.schooldays.dist`, identical `signer_sha256: 5fd02870b2128e5ac57173d2b9090ae75948c63658c7e8db8cf497773eeee34f` (in-place upgrade preserving saves), `SchoolDaysProvisioning.java` safe hash-matched upgrade of official `v1.0.0`/`v1.0.1` translations, 219 auto-provisioned files (all 8 repaired `v1.0.2` files verified inside APK), 100% 16 KiB `PT_LOAD` ELF alignment, Discord Social SDK `1.11.24259`.
  - **Linux (`x86_64` &amp; `arm64`):** embedded inside `SchoolDays` ELF64 via `KTNH_ASSETS_V1` (56 entries, `SPLASH.PNG` excluded; 0 exposed `assets/` or `overlay/`; `RUNPATH=$ORIGIN/libs:$ORIGIN`; POSIX symlinks preserved; `glibc 2.35+` / `GLIBCXX 3.4.30`; `libSDL3.so` dynamically loads audio/display drivers via `dlopen()`).
  - **macOS (`arm64` &amp; `x86_64`):** `CFBundleShortVersionString = 1.0.2`, `CFBundleVersion = 1.0.2`; embedded inside `SchoolDays.app/Contents/MacOS/SchoolDays` Mach-O (`KTNH_ASSETS_V1`, 56 entries, `SPLASH.PNG` excluded); public `school-days-hq.ktnroute` + `styles.ass` bundled in `Contents/Resources/game-assets/`; ad-hoc Apple signature verified with `codesign --verify --deep --strict --verbose=4`.
  - **iOS (`arm64`):** `CFBundleShortVersionString = 1.0.2`, `CFBundleVersion = 1000200`, `me.hirameki.kotonoha.schooldays.dist`; `SchoolDaysIOSProvisioning.swift` safe hash-matched upgrade verified on real `arm64` Simulator (`[SchoolDaysIOSSelfTest] ALL_PASS`); 219 auto-provisioned files (all 8 repaired `v1.0.2` files verified inside unsigned DIST IPA).
- **Unified visual identity:** all 7 packages use the exact same approved retail application icon source (`SHA-256 10ca2bcbdc583505bea7bc6cdf9271ce1e0c9f13947bd358f590876fefea18b0`).
- **Unified `licenses/` &amp; `README.txt`:** every ZIP includes `README.txt`, `MANIFEST.json`, `SHA256SUMS.txt`, and the unified `licenses/` folder.

## 3. Automated CI & Verification Summary (`v1.0.2`)

| Platform | Arch | CI Run (DIST) | Automated Verification Passed | Remaining Manual / Hardware QA |
|---|---|---|---|---|
| **Windows** | `x86_64` | Local MSVC 19.51 Release (`db3f15b4`) | DIST CTests PASS (`SchoolDays.LauncherTheme`, `SchoolDays.DistDebugAbsence`) + DEV 118/118 applicable CTests PASS + `WINDOWS_GUI`, UTF-8 manifest &amp; `1.0.2` PE VersionInfo verified + all 8 `v1.0.2` translation hashes verified | Interactive real-GPU playthrough of `v1.0.2` |
| **Android** | `arm64-v8a` | Local Gradle 8.14.5 + NDK 28 (`db3f15b4`) | Signed APK (`versionCode=1000200`, `versionName=1.0.2-dist`, `signer_sha256: 5fd02870...`), Discord Social SDK `1.11.24259`, 219-file auto-provisioning (all 8 `v1.0.2` translation hashes verified inside APK), 100% 16 KiB `PT_LOAD` ELF compliance | Physical Android device QA of `v1.0.2` (in-place upgrade + live translation check) |
| **macOS** | `arm64`, `x86_64` | `49071440259` (DEV `49067032209`) | Native `macos-15` &amp; `macos-15-intel` builds, `Info.plist` `1.0.2` verified, `KTNH_ASSETS_V1` Mach-O embedding, 1024px `.icns`, `codesign --verify --deep --strict --verbose=4`, `SchoolDays.DistDebugAbsence`, all 8 `v1.0.2` translation hashes verified | Interactive macOS desktop + MetalFX + 29-GPK playthrough + live Discord Desktop IPC |
| **Linux** | `x86_64`, `arm64` | `49066392354` (DEV `49065935070`) | Native `ubuntu-22.04` (`x86_64`) &amp; `ubuntu-22.04-arm` (`aarch64`), `GLIBC 2.35` / `GLIBCXX 3.4.30`, `libSDL3.so` `DT_NEEDED`=`libc+libm` only, headless no-audio fallback PASS, CTests + `SchoolDays.DistDebugAbsence` + relocated Xvfb/Mesa smoke + all 8 `v1.0.2` translation hashes verified | Interactive X11/Wayland GUI, real GPU shaders, live Discord Desktop IPC, 29-GPK playthrough |
| **iOS** | `arm64` | `49078065942` (DEV `49076930702`) | Native Xcode 16 `iphoneos` (unsigned) &amp; `iphonesimulator`, IPA `Info.plist` `1.0.2` (`1000200`) verified, booted iPhone Simulator DIST smoke + DEV `--ios-selftest` `ALL_PASS` (including hash-matched provisioning upgrade test), all 8 `v1.0.2` translation hashes verified inside IPA | Apple Developer signing, physical iPhone/iPad 29-GPK &amp; MetalFX QA, private linking of `discord_partner_sdk.xcframework` |

## 4. Optional Release Add-on (`LxH.GPK`)

- **Filename:** `LxH.GPK`
- **Size:** `237,329,938` bytes (`226.3 MB`)
- **SHA-256:** `772b501fc70ae89e52861378a99ff1b27d3c47eb20b2473836591069143edb64`
- **Installation:** place inside your `Packs/` directory alongside the 29 original School Days HQ `.GPK` files.
