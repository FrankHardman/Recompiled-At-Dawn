# God of War: Origins Collection — Recompiled At Dawn

<a href="https://recomplauncher.com"><picture><source media="(prefers-color-scheme: dark)" srcset="https://recomplauncher.com/assets/press/launcher/badge-light.svg"><img alt="Get it on RecompLauncher" src="https://recomplauncher.com/assets/press/launcher/badge-dark.svg" height="48"></picture></a>

An ahead-of-time (AOT) **native Windows x64 static recompilation port** of *God of War: Origins Collection* (PlayStation 3, **US `BCUS98289` v1.00**), covering both *God of War: Chains of Olympus* and *God of War: Ghost of Sparta*, plus a native host player for the disc's *God of War: Game Directors Live* 1080p bonus documentary.

This repository hosts official **prebuilt Windows x64 binary releases**, documentation, release checksums, RecompLauncher metadata, third-party license notices, and community issue tracking.

> [!IMPORTANT]
> **Bring Your Own Game & Legal Notice**
>
> **Zero copyrighted game code, executables, artwork, audio, video, or disc assets are hosted in this repository or distributed in releases.**
> - Artwork, launcher music, trophy icons/metadata, and game data are read at runtime from your own legally obtained US `BCUS98289` v1.00 `.dec.iso` or extracted `PS3_GAME` folder without modifying your files.
> - *God of War* is a trademark of Sony Interactive Entertainment. This is an independent fan preservation project not affiliated with Sony, Santa Monica Studio, or Ready At Dawn Studios.

---

## Features

- **Native Windows x64 Static Recompilation (Not an Emulator):**
  - *God of War: Chains of Olympus* and *God of War: Ghost of Sparta* statically recompiled ahead-of-time into native x86-64 Windows executables.
  - Native 1080p host player (`OriginsBonusVideo.exe`) for the disc's *God of War: Game Directors Live* roundtable documentary (`DATA000.MP4`).
