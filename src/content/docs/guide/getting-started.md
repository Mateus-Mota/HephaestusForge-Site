---
title: Quick Start & Creation Ritual
description: The shortest path from installing HephaestusForge to running and organizing your first playable game project.
---

This guide covers the fastest path from opening **HephaestusForge** for the first time to running a structured game project in your engine.

## 1. Recommended Requirements

- **Operating System**: Windows 10/11 (x64) with WebView2 Runtime (pre-installed on Windows 11).
- **Game Engine** *(optional — choose the engine for your project)*:
  - The Ritual offers **Godot 4**, **HTML5/Canvas**, **Roblox Studio (Rojo)**, **Raylib/C++**, and **Custom/Other** for external engines such as **Unity**, **Unreal Engine**, and **Love2D**.
  - When direct launch is available, open the engine menu in the top bar and select **Configure Engine Executable...**.
- **Git** *(optional)*: enables per-task branches, live status, and assisted commits from Kanban.
- **Local Kenney Starter Packs Library (CC0)** *(optional)*: bootstraps new projects with ready-to-use sprites, tiles, and audio — see [Local Assets, Starter Packs & External Tools](/guide/assets-and-starter-packs/).

## 2. Creating a New Game via the Ritual

1. From the **Main Menu**, click **New Game** (or open an existing workspace).
2. Enter your **project name**, **destination folder**, and one of the Ritual's engine options: **Godot 4**, **HTML5/Canvas**, **Roblox Studio (Rojo)**, **Raylib/C++**, or **Custom/Other**.
3. If you select **HTML5/Canvas**, choose whether to start with no Web library, Three.js, Babylon.js, Phaser or decide later. This choice is optional and no 3D library is forced.
4. *(Optional)* Pick a **Starter Pack** from your local Kenney library.
5. When the Ritual finishes, HephaestusForge automatically generates:
   - Living documentation structure (`docs/gdd/`, `docs/coordination/tasks/`, `docs/coordination/decisions/`).
   - Initial asset manifest (`.forge/starter_assets.json`).
   - **Playable main scene** (for Godot 2D projects with a Starter Pack), complete with visible ground, sized room, and reachable platform.

:::tip[No vendor lock-in]
The Ritual generates plain Markdown and JSON plus, when applicable, engine-native files for the selected engine (for example `.tscn`, `.gd`, and `.tres` for Godot). You can open the project in the configured engine or any Git client at any time without needing HephaestusForge running.
:::

## 3. Running Your Game (`Play / F5`) & Using the Studios

- Click **Play (`F5`)** in the top bar to run your project in the configured engine. Godot 4 is one supported example with direct launch integration.
- Open **Studios** (the Workbench) to author sprite animations, 2D shaders, HUD layouts, or tilemap collisions.
- When exporting from a 2D studio (*Sprite Animation*, *Shader VFX 2D*, *HUD*, or *Tilemap*), click **"Use in main scene"** to wire the output directly into `.forge/starter_assets.json`.

:::note[First time configuring an engine?]
If `Play (F5)` does not launch automatically, open the engine menu in the top bar and select **Configure Engine Executable...**. For Godot 4, see [Godot 4 Integration & Troubleshooting](/guide/godot-integration-and-troubleshooting/) for the detailed setup.
:::

## 4. Apprentice Tour

If you want to explore the interface safely without touching your own project, open the bundled **`ForgePong`** demo from the Main Menu and start the **Apprentice Tour**. You can move forward, go **Back** at any stop, or skip at any time.
