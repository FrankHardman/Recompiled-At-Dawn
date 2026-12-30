# Changelog

All notable changes to *Recompiled At Dawn* (*God of War: Origins Collection* native Windows x64 port) are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.2.1] - 2026-12-30

Audio stability hotfix release resolving residual crackling, popping, and distorted sound effects at steady 60 FPS across both *Chains of Olympus* and *Ghost of Sparta*. Existing `v1.2.0` standalone users can update in-place via **About → Updates** using the built-in automatic updater; RecompLauncher users receive the update automatically.

### Fixed
- **Crackling, popping & distorted audio at steady 60 FPS:**
  - Eliminated audio processing bottlenecks during loud combat effects and menus across both *Chains of Olympus* and *Ghost of Sparta*.
  - Improved audio timing precision and background scheduling so sound stays clean and uninterrupted — including on 2–6 core CPUs and during shader loading.

## [1.2.0] - 2026-12-26

Major launcher, controller UX, and runtime performance release. Replaces the bundled Python runtime with lightweight native desktop and controller-friendly **Big Picture** launchers (`-19.7 MB` zipped, `~820` fewer files), adds a full **In-Game Overlay**, enables **direct `.iso` streaming** with no virtual disc mounting required, and resolves combat pacing, graphics pop-in, cutscene speed, wireless controller stutters, and audio pop issues across both games.

### Added
- **Native Desktop & Controller-Friendly Big Picture Launchers (Zero Python Required):**
  - Replaced the bundled Python launcher with lightweight native Windows executables (`God of War Origins Launcher.exe` for desktop and `God of War Origins Big Picture.exe` for 10-foot couch and handheld play), cutting archive size by ~20 MB and removing over 800 files.
  - Full desktop feature parity (disc setup, dual 72-trophy viewer, automatic save backups & `.zip` export/import, looping menu music, optional NVIDIA DLSS setup, and built-in automatic updates that clean up retired files on upgrade).
  - Big Picture mode includes a built-in gamepad disc/ISO file browser, automatic Xbox/PlayStation button prompts, a `1280×800 (16:10)` window size option, and a tuned **Handheld** graphics preset.
- **Big Picture In-Game Overlay & Customizable Gamepad Triggers:**
  - Press **Home / Guide** (default), **`START + SELECT`**, any **Custom combination** configured in Controls, or **`F1`** to open the in-game overlay without interfering with AMD FSR 3.1 or NVIDIA DLSS Frame Generation.
  - Adjust render scale, FPS cap, V-Sync, anti-aliasing, AMD FSR 3.1 Frame Generation + multiplier, sharpening, color vibrance, aspect ratio, and performance overlay live without restarting (plus one-click **Apply & Restart Game** for display mode, anisotropic filtering, or Disable Bloom), switch games (*Chains of Olympus* ↔ *Ghost of Sparta* ↔ *Bonus Video*), or restart/exit cleanly.
- **Direct `.iso` Streaming (No Virtual Disc Mounting):**
  - Stream *Chains of Olympus*, *Ghost of Sparta*, and *Game Directors Live* (`DATA000.MP4`) directly from your `.dec.iso` / `.iso` disc image with no virtual drive mounting needed.

### Fixed
- **Combat frame pacing, cutscene speed, pop-in, wireless controller stutters & audio pops:**
  - Fixed sub-60 FPS pacing issues and heavy-combat frame stutters for smooth, locked 60 FPS gameplay.
  - Fixed pre-rendered cutscenes running too fast (110–125 FPS) so cutscenes stay cleanly paced at 60 FPS.
  - Preserved shader caches across release updates and improved live shader prioritization to eliminate graphics popping in and out during combat combos.
  - Fixed combat-combo freezes and stutters on wireless controllers (such as the 8BitDo Ultimate 2C Wireless).
  - Improved Windows audio buffering and headroom for high-sample-rate and multi-channel audio devices.

### Removed
- **Bundled Python Runtime:** Completely removed from end-user release archives.

## [1.1.2] - 2026-12-24

Audio hotfix release resolving three separate sound issues across both *Chains of Olympus* and *Ghost of Sparta*.

### Fixed
- **Fresh-profile zero volume on first launch:** Fixed a first-boot profile bug that caused both games to reset default SFX/Music/Voice volume sliders to `0` on a brand-new install. *(Players who already saved a profile on `v1.1.1` with volume at `0` should raise **Options → Audio** sliders once in-game and save.)*
- **Silent non-English cutscenes:** Fixed pre-rendered cutscenes playing silently when using **Français** or **Español** system languages.
- **Choppy, distorted, or clipping Windows audio:** Improved compatibility across stereo and 5.1/7.1 surround Windows audio devices and smoothed audio output on loud combat sound effects across both AMD and Intel systems.

