# Performance patches, measured on an Allwinner H700

Speed changes for DXEngine, made for and measured on an Anbernic RG CubeXX (Allwinner H700: four
Cortex-A53 at 1.5 GHz, Mali-G31; knulli, OpenGL ES 3.2 by the firmware's driver). It has the same
chip as the RG40XX-H of [LPORT.41](../docs/bugs.md), which they may well fix. They hold
no Vulkan driver and need none.

| Patches | For | Made on |
| :-- | :-- | :-- |
| `DXEngine/` | DXEngine's `main` | `a7ded651` |
| `dxlauncher-portmaster/` | dxlauncher's `portmaster`, optional | `04cb8084` |

To apply them, in each repository's checkout: `git am <this folder>/DXEngine/*.patch`.

## The engine's patches

| Patch | What it does |
| :-- | :-- |
| 0001 | OpenGL ES: a frame's vertices, indices and constants uploaded once and drawn from a queue; a new or changing light map kept in a texture of its own until it holds still |
| 0002 | Script interpreter, actor ticks and actor iterators: fewer copies, lookups and cache misses |
| 0003 | The BSP walk and the occlusion: fewer cache misses, filled rows and never-drawn actors skipped |
| 0004 | `DXE_PERF_FILE=<path>`: a line a second of frame times, for a device with no profiler |

Each builds alone on those before it. 0001 matters most by far. Nothing in them is for the H700
alone; 0001's light map part is on for every OpenGL ES device, and only Mali's was measured.

## Measured

On the RG CubeXX, 720x720, render scale 0.75, on engine `b0943054` with these changes:

| Scene | Before | After | By |
| :-- | :-- | :-- | :-- |
| Intro, FPS | 8 to 10 | about 23 | 0001's frame queue |
| 3D scenes in play, median FPS | 22 | 32 | 0001's light maps |
| Texture uploads, median ms a frame | 9.8 | 0.3 | 0001's light maps |
| Liberty Island, fixed scene, actors, ms | 12.6 | 10.5 | 0002 and the compiler profile |
| Liberty Island, fixed scene, visibility, ms | 7.8 | 5.4 | 0003 |
| Liberty Island, standing still, FPS | 31 | 34 | 0003 |

The last two rows have the compiler profile (below) on both sides.

## Checked

- **Old against new on Linux x86_64**, `a7ded651` with and without the engine's patches, eight scenes
  of 480 ticks (six maps and the intro, one with a firefight): every actor's properties the same at
  each tick, and 240 screenshots by the software device the same but for the version line in the
  main menu. The solid surfaces' sort was by texture name for this, on both sides: it is by the
  texture's address, so surfaces at one depth can come in another order from build to build.
- **On the device**, on `b0943054`: screenshots of OpenGL ES before and after 0003 the same but for
  the pixels that also differ between two runs of one build.
- **Cross-built** for PortMaster patch by patch, with no warnings from the engine's code.
- **Not done**: a run on a handheld of `a7ded651` with the patches; `scripts/dx.sh test` and
  `check`; the other ports' builds; a scripted run against the original game.

## The launcher's patch

Settings at the top of the PortMaster package's `Deus Ex.sh`. It is apart because it asks for the
`performance` governors itself, which [HANDOFF.md](../docs/HANDOFF.md) leaves to the owner.

| Setting | Default | Does |
| :-- | :-- | :-- |
| `DEUSEX_SHOW_FPS` | 0 | 1: FPS on the screen; 2: where the frame's time goes, too |
| `DEUSEX_PERFORMANCE` | 1 | Governors at `performance` while the game runs, put back after |
| `DEUSEX_PERF_LOG` | 0 | 1: clocks, temperature, busiest threads and 0004's lines in `perf.txt` |

`test_pmscript` passes with it.

## The compiler profile

The measured builds from 0002 on were also made with GCC's profile, which is not in these patches:

1. Build with `-fprofile-generate -fprofile-update=prefer-atomic` added to `CMAKE_CXX_FLAGS`.
2. Play a few maps, and leave by `exit`: a killed game writes no profile.
3. Build again with `-fprofile-use=<folder> -fprofile-partial-training`.