- **Direct3D 12 Graphics & Post-Processing:**
  - True internal render scaling from **sub-720p (`360p` / `540p`) up to `5K`** (`50%`–`400%`), anisotropic filtering (up to `16x`), RCAS sharpening, color vibrance, fast first-time shader loading with eliminated repeat-run pipeline stutter, improved VRAM management for integrated GPUs, and a working **Disable Bloom** toggle.
  - **Anti-aliasing:** `Off`, `SMAA`, or `AMD FSR 3.1 Native AA`.
  - **Frame Generation:**
    - **AMD FSR 3.1 Frame Generation** (`2x`, `3x`, `4x` multiplier).
    - **Optional NVIDIA DLSS Frame Generation** via Streamline SDK `v2.14.16` (zero NVIDIA proprietary binaries are bundled; users on RTX 40-series+ GPUs can accept NVIDIA's RTX SDKs License inside the launcher to automatically download the official runtime DLLs from `NVIDIA-RTX/Streamline`).
  - **Hardware Presets & Locked Frame Pacing:** Tuned `Low-end PC` (`540p` / `30 FPS`, for 4-core laptops & integrated GPUs), `Handheld` (`720p` / `60 FPS` / `Borderless Fullscreen`), `Balanced` (`1080p` / `60 FPS`), `High` (`1440p` / `60 FPS`), and `Ultra` (`4K` / `60 FPS`) presets with `1280×800 (16:10)` window support and locked `30 / 40 / 45 / 60 FPS` caps.
- **Native Desktop & Controller-Friendly Big Picture Launchers (Zero Python):**
  - Two native Windows x64 launchers with no Python or external runtimes required: **`God of War Origins Launcher.exe`** (8-page desktop UI) and **`God of War Origins Big Picture.exe`** (10-foot controller-native UI for handhelds and living-room TVs with a built-in gamepad disc/ISO browser).
  - Stream *Chains of Olympus*, *Ghost of Sparta*, and *Bonus Video* directly from your `.dec.iso` / `.iso` with **no virtual disc mounting required**.
- **Dual Trophy Sets & PS3-Style Pop-Up:**
  - Full support for all **72 trophies** across both disc sets (`NPWR02070_00` for *Chains of Olympus* and `NPWR02071_00` for *Ghost of Sparta*), including automatic Platinum unlock and an in-game PS3-style notification toast and chime.
- **Controls, Big Picture In-Game Overlay, Saves & Automatic Updates:**
  - Plug-and-play Xbox, DualShock 4, and DualSense gamepad support (with rumble) alongside fully remappable keyboard & mouse bindings.
  - Full **Big Picture In-Game Overlay**: press **Home / Guide** (default), **`START + SELECT`**, any **Custom combination** configured in Controls, or **`F1`** to adjust graphics settings live, switch games, restart, or exit cleanly — alongside **`F11`** / **`Alt+Enter`** for borderless full screen.
  - Automatic save backups before launch and on checkpoints, plus one-click restore and `.zip` save export/import under `origins-recomp\origins\gamedata\`.
  - Built-in **automatic updater** (**About → Updates**): downloads only changed files instead of the full archive (saving ~70% bandwidth) while keeping saves, settings, trophies, and caches intact, and automatically yields to [RecompLauncher](https://recomplauncher.com) when launched through it.

---

## Quick Start (Ready-to-Play Windows Release)

1. Download **`Recompiled-At-Dawn-v1.2.1-win64.zip`** and **`Recompiled-At-Dawn-v1.2.1-win64.zip.sha256`** from the [Releases](https://github.com/FrankHardman/Recompiled-At-Dawn/releases) page (or install directly through [RecompLauncher](https://recomplauncher.com) with Easy Setup).
2. *(Recommended)* Verify the archive's SHA-256 checksum in PowerShell:
   ```powershell
   Get-FileHash .\Recompiled-At-Dawn-v1.2.1-win64.zip -Algorithm SHA256
   Get-Content .\Recompiled-At-Dawn-v1.2.1-win64.zip.sha256
   ```
3. Extract the **entire** `.zip` archive to a writable folder on your PC (do not launch from inside the compressed `.zip` viewer).
4. Run **`God of War Origins Launcher.exe`** (desktop) or **`God of War Origins Big Picture.exe`** (controller-friendly 10-foot mode for handhelds and living-room TVs). No Python or external runtime installation is needed.
5. On the Home screen, click **Choose disc image (.iso)** and select your decrypted US `BCUS98289` v1.00 `.dec.iso` / `.iso` (or click **Choose game folder** and select the folder containing `PS3_GAME`).
   - Your disc copy is read directly in place (no virtual disc mounting needed) and is never modified. The launcher automatically prepares your game files and extracts launcher artwork, menu music, and trophy sets.
6. Choose **Chains of Olympus**, **Ghost of Sparta**, or **Bonus Video** and press **PLAY**.

### Windows SmartScreen & Checksum Verification

Because *Recompiled At Dawn* is distributed independently without a paid commercial code-signing certificate, Windows Defender SmartScreen may display **"Windows protected your PC"** the first time you open `God of War Origins Launcher.exe` or a game binary.

- Verify the `.zip` checksum against the published `.sha256` file on [Releases](https://github.com/FrankHardman/Recompiled-At-Dawn/releases).
- Only download releases from this official GitHub repository or [RecompLauncher](https://recomplauncher.com).
- If you trust the verified release, click **More info → Run anyway** in the SmartScreen prompt.

---

## System Requirements

| Component | Requirement |
| :--- | :--- |
| **OS** | Windows 10 or Windows 11 (64-bit). Windows 10 20H1+ / 11 with HAGS enabled for optional NVIDIA DLSS Frame Generation. |
| **CPU** | x86-64 processor with **AVX2** (Intel Haswell 4th-gen / AMD Ryzen or newer). **4 cores minimum** (use the `Low-end PC` `540p`/`30 FPS` preset on 4-core laptops); **6–8+ cores recommended** for locked `60 FPS`. |
| **GPU** | DirectX 12 compatible GPU (Feature Level `12_0`; Shader Model 6.0 recommended for fastest shader loading). Integrated GPUs are supported via sub-720p (`540p`/`360p`) render scaling and automatic VRAM management. Optional NVIDIA DLSS Frame Generation requires an NVIDIA GeForce RTX 40-series or newer GPU. |
| **Game Copy** | Your own legally obtained **US *God of War: Origins Collection* (`BCUS98289`, v1.00)** decrypted `.iso` (`.dec.iso`) or extracted `PS3_GAME` folder. |

---

## Known Limitations & Roadmap

- **Disc Edition:** Supports the **US `BCUS98289` v1.00** release only.
- **Frame Generation:**
  - Native AMD FSR 3.1 generates one interpolated frame per real frame; `3x` and `4x` multipliers duplicate real frames beyond slot 1. A display refresh rate above 60 Hz is required to present above 60 FPS.
  - NVIDIA DLSS Frame Generation requires Windows 10 20H1+/11 with HAGS enabled and an RTX 40-series or newer GPU (RTX 40-series supports `2x`; RTX 50-series supports `2x`/`3x`/`4x`).
- **Release History & Project Status:**
  - **`v1.1.0` / `v1.1.1` / `v1.1.2`:** ~94% faster first-time shader loading, eliminated repeat-run pipeline stutter, improved VRAM management for integrated GPUs, locked `30/40/45/60` FPS caps, sharper AMD FSR 3.1 / NVIDIA DLSS Frame Generation with cleaner scene transitions, sub-720p (`360p`/`540p`) scaling, RecompLauncher integration, built-in automatic updater, and initial audio hotfixes.
  - **`v1.2.0` / `v1.2.1`:** Zero-Python native desktop & controller-friendly Big Picture launchers, direct `.iso` streaming, Big Picture in-game overlay (`Home / Guide`, `START + SELECT`, custom combinations, `F1`), combat frame pacing / wireless controller / pop-in fixes, and full resolution of audio crackling and distortion at steady 60 FPS.
  - **Upcoming:** New development and fixes will move at a slower pace in the new year; a native Linux / Steam Deck / AppImage release ([#8](https://github.com/FrankHardman/Recompiled-At-Dawn/issues/8)) and standalone PSN (`NPUA80636` / `NPUA80637`, [#7](https://github.com/FrankHardman/Recompiled-At-Dawn/issues/7)) support are currently paused due to resource constraints.

---

## Reporting Issues

Please open an issue at **[github.com/FrankHardman/Recompiled-At-Dawn/issues](https://github.com/FrankHardman/Recompiled-At-Dawn/issues)** and include:

1. Your run log: `origins-recomp\origins\build\logs\last_run.log`
2. Which game was running (*Chains of Olympus*, *Ghost of Sparta*, or *Bonus Video*)
3. Your GPU model, Windows version, and graphics preset (plus AA / Frame Generation settings)

---

## Credits & Licenses

*Recompiled At Dawn* proprietary components and official prebuilt binaries are distributed under **[`LICENSE`](LICENSE)** (All Rights Reserved for original code; personal non-commercial use of official prebuilt releases). Bundled third-party open-source components remain governed by their own licenses — see [`licenses/THIRD-PARTY.txt`](licenses/THIRD-PARTY.txt) and the [`licenses/`](licenses/) directory for complete license texts.

| Component | Attribution | License |
| :--- | :--- | :--- |
| **Recompiled At Dawn (Proprietary Components & Prebuilt Releases)** | Recompiled At Dawn Authors | Proprietary ([`LICENSE`](LICENSE)) |
| **`ps3recomp` / `ps3kit` Runtime** | `sp00nznet`, Arnaldo Lima, and contributors | MIT ([`licenses/ps3recomp-MIT.txt`](licenses/ps3recomp-MIT.txt)) |
| **Launcher & Port Architecture** | Adapted from `GoW-Ascension-Recomp` (Arnaldo Lima / contributors) | MIT |
| **Dear ImGui v1.91.8** | Omar Cornut & Dear ImGui Contributors | MIT ([`licenses/LICENSE-imgui.txt`](licenses/LICENSE-imgui.txt)) |
| **nlohmann/json v3.11.3** | Niels Lohmann | MIT ([`licenses/LICENSE-nlohmann-json.txt`](licenses/LICENSE-nlohmann-json.txt)) |
| **miniz v3.0.2** | Rich Geldreich & miniz Contributors | MIT ([`licenses/LICENSE-miniz.txt`](licenses/LICENSE-miniz.txt)) |
| **stb_image / stb_image_write** | Sean Barrett | MIT / Public Domain |
| **SDL2 2.32** | Sam Lantinga & SDL Contributors | zlib ([`licenses/SDL2-zlib.txt`](licenses/SDL2-zlib.txt)) |
| **AMD FidelityFX SDK (FSR 3.1)** | Advanced Micro Devices, Inc. | MIT ([`licenses/AMD-FidelityFX-MIT.txt`](licenses/AMD-FidelityFX-MIT.txt)) |
| **NVIDIA Streamline SDK v2.14.16 (Headers Only)** | NVIDIA Corporation (no NVIDIA binaries bundled) | MIT ([`licenses/NVIDIA-Streamline-MIT.txt`](licenses/NVIDIA-Streamline-MIT.txt)) |
| **DirectX Shader Compiler** | Microsoft Corporation / LLVM Project | UIUC / NCSA ([`licenses/DXC-LLVM-NCSA.txt`](licenses/DXC-LLVM-NCSA.txt)) |
| **FFmpeg 9.0 (LGPL Shared DLLs by BtbN)** | FFmpeg Developers / BtbN | LGPL v3 ([`licenses/ffmpeg-LGPL.txt`](licenses/ffmpeg-LGPL.txt)) |
| **Cinzel Typeface** | Natanael Gama | SIL OFL 1.1 ([`licenses/cinzel-OFL.txt`](licenses/cinzel-OFL.txt)) |
| **Disc SELF Decryption Helper** | Adapted from `GoW-Ascension-Recomp` & RPCS3 | GPL-2.0 / MIT |

*God of War* is a registered trademark of Sony Interactive Entertainment. *Recompiled At Dawn* is an independent fan preservation project and is not affiliated with, endorsed by, or connected to Sony Interactive Entertainment, Santa Monica Studio, or Ready At Dawn Studios.
