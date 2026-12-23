# Rocko App Manager Wiki

**Rocko App Manager** is the official Tier 0 starter app and workspace hub for [**Agent Rocko**](https://github.com/aivrar/AgentRocko) (**Rocko Apps v1**).

## What Rocko App Manager does

Agent Rocko keeps its core lightweight by moving optional workspaces, creative tools, and community extensions into isolated **Rocko Apps** under `apps/<app-id>/`. **Rocko App Manager** gives you and your agents one clean place inside Canvas to organize them:

1. **Pinned & Notes**
   - Pin your active workspace `app_id`s so you and Master Rocko / sub-orchestrators share the same shortlist.
   - Keep shared **Workspace Notes** — edit them directly in Canvas or ask Rocko in chat to update them, backed by conflict-safe revision checks (`expected_revision`).
2. **GitHub & Wrap Queue**
   - Track community **`agent-rocko-app`** repositories you want to install (`rocko-app`), or external GitHub projects (`wrap-candidate` — e.g. a DAW, audio tool, or utility) you want Rocko to wrap into an isolated Rocko App.
3. **Co-Drive Log**
   - See every live update made by either you in Canvas (`actor: You`) or an orchestrator in chat, stored in this app's own isolated `data/app.sqlite3`.

## Installing & Removing

- **From Canvas:** Open **Canvas → Apps**, search GitHub for `agent-rocko-app` (or paste `https://github.com/aivrar/rocko-app-manager`), review the Pre-flight summary, and click **Install**.
- **From Chat:** Tell Master Rocko: *"Install `rocko-app-manager` from GitHub."*
- **1-Click Removal:** Click **Remove** in **Canvas → Apps** (or ask Rocko). Its app folder and isolated `data/app.sqlite3` are deleted cleanly without touching Agent Rocko's core or shared libraries.

## Co-Driving with Master Rocko

Rocko App Manager exposes 3 schema-validated tools declared in `rocko-app.json`:

| Tool | Handler | What it does |
| --- | --- | --- |
| `get_workspace_state` | `state.get` | Reads pinned apps, bookmarks, workspace note, and current `revision`. |
| `save_workspace_state` | `state.put` | Saves updated pins, bookmarks, or notes (guarded by optimistic revision check). |
| `reset_workspace_state` | `state.delete` | Clears all saved state in this app's isolated SQLite database. |

## Security & Isolation

- **Tier 0 runtime:** Pure HTML/JS + isolated SQLite — **zero `.venv`**, instant install, zero bloat.
- **Sandboxed Canvas iframe:** Served under `/apps/rocko-app-manager/*` with `sandbox="allow-scripts allow-forms allow-downloads"` (opaque origin — no `allow-same-origin`, no access to Agent Rocko's session cookies, tokens, or other apps' databases).
- **Scoped permissions:** Only `data.read` and `data.write` against its own `data/app.sqlite3`.

## Using this repo as a template

Want to build and share your own Rocko App?

1. Inspect `rocko-app.json`, `ui/index.html`, and `ui/app.js` in this repo (or click **Scaffold new app** in **Canvas → Apps**).
2. Choose your runtime tier (`0` for UI/SQLite-only, `1` to reuse installed Rocko shared components read-only, or `2` for an isolated per-app `.venv` overlay that still reuses Rocko's shared heavy libs by default).
3. Run **Publish Preview** (scans for secrets and skips private `data/` and `.venv/`) and click **Publish to GitHub** — Agent Rocko tags your repo with `agent-rocko-app` so any other Agent Rocko user can find and install it in one click.

## Links

- [**Rocko Apps Guide (Agent Rocko Wiki)**](https://github.com/aivrar/AgentRocko/wiki/Rocko-Apps)
- [**Agent Rocko Repository**](https://github.com/aivrar/AgentRocko)
- [**agentrocko.com**](https://agentrocko.com/)
