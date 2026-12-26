[![Rocko App Manager](https://raw.githubusercontent.com/aivrar/rocko-app-manager/main/docs/assets/hero.png)](https://agentrocko.com/)

# Rocko App Manager Wiki

**Rocko App Manager** (`v1.1.0`) is the official Tier 0 starter app, workspace hub, and visual **App Builder** helper for [**Agent Rocko**](https://github.com/aivrar/AgentRocko) (**Rocko Apps v1**).

## What Rocko App Manager does

Agent Rocko keeps its core lightweight by moving optional workspaces, creative tools, and community extensions into isolated **Rocko Apps** under `apps/<app-id>/`. **Rocko App Manager** gives you and your agents four clean tabs inside Canvas:

1. **Pinned & Notes**
   - Pin your active workspace `app_id`s so you and Master Rocko / sub-orchestrators share the same shortlist.
   - Keep shared **Workspace Notes** — edit them directly in Canvas or ask Rocko in chat to update them, backed by conflict-safe revision checks (`expected_revision`).
2. **App Builder** *(new in v1.1.0)*
   - Choose a starting recipe:
     - **Blank Canvas + SQLite** (Tier 0 — zero `.venv`, instant install)
     - **Creative Tool (Shared Rocko)** (Tier 1 — links installed `tts`, `omni`, `comfy`, `vme`, or `browser` read-only)
     - **Wrap External GitHub Repo** (Tier 2 — wraps a third-party GitHub project in an isolated `.venv` overlay)
     - **Custom Python App** (Tier 2 — isolated `.venv` on `E:` reusing Rocko's shared heavy libraries by default)
   - Configure identity, permissions, shared components, pinned `package==version` requirements, and co-drive tools visually.
   - See a **live-validated `rocko-app.json` v1 manifest** update as you type (zero hand-editing JSON), plus a **Pre-Publish Readiness Checklist**.
   - Click **Save Blueprint for Rocko** to persist the blueprint into isolated `data/app.sqlite3` and **Copy Handoff Prompt for Rocko** so Master Rocko reads it via `get_workspace_state` and scaffolds, wraps, builds, tests, and publishes the app under your normal permissions.
3. **GitHub & Wrap Queue**
   - Track community **`agent-rocko-app`** repositories (`rocko-app`) or external GitHub repos (`wrap-candidate`), with a 1-click **Design wrapper** button that pre-fills the App Builder tab.
4. **Co-Drive Log**
   - See every live update made by either you in Canvas (`actor: You`) or an orchestrator in chat, stored in this app's own isolated `data/app.sqlite3`.

## Installing & Removing

- **From Canvas:** Open **Canvas → Apps**, search GitHub for `agent-rocko-app` (or paste `https://github.com/aivrar/rocko-app-manager`), review the Pre-flight summary, and click **Install**.
- **From Chat:** Tell Master Rocko: *"Install `rocko-app-manager` from GitHub."*
- **1-Click Removal:** Click **Remove** in **Canvas → Apps** (or ask Rocko). Its app folder and isolated `data/app.sqlite3` are deleted cleanly without touching Agent Rocko's core or shared libraries.

## Co-Driving with Master Rocko

Rocko App Manager exposes 3 schema-validated tools declared in `rocko-app.json`:

| Tool | Handler | What it does |
| --- | --- | --- |
| `get_workspace_state` | `state.get` | Reads pinned apps, bookmarks, saved `blueprints`, workspace note, and current `revision`. |
| `save_workspace_state` | `state.put` | Saves updated pins, bookmarks, `blueprints`, or notes (guarded by optimistic revision check). |
| `reset_workspace_state` | `state.delete` | Clears all saved state in this app's isolated SQLite database. |

## Security & Isolation

- **Tier 0 runtime:** Pure HTML/JS + isolated SQLite — **zero `.venv`**, instant install, zero bloat.
- **Sandboxed Canvas iframe:** Served under `/apps/rocko-app-manager/*` with `sandbox="allow-scripts allow-forms allow-downloads"` (opaque origin — no `allow-same-origin`, no access to Agent Rocko's session cookies, tokens, or other apps' databases).
- **Scoped permissions:** Only `data.read` and `data.write` against its own `data/app.sqlite3`. Instead of requesting raw filesystem or GitHub write access, the App Builder saves validated blueprints for Master Rocko to execute through normal mediated tools and Approval Cards.

## Links

- [**Rocko Apps Guide (Agent Rocko Wiki)**](https://github.com/aivrar/AgentRocko/wiki/Rocko-Apps)
- [**Agent Rocko Repository**](https://github.com/aivrar/AgentRocko)
- [**agentrocko.com**](https://agentrocko.com/)

---

## Agent Rocko Ecosystem

- **Core Workspace:** [Agent Rocko](https://github.com/aivrar/AgentRocko) · [agentrocko.com](https://agentrocko.com/) · [User Manual](https://agentrocko.com/manual/) · [Windows `.exe` Releases](https://github.com/aivrar/AgentRocko/releases/latest)
- **All 11 Official MIT Rocko Apps:** [Rocko App Manager](https://github.com/aivrar/rocko-app-manager) · [Rocko DAW](https://github.com/aivrar/rocko-daw) · [Rocko 3D Studio](https://github.com/aivrar/rocko-3d-studio) · [Rocko Game Studio](https://github.com/aivrar/rocko-game-studio) · [Rocko CAD Studio](https://github.com/aivrar/rocko-cad-studio) · [Rocko Motion Studio](https://github.com/aivrar/rocko-motion-studio) · [Rocko Code IDE](https://github.com/aivrar/rocko-code-ide) · [Rocko LoRA Studio](https://github.com/aivrar/rocko-lora-studio) · [Rocko Talking Studio](https://github.com/aivrar/rocko-talking-studio) · [Rocko Torrent](https://github.com/aivrar/rocko-torrent) · [Rocko Train Studio](https://github.com/aivrar/rocko-train-studio)
- **5 Official Curated MIT Skill Packs ([`topic:agent-rocko-skill`](https://github.com/topics/agent-rocko-skill)):** [Rocko GameDev Skills](https://github.com/aivrar/rocko-gamedev-skills) · [Rocko 3D Blender Skills](https://github.com/aivrar/rocko-3d-blender-skills) · [Rocko Motion Video Skills](https://github.com/aivrar/rocko-motion-video-skills) · [Rocko UI Craft Skills](https://github.com/aivrar/rocko-ui-craft-skills) · [Rocko Gemini Dev Skills](https://github.com/aivrar/rocko-gemini-dev-skills)
