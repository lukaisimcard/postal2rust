<div align="center">

# Postal 2 Rust/Bevy

**A clean-room reimplementation of the POSTAL 2 engine in Rust and Bevy.**<br>
Play the full game from your own copy on a modern renderer, without the original executable.

[![Release](https://img.shields.io/github/v/release/lukaisimcard/postal2rust?include_prereleases&label=download&color=c0392b)](https://github.com/lukaisimcard/postal2rust/releases)
![Rust](https://img.shields.io/badge/Rust-2024-dea584?logo=rust&logoColor=white)
![Bevy](https://img.shields.io/badge/Bevy-0.19-232326?logo=bevy&logoColor=white)
![Platforms](https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20macOS-4a4a4a)
![License](https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-2f6f9f)

<img src="docs/media/hero.jpg" alt="First-person gameplay with the shotgun" width="100%">

[Download](https://github.com/lukaisimcard/postal2rust/releases) ·
[Screenshots](#screenshots) ·
[Playing](#playing) ·
[Controls](#controls) ·
[Known issues](#known-issues) ·
[Building](#building-from-source)

</div>

---

## About

Postal 2 Rust/Bevy is a from-scratch engine that loads the maps, meshes, textures, sounds and compiled UnrealScript of an installed copy of **POSTAL 2** and runs them. It's written in Rust on top of the [Bevy](https://bevyengine.org) game engine. The gameplay logic comes from the game's own script bytecode, run by a custom UnrealScript virtual machine, so the game behaves the way the original scripts say it should.

> [!NOTE]
> **Work in progress.** This is an unfinished, unofficial port. The whole week (Monday to Friday plus Apocalypse Weekend) can be played from start to finish, but expect visual differences, AI oddities, missing effects and bugs compared with the original game. Bug reports are welcome.

> [!IMPORTANT]
> This repository contains **no game assets** (maps, textures, sounds, meshes, scripts) and **no original or decompiled game code**. Everything is read at runtime from a legitimately owned install, for example the Steam *POSTAL 2* (POSTAL2Complete) edition.

## Highlights

- **Runs the original game scripts.** An UnrealScript VM with states, latent functions, iterators and timers runs the shipped bytecode unchanged.
- **Faithful rendering.** BSP worlds with baked lightmaps, layered terrain with decorations, sky zones, projector decals, distance fog and the original material graph.
- **Full world simulation.** UE2-style physics for walking, falling, swimming, ladders, movers and volumes, with swept collision and NPC navigation over the original path network.
- **Characters and combat.** Skeletal animation with channel blending, first-person weapons, hit reactions, ragdolls, blood and decals.
- **Particle effects.** Sprite, mesh, beam and strip emitters simulated in parallel. Gasoline and fire run on the original fluid scripts.
- **Everything around it.** Positional audio and music, the original HUD and menus, cutscenes, RoQ movies, your own key bindings, and save games.

## Screenshots

<table>
  <tr>
    <td width="50%"><img src="docs/media/menu.jpg" alt="Main menu"></td>
    <td width="50%"><img src="docs/media/errands.jpg" alt="Errand map"></td>
  </tr>
  <tr>
    <td align="center"><sub>Main menu</sub></td>
    <td align="center"><sub>The day's errands</sub></td>
  </tr>
  <tr>
    <td><img src="docs/media/suburbs.jpg" alt="Suburbs"></td>
    <td><img src="docs/media/estates.jpg" alt="Estates"></td>
  </tr>
  <tr>
    <td align="center"><sub>The suburbs</sub></td>
    <td align="center"><sub>Estates at dusk</sub></td>
  </tr>
  <tr>
    <td><img src="docs/media/paradise.jpg" alt="Lower Paradise"></td>
    <td><img src="docs/media/police.jpg" alt="Police station"></td>
  </tr>
  <tr>
    <td align="center"><sub>Lower Paradise</sub></td>
    <td align="center"><sub>The police station</sub></td>
  </tr>
</table>

<p align="center">
  <img src="docs/media/maps.jpg" alt="A selection of the shipped maps" width="100%"><br>
  <sub>All 109 shipped maps load and run.</sub>
</p>

## Playing

1. Download the latest release for your platform from the [Releases](https://github.com/lukaisimcard/postal2rust/releases) page and unzip it anywhere.
2. Run **`Postal2Rust.exe`**. It's the game itself, with a console window for its messages. If the game crashes, the console stays open with the error.
3. If your **POSTAL 2 install folder** isn't found automatically, the game asks for it. That's the folder containing `System`, `Maps` and `Textures`, on Steam usually `...\steamapps\common\POSTAL2Complete`. The choice is saved in `postal2dir.txt` next to the exe.

| Option | What it does |
|---|---|
| `--change-folder` | Ask for the POSTAL 2 folder again |
| `--windowed` | Play in a window instead of fullscreen |
| `--map suburbs-1` | Start directly on a map |

**Requirements:** Windows 10/11 64-bit, a GPU with Vulkan or DirectX 12, and a copy of POSTAL 2. Linux and macOS builds are produced by CI but have had little testing so far.

## Controls

The port reads your bindings from the game's own `User.ini` / `DefUser.ini`, so these are POSTAL 2's defaults and any rebinding in the Controls menu applies.

<details>
<summary><b>Movement and combat</b></summary>

| Key | Action |
|---|---|
| W / A / S / D | Move forward / strafe left / move back / strafe right |
| Mouse | Look |
| Space | Jump (also skips cutscenes) |
| C or Ctrl | Crouch |
| Shift | Walk |
| Left mouse | Fire |
| Right mouse | Alt fire |
| Middle mouse | Reload |
| Mouse wheel | Next / previous weapon (zoom on scoped weapons) |
| 0 to 9 | Weapon slots |
| F | Holster (switch to hands) |
| Q | Kick |
| Z | Throw weapon |

</details>

<details>
<summary><b>Items and actions</b></summary>

| Key | Action |
|---|---|
| E or Enter | Use the selected inventory item / confirm |
| [ / ] | Previous / next inventory item |
| Tab | Inventory menu |
| T | Quick health |
| M | Map |
| X | Throw powerup |
| R | Unzip (piss) |
| B | Talk |
| G | Middle finger |
| H | Dance |
| J | Scream |
| Y | Get down (order people to the ground) |
| K | Suicide |
| L | Toggle inventory hints |

</details>

<details>
<summary><b>Game and port extras</b></summary>

| Key | Action |
|---|---|
| Esc | Pause menu |
| F5 / F8 | Quick save / quick load |
| F9 | Screenshot |
| Pause | Pause |
| ~ (tilde) | Console |
| F1 | Print frame timing to the log *(port extra)* |
| F3 | Debug overlay: FPS, map, player state, position *(port extra)* |
| F10 | Developer menu: cheats, spawn NPCs, teleport, time of day *(port extra)* |
| F11 | Scene editor: pauses the world, Space resumes, left click selects, right mouse looks *(port extra)* |

</details>

## Known issues

Known differences from the original, roughly by impact.

**Gameplay and AI**
- NPC pathfinding handles stairs and blocked spots much better, but busy queues (the EastMall food court) can still jostle.
- Some pawns use poses or idle animations that differ from the original.
- Small hitches can remain right after arriving on a map.

**Rendering**
- Lighting, sky and fog colours still differ in places. The MilitaryBase cell mattresses look like a lattice instead of a solid sheet.
- Explosions and the grenade blast look different (a yellow-grey cloud instead of an orange flash with brown smoke). Tracers are unchecked.
- A few missing details, such as the US flag poster in the police station.

**Not started or out of scope**
- Multiplayer.
- POSTAL 2: Paradise Lost.

## Building from source

Windows, Rust stable with the `x86_64-pc-windows-gnullvm` target and [llvm-mingw](https://github.com/mstorsjo/llvm-mingw). Visual Studio isn't needed. `tools/cargo.bat` wraps cargo with that toolchain, so edit the paths at its top for your machine.

```bat
tools\cargo.bat build --release -p p2game
target\release\p2game.exe --game "C:\path\to\POSTAL2Complete" --map suburbs-1
```

The release ships `p2game.exe` renamed to `Postal2Rust.exe`. Under any name other than `p2game` it defaults to fullscreen and asks for the install folder when needed. For a shipping build use `--profile dist` instead of `--release` (fat LTO, about 10% faster, slow to build, output in `target\dist`). The game needs `libunwind.dll` from llvm-mingw next to it.

Regression modes used during development: `--smoke` boots a set of maps, and `--progress 7` plays every day's errands headlessly.

## Architecture

| Crate | Purpose |
|---|---|
| `p2game` | The game (shipped as `Postal2Rust.exe`): install detection, boot, map actors, the VM host, AI movement, weapons, HUD, menus, save/load |
| `upkg` | Unreal Engine 2 package reader: tables, tagged properties, textures, static and skeletal meshes, animations, BSP, lightmaps, terrain, sounds |
| `uscript` | UnrealScript bytecode interpreter: object graph, states, latent functions, iterators, navigation natives |
| `p2view` | Bevy level renderer: BSP with baked lightmaps, static meshes, terrain, sky, projectors |
| `p2physics` / `p2collide` | UE2 actor physics (walking, falling, swimming, ladders, movers, volumes) and swept collision |
| `p2anim` | Skeletal animation and GPU skinning |
| `p2fx` | Particle emitters and decals |
| `p2sound` / `p2audio` | UE2-style positional audio and music |
| `p2canvas` / `p2input` | UE2 Canvas (HUD, menus, fonts) and input bindings |
| `p2matinee` / `p2movie` / `p2save` | Cutscenes, RoQ movie decoder, save games |
| `p2nav` | Path network loading |

## Legal

POSTAL 2 is © Running With Scissors. This project isn't affiliated with or endorsed by Running With Scissors. Screenshots show this engine running assets from a legally owned copy of the game.

Licensed under MIT OR Apache-2.0.
