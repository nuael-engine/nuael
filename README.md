# Nuael Engine

**A game engine on the Deno + JavaScript stack — build your game into a single native exe with one button. No toolchains, no Python, no installers.**

> **Status: pre-alpha (v0.2.61-pre-alpha).** Things work, things may change. Feedback welcome.
>
> **0.2.3 — "materials and 3D."** Materials became live project assets with their own Inspector editor and viewer — one shared file, no per-scene copies. 3D arrived: assets and entities preview in a real 3D viewport (rendering by [Orillusion](https://www.orillusion.com/)), GLB models import with quarantine for broken files, and the project graph turned into a scene surface (context menu, camera, guarded delete, start scene).

*To make dreams sing in your heart again.*

**Project website: [nuael.com](https://nuael.com)** · **itch.io: [tvortsa.itch.io/nuael](https://tvortsa.itch.io/nuael)** — downloads and news.

![Nuael Editor](docs/media/editor.png)

## Why Nuael

- **One-button builds** — from project to a single cross-platform exe. Download → open → press Build → ship.
- **Prototypes (stamps)** — design an entity once, stamp it across scenes, propagate changes or reset overrides. Spawn prototypes at runtime from scripts.
- **Built-in ML (zml)** — train tiny NPC brains (10–100k params) **locally, inside the engine, no Python**. NPC behavior is learned data: retrain with a different reward, get a different character.

## The editor

- **Context-coded workspace** — scene, prefab and prototype each carry their own color, header and actions. You always know exactly what you're editing.
- **Materials as shared assets** (0.2.3) — a material is one live `*.material.json` in the project, referenced by scenes (`mesh3d.material_ref`), edited in the Inspector with an explicit draft, save/revert and its own undo. A material in use cannot be deleted silently: the editor refuses and reports the reference count.
- **3D previews and GLB import** (0.2.3) — assets and entities open in a 3D viewport with live sync and correct orientation; broken GLB files are quarantined instead of swallowed; primitives are created from the Soft Neon submenu. 3D rendering runs on Orillusion.
- **Project graph as a scene surface** (0.2.3) — single click selects a scene node, double click enters it, the camera persists per project (safe viewport, Reset, Fit); context menu offers Make start scene, Disable/Enable, Show/Hide assets, Open, Delete; the active, start and last scenes are protected.
- **Assets** — sprites, flipbooks, TexturePacker atlas import (both JSON flavors).
- **Transform gizmos** in every world — scene, prefab, prototype alike.
- **Honest undo/redo** — atomic, one operation per step, in editor and runtime alike.
- **Hotkeys with scopes**, process-pair architecture: the editor and the running game show the same change.

## The demos (see Releases)

| Demo | Shows |
|---|---|
| **Space Shooter** | Full game frame: splash → lobby → levels → win/lose. Atlases, animation, sound, project settings, one-button build. |
| **ZML NPC Arena** | Two NPCs, one technology: «trained to fight» vs «trained to never fight». The difference is a training command, not code. |

## Quick start

1. Grab `NuaelEditor` from **Releases**.
2. Open a demo project, press **Play**.
3. Press **Build** → get a single exe of the game.

## Troubleshooting

The editor runs quietly by default: the console window is hidden and everything is written to `logs/nuael.log` next to the executable. If something breaks:

1. Launch `NuaelEditor.exe --debug` — keeps the console visible, turns on debug logging and opens DevTools. `--help` lists every flag (`--browser edge|chrome|firefox|any`, `--log-level`). (Advanced users and bug reports only.)
2. Reproduce the issue.
3. Send us the console output and `logs/nuael.log`.

## Stack

Deno 2 · WebUI · PixiJS v8 · Orillusion (3D) · custom ECS · Process Pair architecture · zml (local RL micro-models)

## Roadmap

Pre-alpha → stabilization → **2D and 3D in one editor** (3D layer on Orillusion, live since 0.2.3) → GUI framework spin-off.

## License & pricing

The editor and demos are distributed as **freeware binaries** (see LICENSE). Source code is not public at this stage.

**All pre-alpha and alpha versions are free.** Terms may be revised from the beta stage onward — but anything you've already downloaded stays free under the terms it shipped with. Your games are always yours.

---
*Made by Tvortsa. Pre-alpha — we're just getting started.*
