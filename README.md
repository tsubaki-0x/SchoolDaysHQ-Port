<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/hero-chibi-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="docs/images/hero-chibi-light.png" />
    <img src="docs/images/hero-chibi-dark.png" width="210" alt="School Days HQ" />
  </picture><br />
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/signature-suzu-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="docs/images/signature-suzu-light.png" />
    <img src="docs/images/signature-suzu-dark.png" width="145" alt="Suzu" />
  </picture>
</p>

<p align="center">
  <img src="docs/images/hero-logo.png" width="440" alt="School Days HQ — Kotonoha Port v1.0.1" />
</p>

<p align="center">
  <strong>Cross-platform C++17 port of <em>School Days HQ v1.02</em> powered by the Kotonoha Engine.</strong><br />
  Clean player builds (DIST) for Windows, macOS, Linux, Android, and iOS — featuring a 5-language launcher, modern GPU upscaling, forced ASS subtitles, L&times;H support, and Discord Rich Presence.
</p>

<p align="center">
  <a href="https://github.com/tsubaki-0x/SchoolDaysHQ-Port/releases/latest/download/SchoolDaysHQ-v1.0.1-Windows-x86_64-DIST.zip"><img src="docs/images/download-windows.svg" width="208" height="56" alt="Download for Windows x86_64" /></a>&nbsp;
  <a href="https://github.com/tsubaki-0x/SchoolDaysHQ-Port/releases/latest/download/SchoolDaysHQ-v1.0.1-macOS-arm64-DIST.zip"><img src="docs/images/download-macos.svg" width="208" height="56" alt="Download for macOS Apple Silicon" /></a>&nbsp;
  <a href="https://github.com/tsubaki-0x/SchoolDaysHQ-Port/releases/latest/download/SchoolDaysHQ-v1.0.1-Linux-x86_64-DIST.zip"><img src="docs/images/download-linux.svg" width="208" height="56" alt="Download for Linux x86_64" /></a><br />
  <a href="https://github.com/tsubaki-0x/SchoolDaysHQ-Port/releases/latest/download/SchoolDaysHQ-v1.0.1-Android-arm64-v8a-DIST.apk"><img src="docs/images/download-android.svg" width="208" height="56" alt="Download for Android ARM64" /></a>&nbsp;
  <a href="https://github.com/tsubaki-0x/SchoolDaysHQ-Port/releases/latest/download/SchoolDaysHQ-v1.0.1-iOS-arm64-DIST.zip"><img src="docs/images/download-ios.svg" width="208" height="56" alt="Download for iOS ARM64" /></a>
</p>

<p align="center">
  <a href="https://github.com/tsubaki-0x/SchoolDaysHQ-Port/releases/latest"><strong>All downloads</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://github.com/tsubaki-0x/SchoolDaysHQ-Port/releases/latest/download/LxH.GPK">Download <code>LxH.GPK</code></a>
  &nbsp;&middot;&nbsp;
  <a href="https://github.com/tsubaki-0x/SchoolDaysHQ-Port/releases/latest/download/SHA256SUMS.txt"><code>SHA256SUMS.txt</code></a>
  &nbsp;&middot;&nbsp;
  <a href="CHANGELOG.md">Changelog</a>
  &nbsp;&middot;&nbsp;
  <a href="docs/BUILD-AUDIT.md">Build Audit</a>
</p>

---

### Powered by Kotonoha Engine

