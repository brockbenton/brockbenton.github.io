---
layout: project
title: ttybuffs
description: CU Boulder's main campus at 1:1 scale, walkable in your terminal over SSH, built from OpenStreetMap and aerial LiDAR
importance: 0
---

## Overview

ttybuffs is a multiplayer, 1:1 model of CU Boulder's main campus that you walk
around in your terminal. There's nothing to install. You SSH in, and the server
renders the campus as colored text and streams it to you, along with the other
players who are connected.

```sh
ssh -C -p 2222 ttybuffs.northcentralus.cloudapp.azure.com
```

Use a truecolor terminal (Kitty, WezTerm, Ghostty, iTerm2). `-C` turns on
compression so frames arrive faster.

The engine is a fork of [ttyworld](https://github.com/gl00mt1t4n/ttyworld),
used with the author's permission. ttyworld shipped with Purdue's campus. I
replaced that with a CU Boulder bake built from public map and elevation data,
and made the changes to the engine and server that it needed.

## How It Works

**High level.** An offline bake turns map and elevation data into a single
campus mesh plus a small sidecar file with spawn points, warps, terrain, and
the skyline. The SSH server loads both, renders a frame for each connected
player from their own camera, and sends it as terminal escape codes.

**Low level: the campus bake.**

1. **Map.** `build_cuboulder.py` reads a pinned OpenStreetMap extract of main
   campus: building footprints, paths, lawns, water, and trees.
2. **Elevation.** `lidar_fetch.py` pulls the USGS 3DEP point cloud for
   Boulder, and `lidar_derive.py` reduces it to a 1 m grid of bare ground and
   structure height, which is committed to the repo.
3. **Terrain.** The bare-earth grid becomes an 8 m terrain mesh. Lawns, paths,
   and water are clipped onto it, and buildings and props stand on the slope.
4. **Buildings.** For 2,079 of 2,187 footprints, the bake measures eave
   height, whether the roof is pitched or flat, ridge rise, and any taller
   towers from the LiDAR. The rest fall back to defaults.
5. **Style.** Buildings get CU's Tuscan Vernacular look: sandstone walls and
   red tile hip roofs. Landmarks like Old Main, Macky, the Fiske and SBO
   domes, the Engineering Center, and the bison statue are hand-modelled.
6. **Folsom Field.** The lower stands are dug into the hillside, so the
   seating tiers are sampled from the full surveyed surface.

The server reads the same terrain grid from the sidecar, so warps, map
teleports, landing, and the flight ceiling all keep players on the ground.

## What I Built

- The CU Boulder bake pipeline and LiDAR tools in Python: OSM parsing,
  terrain meshing, building height and roof measurement, and landmark
  overrides
- A skyline backdrop in the renderer, with the Flatirons drawn as a parallax
  layer
- Scene-driven spawns, warps, and skyline in the SSH server, plus a live
  day/night cycle with the sun setting behind the Flatirons
- A fix for `SIGTERM` being ignored: `signal()` set `SA_RESTART`, so
  `accept()` stayed blocked until the next connection. Switching to
  `sigaction` made stops and restarts immediate.
- Deploy scripts that install the server as a hardened systemd service and
  provision an Azure VM, with an optional self-destruct timer
- A trailer recorder that feeds scripted camera paths through the player
  render pipeline and encodes 1080p60 video

## Controls

| Action | Keys |
| :--- | :--- |
| Move | `WASD` (double-tap `W` to sprint) |
| Look | Arrows, `IJKL`, or mouse drag |
| Jump / fly | `Space` (3× to fly), `C` / `F` descend / land |
| Warp | `5` Norlin · `6` Old Main · `7` Folsom · `8` UMC · `9` Engineering · `0` Farrand |
| Map | `M` (right-click to teleport) |
| Time / weather | `1`–`4` day / sunset / night / live · `U` weather |
| Chat / quit | `Enter` / `Q` |

## Stack

- **Renderer and server:** C17, libssh
- **Bake:** Python, NumPy
- **Data:** OpenStreetMap (ODbL), USGS 3D Elevation Program LiDAR
- **Deploy:** Azure, systemd

## Repo

[github.com/brockbenton/ttybuffs](https://github.com/brockbenton/ttybuffs)
