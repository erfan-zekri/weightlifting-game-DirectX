<!--
  Add a screenshot once you have one:
    1. Run the game, press PrintScreen (or Win+Shift+S), save as docs/screenshot.png
    2. Paste this line under the badges below:
         ![The gym scene](docs/screenshot.png)
  A screenshot is by far the highest-value addition to this page.
-->

# Weightlifting Game

A third-person weightlifting game written from scratch in **C++ and Direct3D 9**, for a
university computer-graphics course. There is no engine, no physics library and no
animation package behind it: the character is thirteen separate mesh files bound together
by a hand-written bone hierarchy, and every stride, curl and overhead jerk is keyframed in
code as rotations about that skeleton.

[![build](https://github.com/erfan-zekri/weightlifting-game-DirectX/actions/workflows/build.yml/badge.svg)](https://github.com/erfan-zekri/weightlifting-game-DirectX/actions/workflows/build.yml)
[![platform](https://img.shields.io/badge/platform-Windows-blue)](#requirements)
[![API](https://img.shields.io/badge/graphics-Direct3D%209-green)](#how-it-works)

---

## What it does

You control a lifter in a wooden gym. Walk or run around the room, line yourself up with
one of the two barbells on the floor, pick it up, rep it out, and press it overhead.

- **A hand-built scene graph.** Fifteen nodes, each with a position, three Euler angles, a
  scale and a parent index. World transforms are composed by walking up the parent chain
  every frame.
- **Procedural animation.** Walking, running and lifting are state machines that drive
  joint angles over time — contralateral gait included (the left arm swings with the right
  leg).
- **Dynamic re-parenting.** Picking up a barbell re-parents it from the world onto the
  lifter's hand, so it inherits the arm's transform for free. Dropping it re-parents it
  back to the world at its current world position.
- **A camera that is just another bone.** The camera is a childless node parented to the
  head, so it follows the character's look direction with no separate camera code.

It is a graphics exercise rather than a scored game — there is no timer, score or win
condition. The interesting part is the transform hierarchy and the animation.

## Controls

| Key | Action |
| --- | --- |
| `W` | Walk forward |
| `S` | Walk backward |
| `R` | Run |
| `A` / `D` | Look left / right |
| `Space` | Lift the nearer barbell |
| `T` | Press the barbell overhead |
| `V` | Hold the current position |
| `F` | Drop the barbell |
| `M` | Flip the camera between behind-the-back and face-on |
| `Esc` | Quit |

**How steering works:** `A` and `D` turn the head and camera. The body only rotates to
follow once you actually move, so look where you want to go, then press `W`. Stand still
for a couple of seconds and the lifter relaxes back into an idle pose.

**How to lift:** walk up to a barbell and hold `Space`. The lifter raises their arms,
bends to the bar, and stands up with it — but only if you are close enough (within eight
world units), otherwise the animation resets and you need to step nearer. Once the bar is
in hand, holding `Space` reps it, `T` drives it overhead, and `F` puts it down.

## Requirements

- **Windows** (7 or later) with a Direct3D 9 capable GPU
- **Visual Studio 2015 or newer**, with the *Desktop development with C++* workload

That is the whole list. In particular you do **not** need the legacy DirectX SDK
(June 2010) — the D3DX9 headers, import libraries and runtime DLLs come from Microsoft's
[`Microsoft.DXSDK.D3DX`](https://www.nuget.org/packages/Microsoft.DXSDK.D3DX) NuGet
package, which Visual Studio restores for you. This avoids the notorious S1023 installer
error and keeps the repository buildable on a clean machine.

## Build and run

### Visual Studio

1. Open `WeightliftingGame.sln`.
2. Press **F5**.

That is it. NuGet restores D3DX9 on the first build, the meshes and textures are copied
next to the executable, and the debugger's working directory is already pointed there.

### Command line

```bat
nuget restore WeightliftingGame.sln
msbuild WeightliftingGame.sln /p:Configuration=Release /p:Platform=x64 /m
build\x64\Release\WeightliftingGame.exe
```

All four configurations (`Debug`/`Release` × `x86`/`x64`) build and are covered by CI.
Output lands in `build\<platform>\<configuration>\`, with an `assets\` folder beside the
executable — copy that whole folder to move the game somewhere else.

## Project layout

```text
WeightliftingGame.sln          Solution
src/
  main.cpp                     Skeleton, animation, input, render loop
  d3dUtility.cpp/.h            Device + window creation, message loop, light helpers
  WeightliftingGame.vcxproj    Project; pulls D3DX9 from NuGet, stages assets
  packages.config              The one NuGet dependency
assets/
  *.x                          Meshes in DirectX .x text format
  *.jpg                        Textures
.github/workflows/build.yml    CI: builds all four configurations on Windows
```

## How it works

### The skeleton

Every node in the scene is a `BoneSkeleton`: a position relative to its parent, three
Euler angles, a uniform scale, and the index of its parent (`-1` for a root).

| Index | Node | Parent | Mesh |
| --- | --- | --- | --- |
| 0 | Pelvis (root) | — | `HEAP.x` |
| 1 | Torso | 0 | `BODY.x` |
| 2 | Head | 1 | `HEAD2.x` |
| 3 | Right arm | 1 | `RBAZ.x` |
| 4 | Right hand | 3 | `RH.x` |
| 5 | Left arm | 1 | `LBAZ.x` |
| 6 | Left hand | 5 | `LH.x` |
| 7 | Right thigh | 0 | `RL.x` |
| 8 | Right foot | 7 | `RF.x` |
| 9 | Left thigh | 0 | `LL.x` |
| 10 | Left foot | 9 | `LF.x` |
| 11 | Gym room | — | `FinalRoom3.x` |
| 12 | Barbell A | — | `Barbel.x` |
| 13 | Barbell B | — | `Barbel.x` |
| 14 | Camera | 2 | *(transform only)* |

Each frame, `buildObjectWorldTransforms()` builds every node's to-parent matrix from its
rotations and translation, then produces its world matrix by multiplying up the parent
chain to the root. Node 14 carries no mesh — it exists purely so the camera inherits the
head's transform, which is what makes looking around work without any camera math.

### Rendering

Straight fixed-function Direct3D 9: one directional light, per-subset materials and
textures pulled out of the `.x` files by `D3DXLoadMeshFromX`, and a `DrawSubset` per
material. No shaders — the whole point of the course exercise was the transform pipeline.

### Animation

`Walk`, `Run` and `BarbelLift` are small state machines over joint angles. `Walk` tracks
which foot is leading and which direction the limbs are swinging, flipping at the extremes
of the stride. `BarbelLift` steps through a seven-stage sequence: raise arms, bend to the
bar, stand up (re-parenting the bar to the hand at the top), then either rep it or drive it
overhead and recover.

## Known rough edges

Honest notes for anyone reading the source:

- Movement was originally tuned per frame at 60 FPS. It is now scaled by the frame delta,
  but the animation constants themselves are still hand-tuned magic numbers.
- The idle timer counts frames rather than seconds, so the delay before the idle pose
  varies with refresh rate.
- The whole scene is redrawn with no culling or batching. At this scene size it does not
  matter, but it would not scale.
- There is no collision, so you can walk through the gym walls.
- Variable naming is inconsistent and mixes languages (`BAZOO` is *bāzu*, Persian for
  "arm"). It has been left as-is rather than rewritten after the fact.

## Credits

- The Direct3D bootstrap in `src/d3dUtility.cpp` / `.h` and the original X-file loading
  skeleton come from the sample code accompanying **Frank Luna**, *Introduction to 3D Game
  Programming with DirectX 9.0*, and remain © Frank Luna. The skeleton, animation, camera
  and game logic in `src/main.cpp` are original work.
- The character, room and barbell meshes and their textures were sourced from free model
  and texture sites during the course. Their individual licences were not recorded, so
  treat everything under `assets/` as third-party content of unknown provenance rather
  than as material you may freely reuse.

## Licence

The original code in this repository is released under
[CC0 1.0 Universal](LICENSE) (public domain dedication).

This dedication covers **only** the original work. It does not extend to Frank Luna's
sample code or to the third-party assets described above.
