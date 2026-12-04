---
title: Changelog
description: Release history and key improvements for HephaestusForge.
---

## `v0.6.0` (December 2026) · Hybrid PoC: Studios ↔ Preview

### New
- **Playable prototype from the studios**: forging a project, the Creation Ritual writes the starting data in `.forge/` and a playable HTML5 draft that opens straight in the Preview.
- **Live tuning and assisted playtest in the Preview**: tuning applies to the running game without a reload, AI (Vibe Code) on the side, and "Report bug" or "Report idea" capture a screenshot, a short clip and the game log into a Kanban task.
- **Richer Nova encomenda**: guided interview, loop and hook variations, art direction with reference images, and a searchable, grouped Ritual library.
- **AI Agents hub** in Main Menu Settings, with detection, login, MCP and default agent; GitHub Copilot CLI, Cline and Freebuff join the catalog.
- **Studios remember their state**, resizable panels on every screen, and Shader 2D animates sprite sheets.

### Improvements
- **Ideation with AI runs only in Claude Code**: the Nova encomenda AI and the studios' "Generate with AI" use Claude Code, the only agent with a verified no-tools, no-MCP mode; other agents still work in the Chat.
- **Safer AI**: Preview captures only when the app asks, game log capped and marked untrusted, ideation only in a verified no-tools mode, "Connect MCP" asks first, and exporters escape generated code.

### Fixes
- HTML5 projects show as HTML5 and Play opens the Preview; Chat text is selectable; saving tuning keeps edits; playtest reports no longer overwrite each other; plus 15+ fixes across the studios, Preview, AI and import.

---

## `v0.5.0` (November 2026) · VibeCoding First: Main Chat & AI in Studios

### New
- **Main AI Chat & unified side drawer**: AI Chat is now the primary screen (`Ctrl+J`), sharing conversation history, active agent and context chips with the side drawer, with a responsive two-column widescreen layout, resizable composer and one-click shortcuts to GDD, Kanban, Studios and Godot.
- **Generate with AI in Studios (read-only mode) + Agent Picker**: Dialogue, Quest, Skill Tree and Lore (Codex/GDD) studios can generate structured JSON directly from the active AI agent (Claude Code, Antigravity, Gemini, OpenCode or Codex) with explicit model selection and project-theme context.
- **Think through your game with AI in Nova encomenda**: interactive ideation panel, per-field ✨ suggestions, starter-pack suggestions from your Resource Library, open Spark Tags catalog with reference games (Hades, Celeste, Stardew Valley, Hollow Knight), and handoff straight into the project's Chat.
- **Genre-aware starter HUD & Main Menu Settings**: peaceful genres (Tycoon, Cozy, Narrative, Simulation, Puzzle) start with clean resource counters instead of a combat HP bar; Settings are accessible directly from the Main Menu to configure default project and Resource Library folders.

### Fixes
- Friendly external-tool-missing alerts with direct download/configuration actions, Unicode/Windows-safe project folder slugs, `Tilesheet.txt` grid/spacing inference in Sprite Studio, neutral AI labels, Godot version auto-detection and stale MCP connection recovery.

---

## `v0.4.0` (November 2026) · AI integration

### New
- **AI agents inside the app**: Claude Code, Codex, OpenCode, Gemini and Antigravity run directly in the project, with live output, ongoing conversation, a review of what changed and per-file undo.
- **HephaestusForge as an MCP server**: agents read the GDD, tasks, assets, studios, search and graph, and move Kanban tasks.
- **Agent sign-in from the app** and an **AI panel** with its own top-bar button and full-screen mode.
- **Studios connected to Godot**: "Connect to Godot", HTML5 "Test in Preview" and a bridge between the RPG studios.
- Resizable side panels; the app opens maximized.

### Fixes
- Switching projects no longer mixes data from the previous one (Codex, Gallery, Map, Graph and FSM).
- Nova encomenda "Back" button, HTML5 previews in the installed app, the tour and the Ritual HUD.

---

## `v0.3.0` (November 2026)

### Highlights & UX
- **Fully customizable sidebar**: every module (including GDD, Kanban, Project Map, and Studios) can be pinned, unpinned, and reordered with live count badges and a *Restore default bar* action.
- **Native pointer-event Kanban drag-and-drop on Windows WebView2**: smooth manual card dragging across columns with target-lane highlighting.
- **Playable main scene wired to Starter Packs & 2D Studios**: Godot 2D projects created via the Ritual start with a playable scene and direct *"Use in main scene"* studio hooks.
- **Public Tools Radar**: renamed in Skills to cover both open-source and public developer tools.
- **Cleaner Asset Catalog**: removed 14 duplicated internal studio shortcuts from the catalog header in favor of a single *Open Studios →* button.

### Architecture & Quality
- **Zero `: any` in production code** (`0 errors, 0 warnings` across static lint and design-token checks).
- **Deep modularization** of core workspaces and studios (`PromptWorkspace`, `SkillsWorkspace`, `FlowWorkspace`, `SettingsWorkspace`, `AssetDetailModal`, `ProjectForgeWizardModal`, `TaskDetailModal`, `Navigator`, `CameraZoneStudioModal`, `Parallax2dStudioModal`).
- **Expanded unit test coverage** across frontend utilities and core Rust modules.

---

## `v0.2.5`
- Initial desktop release of the Tauri v2 Full-Rust host with CodeMirror 6 GDD editor, LexoRank Kanban, Cytoscape Knowledge Graph, Asset Catalog, and 2D/3D Studios.
