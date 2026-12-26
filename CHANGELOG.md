# Changelog — School Days HQ v1.02 (Kotonoha Port)

All notable releases of the clean player (`DIST`) builds are documented in this file following [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/) and [Semantic Versioning 2.0.0](https://semver.org/).

Starting with [`v1.0.1`](https://github.com/tsubaki-0x/SchoolDaysHQ-Port/releases/tag/v1.0.1), every binary update ships under a new immutable SemVer release tag; earlier [`v1.00`](https://github.com/tsubaki-0x/SchoolDaysHQ-Port/releases/tag/v1.00) remains archived as-is.

---

## [Unreleased]

---

## [v1.0.3] — 2026-12-25

**Release:** [`v1.0.3`](https://github.com/tsubaki-0x/SchoolDaysHQ-Port/releases/tag/v1.0.3) · **Source:** [`tsubaki-0x/Kotonoha`](https://github.com/tsubaki-0x/Kotonoha) (`hybrid` @ `af423730`) · **Platforms updated:** Windows (`x86_64`), Android (`arm64-v8a`), macOS (`arm64`, `x86_64`), Linux (`x86_64`, `arm64`), iOS (`arm64`).

### Fixed
- **Replay Data (`PlayData`) 100% retail `SCHOOLDAYS HQ.exe` v1.02 parity (`FUN_00431740`) across all 5 platforms:**
  - **Continuous "movie mode" choice replay:** kept the native `+0x98` replay latch armed across automatic `tag4` choice replays at `SetSELECT` `endTick` instead of consuming it on the first choice (`00-00-A03`), so every recorded choice along the entire route replays automatically to the ending.
  - **Authentic `SetSELECT` timing, `AUTO` precedence & manual takeover:** removed the premature instant commit at `SetSELECT` `startTick` so choice prompts display normally; at `endTick`, recorded `tag4` choices take precedence even over `AUTO` mode (`+0x134`), while manually clicking an option before `endTick` commits the player's override and disarms Replay Data (`vtable +0x94(0)`), restoring interactive control for subsequent choices.
  - **Speed override, HUD badge, Feel meter, Episode telops & L×H parity:** gated the `1x` speed override on `SetSELECT` open to `!config.autoMode`; synced the top-bar **`REPLAY`** indicator badge with `ChoiceReplayLatchArmed()` so it clears immediately upon manual takeover; enabled Feel meter animations (`001`/`002` + `SeUp`/`SeDown`), Episode 1–6 telops, and L×H epilogue fades during Replay Data (keeping them disabled only in isolated H-Scene Replay); and auto-resolved `BlockedChoice` in `SchoolDaysPlayDataSession::AdvanceAfterSceneEnd()`.
  - **Automated regression coverage:** expanded `SchoolDaysPlayDataSessionTest` (multi-choice `tag4` replay across 2 real physical choices, `AUTO` override, manual disarm, `RestartFromRecordedChoiceOracle`, `BlockedChoice`) and `SchoolDaysNextChoiceRuntimeTest` (`TestPlayDataChoiceParityAndAutoPrecedence`), plus live real-GPU Windows QA.

### Changed
- **Unified Semantic Versioning (`1.0.3`) across all 5 platforms:** synchronized package names, Windows PE `VS_VERSION_INFO` (`1.0.3`), macOS `CFBundleShortVersionString` (`1.0.3`), iOS `MARKETING_VERSION = 1.0.3` / `CURRENT_PROJECT_VERSION = 1000300`, and Android `versionName = 1.0.3-dist` / `versionCode = 1000300` (preserving the exact same Android signing key `5fd02870...` for seamless upgrades without losing saves).

---

## [v1.0.2] — 2026-12-13

**Release:** [`v1.0.2`](https://github.com/tsubaki-0x/SchoolDaysHQ-Port/releases/tag/v1.0.2) · **Source:** [`tsubaki-0x/Kotonoha`](https://github.com/tsubaki-0x/Kotonoha) (`hybrid` @ `db3f15b4`) · **Platforms updated:** Windows (`x86_64`), Android (`arm64-v8a`), macOS (`arm64`, `x86_64`), Linux (`x86_64`, `arm64`), iOS (`arm64`).

### Fixed
- **Brazilian Portuguese (`Script - Brazilian.GPK` & `pt-BR.json`):** completed a 100% line-by-line audit against retail English `Script.GPK` (`30,968` KTRF dialogue/choice slots across `1,855` scenes), fixing **`1,032` text and choice slots** across `551` scenes (contextual MTL corrections, Kotonoha/Sekai/Makoto voice & register consistency, ambiguous/inverted choices, dropped lines, and `22` restored `field[1]` speaker tags for `styles.ass`), bringing `pt-BR.json` into 1:1 GPK parity and removing `121` stale fallback keys.
- **Russian (`Script - Russian.GPK` & `ru.json`):** completed a 3-layer deep audit (100% line-by-line + 14 deterministic scanners + 100% of all `485/485` `SetSELECT` choices), fixing **`670` GPK / `667` JSON slots** across `430` scenes — including `41` choices (such as the literal `Yes`/`No` route swap in `05-a0-h00`), restoring `2` dropped email/quote blocks (`04-se-d04`, `05-a2-b00`) and `200+` dropped `....^` spoken dialogue lines, eliminating all `6` mid-line `^` ORS markers, `12` Latin-in-Cyrillic homoglyphs, `3` Japanese residual characters, and `81` orphan keys while preserving the engine-authorized extra voice subtitle `03-kb-d10:L29`.
- **Simplified Chinese (`Script - chinese-compatible.GPK` & `zh-CN.json`):** re-aligned both shifted scenes (`05-se-g00` Node `1830`, `52` lines shifted `+1`; `05-5o-g04` Node `1353`, `8` lines shifted `-1`), replaced all `13` Japanese Hiragana/Katakana leaks, and restored the elided desk note (`00-00-a03:L15`) in 1:1 GPK↔JSON parity.
- **Spanish (`Script - Spanish.GPK` & `es.json`):** re-aligned `4` shifted/swapped scenes (`04-kc-e01` 7-line cyclic rotation, `01-1s-h00` 2-line shift, `04-sa-l08` Sekai/Setsuna swap, `03-kb-o03` Kotonoha/Makoto swap), fixed `2` literal-newline GPK↔JSON drifts (`00-00-f00`, `01-00-a00`), restored `3` omitted/misaligned lines (`01-1s-b00`, `01-1s-g00`, `05-a2-b00`), normalized `es.json` to `LF`, and removed `269` legacy LxH orphan keys (already handled by `es-lxh.json`).

### Changed
- **Safe automatic translation upgrades on Android & iOS (`SchoolDaysProvisioning.java` & `SchoolDaysIOSProvisioning.swift`):** first-run provisioning now bundles all updated `v1.0.2` translations (`219` files) and atomically upgrades untouched official `v1.0.0`/`v1.0.1` translation files matched by exact SHA-256 hash — while strictly preserving any custom user-edited translation files (covered by automated regression testing in `SchoolDaysIOSSelfTest.swift` on real `arm64` iOS Simulator).
- **Unified Semantic Versioning (`1.0.2`) across all 5 platforms:** synchronized package names, Windows PE `VS_VERSION_INFO` (`1.0.2`), macOS `CFBundleShortVersionString` (`1.0.2`), iOS `MARKETING_VERSION = 1.0.2` / `CURRENT_PROJECT_VERSION = 1000200`, and Android `versionName = 1.0.2-dist` / `versionCode = 1000200` (preserving the exact same Android signing key `5fd02870...` for seamless upgrades without losing saves).

---

## [v1.0.1] — 2026-12-07

**Release:** [`v1.0.1`](https://github.com/tsubaki-0x/SchoolDaysHQ-Port/releases/tag/v1.0.1) · **Source:** [`tsubaki-0x/Kotonoha`](https://github.com/tsubaki-0x/Kotonoha) (`hybrid` @ `9330a691`) · **Platforms updated:** Windows (`x86_64`), Android (`arm64-v8a`), macOS (`arm64`, `x86_64`), Linux (`x86_64`, `arm64`), iOS (`arm64`).

### Fixed
- **Desktop launcher Options dropdown contrast (`Windows`, `Linux`, `macOS`) ([#1](https://github.com/tsubaki-0x/SchoolDaysHQ-Port/issues/1)):** fixed dark-on-dark unreadable dropdown menus inside the launcher **Options** tabs (`Display`, `Graphics`, `General`, `Language`) where `ImGuiCol_PopupBg` inherited Kotonoha's dark engine theme behind dark Options text (`~1.06:1` contrast). All Options popups, active frames, hovered/selected/active combo items, checkmarks, sliders, scrollbars, separators, and popup borders now use a unified light School Days palette (`>= 10:1` WCAG AAA contrast on dropdown popups), guarded by the new automated `SchoolDays.LauncherTheme` CTest.
- **Android launcher Spinner & theme contrast (`arm64-v8a`):** added a dedicated light `Theme.SchoolDays.Setup` (`Theme.Material3.Light.NoActionBar`) and explicit dark-ink-on-white Spinner layouts (`sd_spinner_item.xml`, `sd_spinner_dropdown_item.xml`) so dropdowns and setup dialogs stay legible across all OEM/Dark Mode themes (including Xiaomi HyperOS).
- **iOS launcher Dark Mode contrast (`arm64`):** locked `SchoolDaysIOSLauncherView` to `.preferredColorScheme(.light)` so `brandInk` headings, `Picker` dropdowns, and `Menu` sheets remain high-contrast when iOS System Dark Mode is active.

### Changed
- **Unified Semantic Versioning (`1.0.1`) across all 5 platforms:** synchronized package names, Windows PE `VS_VERSION_INFO` (`1.0.1`), macOS `CFBundleShortVersionString` (`1.0.1`), iOS `MARKETING_VERSION = 1.0.1` / `CURRENT_PROJECT_VERSION = 1000100`, and Android `versionName = 1.0.1-dist` / `versionCode = 1000100` (preserving the exact same Android signing key `5fd02870...` for seamless in-place upgrades without losing saves).

---

## [v1.00 — Update 2] — 2026-12-07

**Source:** [`tsubaki-0x/Kotonoha`](https://github.com/tsubaki-0x/Kotonoha) (`hybrid` @ `6505ed93`) · **Platforms updated:** Windows (`x86_64`), Android (`arm64-v8a`), macOS (`arm64`, `x86_64`), Linux (`x86_64`, `arm64`), iOS (`arm64`).

### OP/ED Forced Subtitles & Localization ([#1](https://github.com/tsubaki-0x/SchoolDaysHQ-Port/issues/1))
- **Universal OP/ED subtitle sync fix:** OP/ED forced `.ass` subtitles now track the active scene's story clock (`elapsed`) instead of an independent wall-clock timer — staying synchronized across **Pause**, opening **Options / Save / Load / RouteMap / Exit** without pausing, **fast-forward / acceleration (`2x`–`32x`)**, **seek / rewind**, and **video buffering**.
- **Localized OP credits across all non-Portuguese languages:** replaced leftover Portuguese credits across all **165** non-PT `.ass` forced subtitle files (`en/`, `es/`, `ru/`, `zh-CN/`, and root legacy `en`), with automated zero-leak verification across every release package and the Android auto-provisioning payload.

### Cross-Platform Runtime, Audio, Video & Upscaler Hardening
- **Audio/video lifecycle & null-safety:** added `try/catch`, `isOpen()`, and null-channel guards across launcher title BGM and gameplay audio/video playback, paused media during `waitForDueMedia` and backgrounding (`pauseForBackground`/`resumeFromBackground`), fixed WMV-to-WMV handoff prematurely closing incoming movie subtitles, and added defensive unity gain checks to prevent volume squaring on fullscreen/settings toggles.
- **Upscaler & GPU rendering:** eliminated double MPV/MetalFX upscaling passes and synchronous GPU readback stalls on composite/ABC overlay paths; added `SDL_EVENT_RENDER_DEVICE_RESET` and `SDL_EVENT_RENDER_TARGETS_RESET` recovery.
- **Input, menus & timing:** restored gameplay handoff when cancelling Exit via `ESC` or on panel render failure, gated `ReturnToTitle` shortcut while in end mode, clamped frame `delta <= 0.10s` universally, removed `speed > 1.0` restriction on `SetSELECT` arrival clamping, and paused the title movie clock while modals or background state are active.
- **Saves, config & archive durability:** switched `Config.DAT` and `Save/` slot writes to atomic replacement, added automatic `.corrupt` backup + clean defaults recovery if `Config.DAT` is damaged, hardened Replay availability scan against a single corrupt save slot, bounded `FlgH` entry counts, replaced upfront GPK `InflateExact` pre-allocation with bounded 64 KiB chunked inflation (512 MiB cap), and fixed a 32-bit unsigned overflow check in window ICO parsing.

### Platform-Specific Improvements
- **Windows (`x86_64`):**
  - Embedded Win32 `<activeCodePage>UTF-8</activeCodePage>` application manifest in `SchoolDays.exe` to prevent non-ASCII path issues on Windows 10 1903+ / Windows 11.
  - Restricted the launcher renderer picker to vetted backends (`OpenGL`, `Direct3D 12`, `Direct3D 11`, `Software`) with automatic startup renderer fallback (`Automatic` → `Software` without VSync) and disabled VSync automatically when selecting `Software`.
  - Fixed shutdown ordering so the SDL window closes before joining the `DiscordPresence` worker thread.
- **Linux (`x86_64` & `arm64`):**
  - Fixed launcher window icon and localized window title not applying on initial open.
  - Mapped `General → FULL` mode to Borderless fullscreen, added automatic startup renderer fallback, and enabled case-insensitive `Packs/` and `translations/` directory discovery.
- **macOS (`arm64` & `x86_64`):**
  - Bundled `school-days-hq.ktnroute` and `styles.ass` inside `SchoolDays.app/Contents/Resources/game-assets/` so the app bundle remains self-contained even if moved.
  - Enabled native desktop error dialogs, sibling `Packs/` auto-discovery beside `SchoolDays.app`, `--no-launcher` display seeding, and 4:3 presentation height scaling.
- **Android (`arm64-v8a`):**
  - Added case-insensitive SAF folder/file lookup and moved staged SAF sessions to `getNoBackupFilesDir()` to prevent OS cache eviction during long playthroughs.
  - Fixed launcher `MediaPlayer` leak on failed `prepare()` and added `resumed` lifecycle guard so async SAF BGM cannot overlap gameplay.
  - Hardened 219-file auto-provisioning (`includeEmptyDirs = false`, empty-directory handling, 0-byte leftover replacement, non-fatal fallback), preserved ISO-8859-1 / `\r` lines in `Config.DAT` with corrupt backup, added full `android:configChanges` on `GameActivity` and `SchoolDaysSetup`, and verified 100% 16 KiB `PT_LOAD` ELF compliance.
- **iOS (`arm64`):**
  - Isolated launcher Title BGM decoding via local `SchoolDaysGpkArchive` instances (never touching the global gameplay VFS mount) with `decodeQueue` drain on dismiss.
  - Added full `AVAudioSession` interruption, route-change, and `AVAudioEngine` configuration-change recovery.
  - Added background pause/resume lifecycle hooks, `SDL_HINT_MAIN_CALLBACK_RATE` frame pacing, safe landscape orientation handoff, error recovery back to the launcher on launch failure, non-blocking async first-run provisioning, MetalFX availability fallback + render-scale clamping, security-scoped bookmark cleanup (`deinit`), and ISO-8859-1 `\r`-safe `Config.DAT`.

### Expected Retail Behaviors (Clarified — Not Bugs)
- Selecting **4:3** aspect ratio in widescreen fullscreen stretches/squashes horizontally, matching the original Windows *School Days HQ v1.02* retail behavior.
- **Feel meter** bars extending slightly past the meter edge at very high character affinity values matches the original retail behavior.

---

## [v1.00 — Update 1 (Linux Audio & Cross-Distro Fix)] — 2026-12-06

**Source:** [`tsubaki-0x/Kotonoha`](https://github.com/tsubaki-0x/Kotonoha) (`hybrid` @ `df865f10`) · **Platforms updated:** Linux (`x86_64`, `arm64`).

- **Fixed `No available audio device` startup crash on Linux ([#1](https://github.com/tsubaki-0x/SchoolDaysHQ-Port/issues/1)):** switched Linux builds from vcpkg's minimal SDL3 build to pinned SDL3/SDL3_ttf submodules with **all Linux audio and display backends dynamically loaded via `dlopen()`** (`PipeWire`, `PulseAudio`, `ALSA`, `JACK`, `sndio`, `OSS`, native `Wayland` + `libdecor`, and full `X11`; `libSDL3.so` `DT_NEEDED` = `libc` + `libm` only).
- **Broader distro compatibility (`glibc 2.35+`):** migrated Linux CI from Ubuntu 24.04 (`glibc 2.39`) to Ubuntu 22.04 (`glibc 2.35` / `GLIBCXX 3.4.30`) for compatibility across Arch Linux, Fedora, Ubuntu 22.04+, Debian 12+, Linux Mint 21+, Pop!_OS 22.04+, openSUSE, and SteamOS.
- **Headless / no-audio resilience:** added automatic last-resort silent `dummy` audio driver fallback so the game never aborts on systems without an active audio daemon.

---

## [v1.00 — Initial Release] — 2026-12-06

**Source:** [`tsubaki-0x/Kotonoha`](https://github.com/tsubaki-0x/Kotonoha) (`hybrid` @ `fcd0c940`).

- Initial clean player (`DIST`) release of **School Days HQ v1.02 — Kotonoha Port v1.00** across **5 platforms** (7 ZIP packages + standalone signed Android APK + optional `LxH.GPK` add-on):
  - Windows (`x86_64`), macOS (`arm64` & `x86_64`), Linux (`x86_64` & `arm64`), Android (`arm64-v8a`), and iOS (`arm64` unsigned IPA + Xcode Simulator).
- Embedded runtime assets & Display Options overlay (`KTNH_ASSETS_V1` on Linux ELF64 / macOS Mach-O; compiled-in on Windows `.exe` / Android APK), 5-language launcher (`EN`, `PT-BR`, `ES`, `RU`, `zh-CN`), 10 JSON + 9 translated GPK overlays, 198 forced-subtitle v4 `.ass` tracks, GPU upscaling (`MetalFX` / `MPV-GLSL` / `Linear`), and opt-in Discord Rich Presence.