This port was built using **[Kotonoha](https://github.com/tsubaki-0x/Kotonoha)** (based on [Ruaneri-Portela/Kotonoha](https://github.com/Ruaneri-Portela/Kotonoha)), a modern modular **C++17 visual novel engine** built on **SDL3**, **Dear ImGui**, **FFmpeg**, and **libass**. Rather than relying on Windows emulation or Wine/Proton, Kotonoha reimplements the original game's virtual filesystem, GPK archive reader, animated video/audio pipeline, choices/flags, Replay, RouteMap, BackLog, and Save/Load system natively across desktop and mobile platforms.

All releases here are **clean distribution (`DIST`) player builds** — booting directly into the original game presentation with no engine splash screen or debug overlays.

> **Required game data:** Original commercial **School Days HQ v1.02** data (`Packs/` containing the 29 retail `.GPK` files) is **not** included in the build packages. Supply your own legally obtained `Packs/` folder; the optional `LxH.GPK` add-on is available directly in the [latest release](https://github.com/tsubaki-0x/SchoolDaysHQ-Port/releases/latest).

---

### Installation &amp; How to Play

Select your platform below to expand the step-by-step instructions:

<details>
<summary><strong>Windows (x86_64)</strong> — Extract, drop <code>Packs/</code>, and play</summary>

1. Download **`SchoolDaysHQ-v1.0.1-Windows-x86_64-DIST.zip`** and extract the entire folder (e.g. `C:\Games\SchoolDaysHQ\`).
   - Keep `SchoolDays.exe`, the 4 bundled DLLs (`kotonoha.dll`, `imgui.dll`, `SDL3.dll`, `SDL3_ttf.dll`), `game-assets/`, and `translations/` together.
   - Runtime assets and the Display Options overlay are embedded directly inside `SchoolDays.exe` (no external `assets/` folder is needed).
2. Copy your original **`Packs/`** folder (the 29 retail `.GPK` files) right next to `SchoolDays.exe`.
   - **Optional L&times;H:** download [`LxH.GPK`](https://github.com/tsubaki-0x/SchoolDaysHQ-Port/releases/latest/download/LxH.GPK) and place it **inside `Packs/`**.
3. Run **`SchoolDays.exe`**.
4. In the launcher:
   - Pick your launcher UI language (`EN / PT-BR / ES / RU / 简体中文`) below the music toggle.
   - Under **Options &rarr; Language**, choose your game translation and toggle **L&times;H** if `LxH.GPK` is present.
   - Under **Options &rarr; Display / Graphics**, select renderer (**Direct3D 11/12**, **OpenGL**, or **Software**) and upscaler (**MPV/GLSL**, **Linear**, **Auto**, or **None**).
   - Optional: enable **Discord Rich Presence** under **Options &rarr; General** (uses official local Windows Discord Desktop IPC; disabled by default).
5. Click **Start** to play.

</details>

<details>
<summary><strong>macOS (Apple Silicon <code>arm64</code> &amp; Intel <code>x86_64</code>)</strong> — macOS 15.0+, Metal &amp; MetalFX</summary>

1. Download the build matching your Mac from [All downloads](https://github.com/tsubaki-0x/SchoolDaysHQ-Port/releases/latest):
   - Apple Silicon (M1–M4): **`SchoolDaysHQ-v1.0.1-macOS-arm64-DIST.zip`**
   - Intel Mac: **`SchoolDaysHQ-v1.0.1-macOS-x86_64-DIST.zip`**
2. Extract keeping `SchoolDays.app`, `game-assets/`, and `translations/` side by side.
   - Runtime assets and the Display Options overlay are embedded directly inside `SchoolDays.app/Contents/MacOS/SchoolDays` (Mach-O), with an Apple ad-hoc code signature verified via `codesign --verify --deep --strict`.
3. Copy your original **`Packs/`** folder (29 `.GPK` files + optional [`LxH.GPK`](https://github.com/tsubaki-0x/SchoolDaysHQ-Port/releases/latest/download/LxH.GPK) inside `Packs/`) right next to `SchoolDays.app`.
4. **First launch (Gatekeeper):** because the app is ad-hoc signed rather than notarized with a paid Apple Developer ID, **Control-click** `SchoolDays.app` &rarr; **Open** &rarr; confirm. If macOS flags the download quarantine attribute, run inside the extracted folder:
   ```bash
   xattr -dr com.apple.quarantine SchoolDays.app
   ```
5. In the launcher, choose your language, **Metal** + **MetalFX** (recommended on Apple Silicon; OpenGL/MPV-GLSL and Software are also available), and optional **Discord Rich Presence**, then click **Start**.

</details>

<details>
<summary><strong>Linux (<code>x86_64</code> &amp; <code>arm64</code>)</strong> — glibc 2.35+, PipeWire/PulseAudio/ALSA, Wayland/X11, OpenGL &amp; MPV/GLSL</summary>

1. Download the build matching your CPU from [All downloads](https://github.com/tsubaki-0x/SchoolDaysHQ-Port/releases/latest):
   - PC / Steam Deck / Intel &amp; AMD: **`SchoolDaysHQ-v1.0.1-Linux-x86_64-DIST.zip`**
   - ARM64 / aarch64: **`SchoolDaysHQ-v1.0.1-Linux-arm64-DIST.zip`**
2. Extract with `unzip` (preserving POSIX symlinks inside `libs/`):
   ```bash
   unzip SchoolDaysHQ-v1.0.1-Linux-x86_64-DIST.zip
   cd SchoolDaysHQ-v1.0.1-Linux-x86_64-DIST
   ```
   - Runtime assets, window icon, and the Display Options overlay are embedded directly inside the `SchoolDays` ELF64 binary (zero exposed `assets/` or `overlay/` directories; relative `$ORIGIN/libs` `RUNPATH`).
   - Universal cross-distro portability: built on `glibc 2.35+` (Arch, Fedora, Ubuntu 22.04+, Debian 12+, Mint 21+, SteamOS, etc.) with PipeWire, PulseAudio, ALSA, JACK, sndio, OSS, native Wayland (`libdecor`), and full X11 loaded dynamically via `dlopen()` (plus automatic silent fallback if no audio device is present).
3. Copy your original **`Packs/`** folder (29 `.GPK` files + optional [`LxH.GPK`](https://github.com/tsubaki-0x/SchoolDaysHQ-Port/releases/latest/download/LxH.GPK) inside `Packs/`) beside the `SchoolDays` executable.
4. *(Optional)* Register the desktop entry and official application icons in `~/.local/share`:
   ```bash
   chmod +x SchoolDays install-desktop.sh
   ./install-desktop.sh
   ```
5. Launch **`./SchoolDays`** (or from your application menu).
   - **Discord Rich Presence** (opt-in under **Options &rarr; General**) supports native Discord Desktop, Flatpak, and Snap Unix IPC sockets.

</details>

<details>
<summary><strong>Android (<code>arm64-v8a</code>)</strong> — Signed APK, auto-provisioning &amp; Discord Social SDK</summary>

1. Download and install **`SchoolDaysHQ-v1.0.1-Android-arm64-v8a-DIST.apk`** (or download `SchoolDaysHQ-v1.0.1-Android-arm64-v8a-DIST.zip` containing the APK + manual fallback `SchoolDaysHQ/` folder + `licenses/`).
2. **First launch:** grant storage access when prompted; the app automatically provisions the 219 approved files (`game-assets/` + `translations/`) into `Download/SchoolDaysHQ/` using copy-if-missing (never overwriting your edits).
3. Copy your original **`Packs/`** folder (29 `.GPK` files + optional [`LxH.GPK`](https://github.com/tsubaki-0x/SchoolDaysHQ-Port/releases/latest/download/LxH.GPK) inside `Packs/`) into `Download/SchoolDaysHQ/Packs/` (or any folder selected in the **Files** tab).
4. Open **School Days HQ** (portrait launcher with 5 UI languages; gameplay runs in landscape `FULL` / `16:9` with native touch gestures).
   - **Discord Rich Presence** (opt-in under **Options &rarr; General**) uses the bundled official **Discord Social SDK 1.11.24259** and connects to the Discord Android app.
   - When updating later, install over the existing APK **without uninstalling** to preserve saves.

</details>

<details>
<summary><strong>iOS / iPadOS (<code>arm64</code>)</strong> — Unsigned IPA &amp; Xcode Simulator bundle (iOS 15.0+)</summary>

1. Download **`SchoolDaysHQ-v1.0.1-iOS-arm64-DIST.zip`** from [All downloads](https://github.com/tsubaki-0x/SchoolDaysHQ-Port/releases/latest).
   - Inside the ZIP:
     - `SchoolDaysHQ-v1.0.1-iOS-arm64-DIST-unsigned.ipa` — **unsigned** `arm64` device package.
     - `Simulator/SchoolDaysHQ-v1.0.1-iOS-arm64-DIST-simulator.zip` — ready-to-run `arm64` app bundle for Xcode Simulator on macOS.
     - `SchoolDaysHQ/` — external fallback copy of the 219 `game-assets/` and `translations/` files.
2. **Signing (required for physical iPhone/iPad):** the `.ipa` is intentionally unsigned (`CODE_SIGNING_ALLOWED=NO`). Sign and install it using your own Apple account via **Xcode**, **Apple Configurator**, **AltStore**, **SideStore**, or **Sideloadly**.
3. **Providing `Packs/` &amp; `LxH.GPK`:**
   - Place your original **`Packs/`** folder (29 `.GPK` files + optional [`LxH.GPK`](https://github.com/tsubaki-0x/SchoolDaysHQ-Port/releases/latest/download/LxH.GPK)) inside the iOS **Files** app at **`On My iPhone/iPad > School Days HQ > Packs`**, **or** pick an external folder in the native SwiftUI launcher's **Files** tab (`UIDocumentPicker` security-scoped bookmark, no full duplication needed).
   - The app automatically provisions the 219 `game-assets/` + `translations/` files into `Documents/SchoolDaysHQ/` on first launch (copy-if-missing, preserving user edits).
4. **Discord Rich Presence note for iOS:** the native OAuth2 + PKCE backend (`DiscordIOS.mm`), Keychain token storage, URL scheme (`discord-1575710571171684434`), and launcher UI toggle are implemented, but public-CI builds omit the proprietary `discord_partner_sdk.xcframework`. Rebuilding on macOS or via private CI secrets enables live iOS Discord RPC.

</details>

---

### Game Data, Translations &amp; Technical Reference

<details>
<summary><strong>Game Data (<code>Packs/</code> &amp; <code>LxH.GPK</code>), Languages &amp; Forced Subtitles</strong></summary>

#### Required Folder Layout
```text
<GameRoot>/
├── Packs/                  <-- Your legally owned 29 original School Days HQ v1.02 .GPK files
│   ├── Bg.GPK
│   ├── BGM.GPK
│   ├── Ini.GPK
│   ├── ... (29 retail GPKs total)
│   └── LxH.GPK             <-- Optional (download from Releases & drop inside Packs/)
├── game-assets/            <-- Included (school-days-hq.ktnroute, styles.ass, 198 forced_subtitles/*.ass)
└── translations/           <-- Included (10 JSON files + 9 translated Script/LxH GPK overlays)
```

- **Launcher UI Languages (5):** English, Português (Brasil), Español, Русский, 简体中文 — completely independent from the in-game translation language.
- **Included Game Translations:** 10 translation JSONs + 9 translated GPK overlays (`Script` and `LxH` variants) + 198 forced-subtitle v4 `.ass` tracks (`styles.ass` + `forced_subtitles/`).
- **`LxH.GPK` Add-on:** download [`LxH.GPK`](https://github.com/tsubaki-0x/SchoolDaysHQ-Port/releases/latest/download/LxH.GPK) (`237,329,938` bytes, SHA-256 `772b501fc70ae89e52861378a99ff1b27d3c47eb20b2473836591069143edb64`) and place it inside `Packs/`. Once detected, the launcher enables the L&times;H toggle and translated L&times;H overlays automatically.

</details>

<details>
<summary><strong>Complete Build Matrix &amp; Verification Audit</strong></summary>

#### Release Package Matrix (v1.0.1 — 7 DIST Packages + Standalone Android APK + `LxH.GPK`)
| Platform | Arch | Package | Renderers / Upscalers | Assets &amp; Icon | Discord RPC | Current Verification Status |
|---|---|---|---|---|---|---|
| **Windows** | `x86_64` | `SchoolDaysHQ-v1.0.1-Windows-x86_64-DIST.zip` | D3D11, D3D12, OpenGL, Software · MPV/GLSL, Linear, Auto, None | Embedded in `.exe` · Retail icon | Windows IPC (`DiscordWindows.cpp`) | Verified on Windows x64 + MSVC CTest |
| **Android** | `arm64-v8a` | `SchoolDaysHQ-v1.0.1-Android-arm64-v8a-DIST.{apk,zip}` | OpenGL ES, Software · Linear, Auto, None | Embedded in APK · Retail icon | Discord Social SDK `1.11.24259` | Signed APK (`5fd02870...`); hardware QA baseline |
| **macOS** | `arm64`, `x86_64` | `SchoolDaysHQ-v1.0.1-macOS-{arm64,x86_64}-DIST.zip` | Metal, OpenGL, Software · MetalFX, MPV/GLSL, Linear, Auto, None | Embedded in Mach-O (`KTNH_ASSETS_V1`) · 1024px `.icns` retail icon | Desktop IPC | CI built + Apple `codesign --verify --deep --strict` PASS; live Mac 29-GPK QA pending |
| **Linux** | `x86_64`, `arm64` | `SchoolDaysHQ-v1.0.1-Linux-{x86_64,arm64}-DIST.zip` | OpenGL, Software · MPV/GLSL, Linear, Auto, None | Embedded in ELF64 (`KTNH_ASSETS_V1`) · Retail hicolor icons | POSIX `AF_UNIX` IPC (native/Flatpak/Snap) | CI built (`glibc 2.35+`, dlopen PipeWire/Pulse/ALSA/Wayland/X11 audit + CTests + `AF_UNIX` + Xvfb/Mesa PASS); live desktop QA pending |
| **iOS** | `arm64` | `SchoolDaysHQ-v1.0.1-iOS-arm64-DIST.zip` | Metal, Software · MetalFX (iOS 16+), Linear, Auto, None | Bundled in `.app` · 6 retail AppIcon sizes | Backend ready (public CI omits proprietary SDK) | CI built + booted iPhone 17 Pro Simulator smoke PASS; signed physical device QA pending |

See [`docs/BUILD-AUDIT.md`](docs/BUILD-AUDIT.md) for full technical audit details, CI run IDs, binary verification evidence, and open hardware QA gates.

</details>

<details>
<summary><strong>Save Data Paths, SHA-256 Verification &amp; Licenses</strong></summary>

#### Save &amp; Configuration Locations
Updating the game folder or app package preserves your saves (`Save/`, `GlobalFlag.DAT`, `Config.DAT`, `settings.json`):

| Platform | Default Storage Path |
|---|---|
| **Windows** | `%APPDATA%\Kotonoha\schooldays\` |
| **macOS** | `~/Library/Application Support/Kotonoha/schooldays/` |
| **Linux** | `$XDG_DATA_HOME/Kotonoha/schooldays/` (default `~/.local/share/Kotonoha/schooldays/`) |
| **Android** | `Android/data/me.hirameki.kotonoha.schooldays.dist/files/` + selected game folder |
| **iOS / iPadOS** | App Container `Documents/Kotonoha/schooldays/` (visible in the Files app) |

#### Verifying Release Integrity (`SHA256SUMS.txt`)
- **Linux / macOS:**
  ```bash
  sha256sum -c SHA256SUMS.txt --ignore-missing
  # or on macOS:
  shasum -a 256 -c SHA256SUMS.txt --ignore-missing
  ```
- **Windows (PowerShell):**
  ```powershell
  Get-FileHash .\SchoolDaysHQ-v1.0.1-Windows-x86_64-DIST.zip -Algorithm SHA256
  ```

#### Source Code &amp; Licenses
- **Engine &amp; Port Source:** [`tsubaki-0x/Kotonoha`](https://github.com/tsubaki-0x/Kotonoha) (`hybrid` @ `9330a691`) — MIT License ([`LICENSE`](LICENSE)).
- **Third-Party Notices:** [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) and the unified `licenses/` folder shipped inside every release ZIP (SDL3, SDL3_ttf, FFmpeg, libass, FreeType, FriBidi, HarfBuzz, json-c, libiconv, libpng, zlib, Brotli, bzip2, PlutoVG, PlutoSVG, Anime4K, ArtCNN, and Discord Social SDK notices on Android).

</details>

---

### Author's Note &amp; Credits

This port is the result of a long, personal labor of love maintained by **Suzu** ([`@tsubaki-0x`](https://github.com/tsubaki-0x)).

Bringing *School Days HQ* natively to Windows, macOS, Linux, Android, and iOS took countless hours of reverse-engineering, debugging, testing, and refining every detail — from animations, video/audio timing, Replay, RouteMap, BackLog, and `Config.DAT` persistence to multilingual launcher ergonomics, forced subtitles, L&times;H compatibility, upscaling, and Discord Rich Presence. Every decision along the way was guided by a single goal: **deep respect and fidelity to the original game**, so it can be experienced cleanly and faithfully on modern hardware for years to come. Thank you to everyone who enjoys, tests!

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/signature-suzu-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="docs/images/signature-suzu-light.png" />
    <img src="docs/images/signature-suzu-dark.png" width="115" alt="— Suzu" />
  </picture>
</p>
