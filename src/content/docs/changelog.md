---
title: Changelog
description: Release history and key improvements for HephaestusForge.
---

## `v0.7.1` (December 2026) · Agent Hub fixes

Patch for the **v0.7** series: easier-to-read logs, quieter tool warnings and formatted answers in the Agent Hub, progress when discarding a review, no more duplicate workspaces, and a usable Tool Radar search.

### Fixes
- **Agent Hub: a recovered tool failure is a quiet warning**: in the log, a step that failed but did not stop the run turns amber with details on click; the red box stays for the error that ends a run.
- **Agent Hub: the agent's final answer is formatted**: bold, code and lists render as in Chat, and HTML coming from the agent still shows as text.
- **Agent Hub: a failing tool no longer becomes a run error**: the log separates the command that failed from the error that ends the run.
- **Agent review: Discard shows progress**: after you confirm, the button becomes "Discarding…" and the other actions are disabled until it ends; if it fails, they come back with the error.
- **Settings: each project shows once in the workspace list**: repeated paths (different slashes or letter case on Windows) are merged, keeping the most recent entry.
- **Tool Radar: the search field is wide enough to read**: category chips now scroll sideways.

## `v0.7.0` (December 2026) · Data with Contracts and Parallel Agents

### New
- **Run a Kanban card with AI and review it on screen**: pick the card's agent and role, click "Run with AI", and the agent works in an isolated worktree. When it finishes, the review shows Visual, Diff and Log tabs, with Integrate into project, Ask for a change and Discard; "Complete card" is a separate step.
- **Agent Hub with parallel slots**: up to 2 AI agents at once by default (1 to 4 in Settings), each with its state, card, worktree, elapsed time, live output and its own Cancel, plus an "N active agents" button in the top bar.
- **AI edits studio data without breaking its contract**: new MCP tools read and write tuning, quests, dialogues and item affixes in `.forge/`, check the JSON against the studio's contract before saving, and refuse to overwrite a file that changed since the AI read it. Agents can also create Kanban tasks, write docs and list the project's ids.
- **Kanban with milestones, disciplines and a side inspector**, and **Break GDD into cards**: the AI reads the GDD in read-only mode and proposes cards; only the ones you tick are created.
- **AI suggests kits in Nova encomenda, with the reason**, and **region interviews** for Audio, Narrative and Game Feel & Economy.
- **Preview reads the project's data by contract**: the HTML5 runtime validates tuning, items, quests and maps, and the Dungeon Generator's level map reaches the Preview and the AI.
- **Tool Radar**: LDtk, Pixelorama, Laigter, Material Maker, Blockbench, Dust3D, Goxel, Rigby2D, Bfxr, Furnace, vvd.world and Chickxel, each with an idea for HephaestusForge.

### Fixes
- "Run with AI" in a project without git asks first, and the card gets a "Review" with "Complete card" and "Back to To do".
- Quests, Skill Tree, Loot Table, Parallax 2D, Behavior Tree, Hitbox & Hurtbox, Dungeon Generator, World Map, Achievements and Settings Menu reopen what they saved; the Chat warns when the chosen agent isn't installed.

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