## [1.1.1] - 2026-12-23

Adds a built-in automatic updater inside the standalone launcher so existing installations can update directly from GitHub Releases by downloading only changed files, without redownloading the full archive or leaving stale files behind.

### Added
- **Built-In Automatic Updater (`About → Updates`):**
  - Downloads only changed or new files from GitHub Releases while preserving saves, settings, trophies, and caches, and automatically cleans up obsolete release files across upgrades.
  - Includes an **Updates** card on the **About** page with download size preview, release notes summary, opt-in startup checks (off by default), live progress/cancel, and automatic handoff to **[RecompLauncher](https://recomplauncher.com)** when launched through it.

### Fixed
- Fixed a Windows taskbar registration issue on deep install paths exceeding 260 characters.

## [1.1.0] - 2026-12-22

Major performance, stability, and lower-end hardware release — slashing first-time shader loading by **~94%**, eliminating pipeline stutter on repeat runs, fixing frame-cap pacing across `30 / 40 / 45 / 60 FPS`, adding sub-720p (`360p` / `540p`) scaling and a tuned `Low-end PC` preset, and upgrading AMD FSR 3.1 / NVIDIA DLSS Frame Generation.

### Added
- **~94% Faster First-Time Shader Loading & Eliminated Repeat-Run Stutter:** Dramatically reduced first-run shader compilation time across both games and eliminated pipeline stutter on subsequent runs.
- **Improved VRAM Management for Integrated GPUs:** Upgraded texture memory management for higher capacity and smoother behavior on lower-VRAM and integrated graphics hardware.
- **Sub-720p to 5K Internal Render Scaling (`360p`–`5K`):** Added `360p (50%)` and `540p (75%)` scaling options alongside `720p`–`5K` (keeping HUD and overlays crisp at native display resolution), plus working `2x–16x` anisotropic filtering.

### Changed
- **CPU Threading & Frame-Cap Pacing:** Improved multi-core CPU scheduling (including 4-core CPUs) and fixed `30 / 40 / 45 / 60 FPS` frame-rate limits to lock accurately.
- **Frame Generation Quality & Clean Transitions:** Upgraded AMD FSR 3.1 (`2x`/`3x`/`4x`) and NVIDIA DLSS (`2x`) Frame Generation image quality and hardened window resize, fullscreen toggle, and cutscene-to-gameplay transitions.
- **Tuned `Low-end PC` Preset & In-Game Settings Sync:** Updated `Low-end PC` to `540p / 30 FPS` for 4-core laptops and integrated GPUs, and fixed in-game settings syncing cleanly back to the launcher.

### Removed
- **Inactive Settings Cleanup:** Removed 6 unused carryover toggles from the launcher and in-game menu.

## [1.0.1] - 2026-12-22

Adds full **[RecompLauncher](https://recomplauncher.com)** support while keeping standalone launch and save behavior unchanged.

### Added
- **RecompLauncher Integration (`recomplauncher.json`):** Full 2-game pack support (*Chains of Olympus* and *Ghost of Sparta*) with `BCUS98289` copy verification, Easy Setup, in-launcher settings, save & trophy backups, folder shortcuts, optional NVIDIA DLSS Frame Generation setup, and isolated data paths.
- Added the official "Get it on RecompLauncher" badge to `README.md`.

## [1.0.0] - 2026-12-21

Initial public Windows x64 release of *Recompiled At Dawn* for US *God of War: Origins Collection* (`BCUS98289` v1.00).

### Added
- **Native Windows x64 Static Recompilation:** Ahead-of-time recompiled native Windows builds for *God of War: Chains of Olympus* and *God of War: Ghost of Sparta*, plus a native 1080p player (`OriginsBonusVideo.exe`) for *God of War: Game Directors Live* (`DATA000.MP4`).
- **Desktop Launcher (`God of War Origins Launcher.exe`):** 8-page dark/gold UI with automatic disc verification and setup, automatic save backups and `.zip` export/import, plug-and-play Xbox / DualShock 4 / DualSense controller support, and full keyboard & mouse remapping.
- **Graphics, Anti-Aliasing & Frame Generation:** `720p`–`5K` internal scaling, anisotropic filtering, sharpening, color vibrance, working **Disable Bloom** toggle, SMAA / AMD FSR 3.1 Native AA, and AMD FSR 3.1 / optional NVIDIA DLSS Frame Generation.
- **Dual Trophy Sets & In-Game Pop-Up:** Full 72-trophy support across *Chains of Olympus* (`NPWR02070_00`) and *Ghost of Sparta* (`NPWR02071_00`) with automatic Platinum unlock and PS3-style unlock notifications.
