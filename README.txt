God of War: Origins Collection - Recompiled At Dawn 1.2.1
Native Windows x64 Static Recompilation Port (US BCUS98289 v1.00)

Includes support for:
  - God of War: Chains of Olympus
  - God of War: Ghost of Sparta
  - God of War: Game Directors Live 1080p Bonus Video (DATA000.MP4)

The PS3 games statically recompiled ahead-of-time to run natively on Windows (not an emulator).
NO GAME ASSETS ARE INCLUDED. You need your own legally obtained US BCUS98289 v1.00 copy of the game.


INSTALL & SETUP
---------------
1. Extract the ENTIRE release zip archive to a writable folder on your PC (do not run from inside the zip).
2. Double-click "God of War Origins Launcher.exe" (desktop) or "God of War Origins Big Picture.exe"
   (10-foot controller-friendly mode for handhelds and living-room TVs).
   No Python or external installs are needed.
3. Press "Choose disc image (.iso)" and select your decrypted US BCUS98289 v1.00 disc image
   (.dec.iso / .iso), or press "Choose game folder" and pick the folder containing PS3_GAME.
   Your disc image is streamed directly in place (zero virtual disc mounting required) and is
   never modified -- the launcher automatically prepares your game files and extracts artwork,
   menu music, and trophy metadata from your copy.
4. Pick "Chains of Olympus", "Ghost of Sparta", or "Bonus Video" on Home and press PLAY.


REQUIREMENTS
------------
- Windows 10 or Windows 11 (64-bit).
- A CPU with AVX2 (Intel Haswell 4th-gen / AMD Ryzen or newer). 4 cores minimum
  (use the Low-end PC 540p / 30 FPS preset on 4-core laptops); 6-8+ cores recommended
  for locked 60 FPS.
- A DirectX 12 graphics card (Feature Level 12_0; Shader Model 6.0 recommended for fastest
  shader loading; integrated GPUs supported via sub-720p 540p/360p scaling and automatic
  VRAM management).
- A legally obtained US God of War: Origins Collection (BCUS98289 v1.00) disc image or folder.


GRAPHICS, FRAME GENERATION & TROPHIES
-------------------------------------
- True internal render resolution scaling from sub-720p (360p / 540p) up to 5K,
  anisotropic filtering (up to 16x), RCAS sharpening, color vibrance, fast first-time shader
  loading with eliminated repeat-run stutter, locked 30/40/45/60 FPS caps, and a working
  Disable Bloom toggle.
- Hardware presets: Low-end PC (540p / 30 FPS for 4-core laptops & integrated GPUs),
  Handheld (720p / 60 FPS / Borderless Fullscreen, plus 1280x800 16:10 window option),
  Balanced (1080p / 60 FPS), High (1440p / 60 FPS), and Ultra (4K / 60 FPS).
- Anti-aliasing: Off, SMAA, or AMD FSR 3.1 Native AA.
- Frame generation: AMD FSR 3.1 (2x / 3x / 4x multiplier) or optional NVIDIA DLSS Frame
  Generation (requires Windows 10 20H1+/11 with HAGS enabled and an NVIDIA RTX 40-series or
  newer GPU; no NVIDIA DLLs are bundled -- accept the NVIDIA RTX SDKs License inside the
  launcher to download the official Streamline SDK runtime DLLs directly from NVIDIA's GitHub).
- Dual Trophy sets (72 trophies total across NPWR02070_00 and NPWR02071_00) with a PS3-style
  in-game unlock pop-up and chime (can be toggled on the Game page).


PLAYING & DATA PATHS
--------------------
- Controllers: Xbox, DualShock 4, and DualSense work plug-and-play (with rumble).
  Keyboard & mouse are also supported and fully remappable on the Controls page.
- F11 or Alt+Enter toggles borderless full screen while playing.
- In-Game Overlay (Big Picture): press the Home / Guide button by default (or switch to
  START + SELECT backup or map any Custom combination in Controls, or press F1 at any time)
  to adjust graphics settings live, switch games, restart, or exit cleanly.
- Saves, automatic backups, and trophies: origins-recomp\origins\gamedata\
  (shared folder for both games; saves live under dev_hdd0\home\00000001\savedata\,
  automatic backups under save-backups\, and trophy unlocks under trophies\)
- Built-in updates: open About -> Updates (Desktop) or Updates (Big Picture) to download only
  changed files instead of the full archive (never touches your saves, settings, or caches;
  disabled automatically when launched via RecompLauncher).
- Run log: origins-recomp\origins\build\logs\last_run.log


SECURITY & SMARTSCREEN
----------------------
Because this release is distributed independently without a paid commercial code-signing
certificate, Windows SmartScreen may show "Windows protected your PC" on first launch. You can
verify the release zip's SHA-256 checksum against the .sha256 file published alongside the release
on GitHub before running.


PROJECT & SUPPORT
-----------------
- GitHub:   https://github.com/FrankHardman/Recompiled-At-Dawn
- Releases: https://github.com/FrankHardman/Recompiled-At-Dawn/releases
- Issues:   https://github.com/FrankHardman/Recompiled-At-Dawn/issues
  (When reporting a bug, attach origins-recomp\origins\build\logs\last_run.log and note
  which game was running, your GPU model, and your graphics preset.)


LICENSES & LEGAL
----------------
See LICENSE and the licenses\ folder (including licenses\THIRD-PARTY.txt). Built on the
ps3recomp / ps3kit runtime (sp00nznet, Arnaldo Lima, and contributors, MIT) and launcher
architecture adapted from GoW-Ascension-Recomp (MIT). Uses Dear ImGui v1.91.8 (MIT),
nlohmann/json v3.11.3 (MIT), miniz v3.0.2 (MIT), stb_image / stb_image_write (MIT/PD),
SDL2 (zlib), AMD FidelityFX SDK FSR 3.1 (MIT), Microsoft DirectX Shader Compiler
(UIUC/NCSA), FFmpeg 9.0 LGPL v3 shared DLLs (BtbN), and the Cinzel typeface (SIL OFL 1.1).

God of War is a trademark of Sony Interactive Entertainment. Recompiled At Dawn is a non-profit
fan preservation project, not affiliated with Sony, Santa Monica Studio, or Ready At Dawn Studios.
