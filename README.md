

<img width="2149" height="1209" alt="dxxxx" src="https://github.com/user-attachments/assets/f0c32285-6ec9-4005-8dcc-5484762785ae" />

<div align="center">

# Deus Ex: Mankind Divided VR (DXMDVR)

**VR for Deus Ex: Mankind Divided on PC**

Real stereo 3D · head and position tracking · in-headset settings menu · any OpenXR headset

![version](https://img.shields.io/badge/version-0.5--alpha-c9a227) ![game](https://img.shields.io/badge/game-Deus%20Ex%3A%20Mankind%20Divided%201.19-222) ![xr](https://img.shields.io/badge/OpenXR-SteamVR%20%7C%20Pimax%20%7C%20Quest%20%7C%20VDXR%20%7C%20WMR-555)

</div>



<img width="4000" height="2668" alt="dx2" src="https://github.com/user-attachments/assets/f7aba65f-3116-4dc3-bd7c-367c3cf8a330" />

---

## Install

1. Copy everything inside the `mod` folder into the folder that contains `DXMD.exe`.

   | File | Where it goes |
   |---|---|
   | `winmm.dll` | next to `DXMD.exe` (loads the mod) |
   | `DXMDVR.asi` | next to `DXMD.exe` (the mod) |
   | `DXMDVR\XrBridgeHost.exe` | in the `DXMDVR` subfolder (talks to your headset) |

2. Start your VR software (Pimax Play, SteamVR, Virtual Desktop, Oculus ...), then start the game. VR starts by itself.

Tested on the GOG version 1.19 (build 801). The mod switches the game to DirectX 11 and its side-by-side 3D mode on its own, and skips the launcher. To uninstall, delete the copied files and `dxmdvr_config.txt`.

---

## Controls

| Keyboard | Gamepad | Action |
|---|---|---|
| `Insert` | hold `L3 + R3` | Open / close the VR menu |
| `Space` or `F9` | – | Recentre the view |
| `Delete` | – | Screenshot |
| `F8` | – | Switch stereo / head-tracked mono / flat screen |

---

## Your headset is set up automatically

The mod reads your headset's field of view, eye distance and recommended resolution from the VR software, and sets the game's picture to match. If you change the resolution or supersampling in your VR software, the mod follows it at the next start.

- Want more fps? Lower **Display > Render scale** (0.85 helps a lot), or turn on **Foveated** rendering (NVIDIA RTX / GTX 16xx).
- Want it sharper? Raise **Display > Render scale**.

---

## What you get

- **Real 3D from the game's own stereo renderer.** Both eyes are drawn every frame, the same way the official *Deus Ex: Mankind Divided VR Experience* does it.
- **Head and position tracking** on the game's camera, with one head pose for the whole frame, so shadows, lights and both eyes agree.
- **Full headset field of view**, with culling widened to match, so nothing pops in at the edges.
- **HUD and menus on a floating panel** you can move and resize. Main menu, loading screens and videos are shown on a flat virtual screen.
- **All game cameras work:** gameplay, crouch, cover, takedowns, conversations and cutscenes.
- **First-person cutscenes** (experimental, **Camera** page): stay in Jensen's eyes while the game shows another camera, with its own height and forward offset for those scenes.
- **Frame cap at your headset's refresh rate** and frame pacing that works with headset motion smoothing (Pimax Smart Smoothing, SteamVR Motion Smoothing, ASW).
- **VR-friendly graphics preset:** effects that break in VR are turned off (TAA, motion blur, depth of field, lens flares, screen-space reflections, film grain, screen fades); shadows and draw distance are raised.
- **Safe with speed hacks** (Cheat Engine): the mod's frame cap and timing use a clock speed hacks do not change.
- **Fixed foveated rendering** (NVIDIA variable rate shading) for more fps.
- **OpenXR API layers** (OpenXR Toolkit, ReShade ...) are passed through.

---

## VR menu (`Insert` / `L3 + R3`)

| Page | What's there |
|---|---|
| **View** | VR mode, world scale, flat screen when paused |
| **Stereo** | Stereo model, eye separation, pose timing, shadow and lighting stability options |
| **Camera** | First-person cutscenes, decoupled pitch, camera offsets, culling margin |
| **HUD** | HUD panel size, distance, height, anchor (head or world) |
| **Display** | Render resolution and scale, FPS limiter, motion smoothing, sharpening, ambient occlusion / bloom off |
| **Foveated** | Fixed foveated rendering presets and ring sizes |
| **Screen** | Flat screen size and distance, menu size |

Settings are saved in `dxmdvr_config.txt` next to the game exe. Delete that file to get the defaults back. Items marked "(restart)" apply at the next game start.

---

## Problems?

- **No picture in the headset:** start your VR software before the game, and make sure it is the active OpenXR runtime.
- **Low fps or the headset drops to half rate:** lower **Display > Render scale**, turn on **Foveated**, or set `vr_level_of_detail = 2` in the config file.
- **Head tracking jitters:** set **Stereo > Pose delay** to -1 (automatic); if it still does, try 1.
- **Anything else:** send `DXMDVR\dxmdvr.log` and `DXMDVR\xrhost.log` with your report. Every 10 seconds they record fps, frame times and what limits the frame rate.

---

## Building

`scripts/build_mingw.sh` (mingw-w64, x86_64) builds `build/winmm.dll` and `build/DXMDVR.asi`. The headset helper's source is in `third_party/xrbridge` (mingw-w64 plus the Khronos OpenXR loader). `tools/verify_signatures.py <DXMD.exe>` checks a game exe against every signature the mod uses.

Technical details are in `NOTES.md`, and the history is in `CHANGELOG.md`.

---

## Credits

| Who | What |
|---|---|
| **mark-mon** | VR framework this mod is built on: XrBridge OpenXR host, vrkit VR menu, HUD code |
| **Nixxes / Eidos-Montréal** | *Deus Ex: Mankind Divided VR Experience*: the reference for how this engine renders VR |
| **Otis_Inf (Frans Bouma)** | Injectable Generic Camera System (DXMD): camera structure and matrix convention |
| **TefMeister** | deus-ex-mankind-divided-vr and flat-to-VR research notes |
| **Lyall** | DeusExMDFix: aspect limits and HUD layout research |
| **farmerarmor, jcooray** | Deus Ex HR VR, Rise / Shadow of the Tomb Raider VR: ideas and reference |
| **ThirteenAG** | Ultimate ASI Loader (`winmm.dll`) |
| **CeeJay.dk** | LumaSharpen |
| **Tsuda Kageyu** | MinHook (BSD 2-Clause) |
| **Omar Cornut** | Dear ImGui (MIT) |
| **Khronos Group** | OpenXR (Apache 2.0) |

<sub>Deus Ex: Mankind Divided is a trademark of Square Enix. This is an unofficial fan mod with no game files included. You need your own copy of the game.</sub>
