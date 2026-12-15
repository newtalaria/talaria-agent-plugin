# Changelog

## 0.3.1 — unreleased (release at the v2 deploy)

### Changed

- Skills and README target the Talaria v2 MCP (54 tools): `query` (with `signal`) replaces `search_events`, `search_traces`, `search_logs` and `search_sessions`; `get_project` stats replaces `get_project_stats`; `list_docs`, `create_project` and `get_source_map` are gone. Scopes are `mcp:read`, `mcp:setup`, `mcp:operate`, `mcp:keys` (`mcp:write` no longer exists).
- `scripts/mcp-tools.json` re-synced to the 54-tool inventory (new_talaria main 7fb372b); removed v1 names are listed as deprecated so the check fails on them.

## 0.3.0 — 2026-10-31

### Changed

- All five skills now reference current Talaria MCP tool names (`search_issues`, `get_issue`, `list_projects`, `list_docs` / `search_docs` / `get_doc`, `list_suspect_commits`, `set_feature_flag_off` / `set_feature_flag_percent`, and related D2 renames). Playbook paths use `agents/add-talaria` and current docs tool arguments.
- Auth guidance uses current key prefixes (`tal_sk_`, `tal_pk_`, `tal_mon_`) instead of legacy `tal_live_…`.

### Added

- `scripts/mcp-tools.json` — canonical 44-tool allowlist (sync from `dunatron/new_talaria` `docs/mcp-tools.json`).
- `scripts/check-skill-tools.mjs` — fails CI/local runs when skills reference unknown or deprecated tool names.

## 0.2.2 — 2026-10-29

Repository renamed to newtalaria/talaria-agent-plugin (old URL redirects). No functional changes.

## 0.2.1 — 2026-10-29

### Fixed

- Root `mcp.json` now declares `"type": "streamable-http"`, so it validates against the Agent Plugins 1.0 MCP schema. GitHub Copilot CLI and VS Code agent plugins previously skipped the untyped entry and installed only the skills; they now wire up the hosted MCP too. `.mcp.json` (Claude Code / Grok Build) and `gemini-extension.json` are unchanged.

## 0.2.0 — 2026-10-29

Added instrumentation and observability skills to complete the sold agentic loop.

### Added

- `talaria-instrument`: Add Talaria SDK, create project/key, wire SDK from docs, send first test event, verify ingest
- `talaria-observe-performance`: Read-only health and performance overview (stats, traces, spans, queries, sessions, monitors)

### Improved

- Updated `talaria-get-started`, `talaria-triage-issue`, and `talaria-verify-fix` with cross-links to new skills
- Enhanced skill descriptions with clearer boundaries and hand-offs

Loop now covers: **get-started → instrument → observe → triage → verify-fix**

## 0.1.0 — 2026-10-29

Initial public release.

- Hosted Talaria MCP at `https://api.newtalaria.com/mcp` (Streamable HTTP, OAuth)
- Skills: `talaria-get-started`, `talaria-triage-issue`, `talaria-verify-fix`
- Cursor (`.cursor-plugin`) and Grok Build (`.grok-plugin`) manifests
- MIT license · Talaria Labs
