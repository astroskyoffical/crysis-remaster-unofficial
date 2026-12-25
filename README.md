<p align="center"><a href="https://astroskyoffical.github.io/crysis-remaster-unofficial/"><img src="media/poster.jpg" alt="Watch the playtest announcement"></a></p>

**Thank you for being here.** [Watch the playtest announcement on the project page](https://astroskyoffical.github.io/crysis-remaster-unofficial/) (under 4 minutes, with captions).

<p align="center"><img src="images/hero.jpg" alt="The island from the cliff, path traced"></p>

# Crysis Remaster (unofficial)

**The original 2007 Crysis on a rebuilt engine: real-time path tracing, a new Vulkan renderer, proper multithreading and online co-op.**

This is a fan project. It isn't made, checked or supported by Crytek, Electronic Arts, GOG or NVIDIA, and it has nothing to do with the official *Crysis Remastered* from 2020.

> **Status: beta, no download yet.** The build works and is being tested privately. Before anything is released, permission for the engine and some of the textures has to be settled.
>
> **You will need your own copy of the original Crysis (GOG version).** The game's own files will not be included. There is no free copy of Crysis here. [Get Crysis on GOG](https://www.gog.com/en/game/crysis).
>
> It runs on a modified version of CryEngine 2, which belongs to Crytek. [Everyone whose work is in this project](CREDITS.md)

## Thank you, Crytek

Thank you for making Crysis. This project exists because we love your game, and we fully support you and your work. If you enjoy what you see here, please buy Crysis.

## Takedown requests

This is an unofficial fan project, and Crytek has the final say over its work. If Crytek asks us to take something down, we will. That stays true if they say yes now and change their mind later.

The same goes for every artist and modder whose work is used here. Please [open an issue](https://github.com/astroskyoffical/crysis-remaster-unofficial/issues) and we'll remove it.

## See the difference

Same build, same place, same time of day. The path-traced mode also brings denser grass and some of the scanned models.

![The cliff: classic mode and path tracing](images/compare_cliff.jpg)
![The cove: classic mode and path tracing](images/compare_cove.jpg)
![The overlook: classic mode and path tracing](images/compare_overlook.jpg)

*The left side is this project's own classic mode, not the untouched 2007 game. Its sky is duller than the original's, which is a known bug. A comparison with the original game is still to come.*

## Why try it

- **Light that behaves like light.** Sun, sky, shadows, reflections and bounced light are traced instead of faked.
- **It uses your processor.** The 2007 engine did nearly everything on one thread. This one spreads the work out.
- **Play it together.** Host a game, send a code, and friends join you.
- **One switch for graphics.** The first start picks settings for your PC, from *Low* up to *Crysis Actually Remastered*.
- **Your original stays as it is.** The remaster lives in its own folder. Delete that folder and you're back to the original.

## Path tracing

The path tracer is our own, written in Vulkan for this engine. We studied NVIDIA's RTXPT sample to learn how modern path tracers are put together.

- **Full scene:** foliage, water, characters, weapons and terrain are all traced.
- **Clouds, sky and water** are rendered for path tracing, including light passing through shallow water and moving foam.
- **DLSS Ray Reconstruction** cleans up the image, and DLSS upscales it.
- **A small neural light cache** learns the bounced light while you play, so rays can stop early.
- **Opacity micromaps** make leaves and grass cheaper to trace.

It is a real-time path tracer with a limited number of bounces, not a film renderer, and its lighting is still being made more physically correct.

### RTX Mega Geometry

The simulated water surface changes shape every frame. RTX Mega Geometry (cluster acceleration structures) rebuilds it on the graphics card each time, so rays hit the real waves. We also have an experimental version for very dense grass. It works, but it isn't faster than the normal path yet, so it's switched off.

### Frame rate with path tracing

RTX 5080, Ryzen 9 9950X3D, 2560x1440, DLSS Quality, **no frame generation**, standing still for 8 seconds:

| Place | Average fps |
|---|---|
| Cliff | 121 |
| Overlook | 91 |
| Jungle | 88 |

## Multithreading

Crysis was famous for running badly on every processor. Its engine leaned on one main thread, so more cores barely helped.

![Average fps, worst frames, frame time and busy cores](images/benchmark.png)

| CPU test at 720p | Original threading | Ours | Change |
|---|---|---|---|
| Average fps | 156 | **267** | +72% |
| Lowest fps | 98 | **183** | +87% |
| 1% low | 86 | **143** | +67% |
| Frame time | 6.46 ms | **3.77 ms** | -42% |
| Busy processor cores | 1.5 | **5.6** | x3.8 |

- **A separate render thread:** one frame is drawn while the next one is simulated.
- **Work on many cores:** visibility checks, shadow setup, particles and scene preparation run in parallel.
- **The right cores:** on processors with 3D V-Cache, the game stays on the cores that have it.

**How this was measured:** the island CPU timedemo, 1,500 frames with AI on, 3 to 6 runs per bar, path tracing off. Both sides are *our build*, with the new threading off and on, so only the threading differs. It is not a comparison with the 2007 program. It's one high-end PC, and other processors will differ. With path tracing on, the graphics card is usually the limit, so the gain there is smaller.

## Low latency and frame warp

- **NVIDIA Reflex** is built in and on by default. It keeps frames from queuing up.
- **Our own frame warp** (optional, off by default) is inspired by the idea behind NVIDIA Reflex 2, but it's our code, not NVIDIA's. Just before a frame is shown, it reads the mouse again and turns the picture to match. We also render a border beyond the edges of the screen, so there is real picture to fill the gaps.

At a 60 fps limit, the typical time from mouse movement to the shown picture fell from 2.8 ms to 0.4 ms in our test. That covers the last step in our own pipeline, not total click-to-screen delay. The trade-offs: motion was slightly less accurate, and at a 120 fps limit it dropped some frames.

## Fast loading

Textures load through Microsoft DirectStorage and are unpacked on the graphics card. The first start goes through every level once, packs the textures and builds the shaders for your card. After that, changing levels took about 2 seconds on average on our test PC with an NVMe SSD.

## Co-op

- One player hosts and gets a 16-character code. The code is new for every game.
- The connection is encrypted, and only someone with the code gets in.
- Up to 20 players. We tested 20 copies on one PC. Playing between separate PCs over the internet still has to be tested.
- Extras for messing around: a spawn menu, a physics gun and a gravity gun.

## New textures and scanned models

Photo-scanned rocks, cliffs, tree trunks, sand and props replace many of the originals, along with higher-resolution textures. See [CREDITS.md](CREDITS.md) for the people behind them.

## What you'll need

- The original Crysis from GOG, in English, with no mods
- Windows 10 or 11, 64-bit
- An NVIDIA RTX graphics card
- 16 GB of memory
- An SSD with about 35 GB free

Setup asks where your Crysis is, checks the files against the GOG version and builds a separate copy. Your own Crysis is only read, never changed.

## Known problems

- The sky is too dull in the classic modes.
- Some cutscenes haven't been checked one by one, and one of them shows a black picture.
- Some shadows in the village are too dark.
- The whole story hasn't been played from start to finish on this build.
- Saving and loading, the lower presets and vehicles still need more testing.

## How long this took

Work started in September 2026. By late December that was a little over three months of work and more than 900 commits.

## Thanks

To **Crytek**, for making a game people still talk about almost twenty years later. If you don't own Crysis, please buy it.

*Crysis and CryEngine are trademarks of Crytek. NVIDIA, RTX, DLSS and Reflex are trademarks of NVIDIA. All other names belong to their owners.*
