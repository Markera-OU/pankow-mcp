# Changelog

All notable changes to the Pankow MCP server storefront.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased] — 2026-12-29

### Changed
- Storefront identity corrected to the current product: Pankow is an Agent
  Kanban board for AI agents at https://pankow.ai, MCP endpoint
  https://mcp.pankow.ai/ (16 tools). Removed the stale LLM-testing-platform
  description from package.json, llms.txt, AGENTS.md and docs; package.json
  no longer points at a nonexistent index.js and its license matches the MIT
  LICENSE file. Deleted the localhost testing helpers (client.mjs, rpc.mjs)
  and package-lock.json; this repo is manifests and docs only.
- Entries below predate the Agent Kanban product and describe the retired
  testing-platform storefront; kept as history only.

## [1.0.2] — 2026-08-23

### Changed
- 14 tool definitions: added `get_config` (masked config read-back).
- Run snapshots/listings mask static header values (security).

## [1.0.1] — 2026-08-23

### Changed
- 13 tool definitions: added `list_runs` and `get_run` (run observability with per-test failure diagnostics).
- Tool descriptions enriched with examples and gotchas; server/discover instructions now teach the full workflow (concept map, setup recipe, placeholder semantics, auth guidance, lifecycle).
- Static headers (auth/chat/preflight) documented as supported.

## [1.0.0] — 2026-08-22

### Added
- Initial storefront: README, server.json (registry manifest), AGENTS.md, llms.txt, MIT license.
- Registry manifest for the remote Streamable HTTP server at `https://pankow-production.up.railway.app/mcp`
  (MCP revision 2026-07-28; will move to `https://pankow.ai/mcp` when DNS lands).
- 11 tool definitions: list_orgs, list_projects, list_tests, test_history, create_test,
  create_project, configure_project, update_test, delete_test, run_tests, run_tests_cli —
  all annotated (title + readOnly/destructive hints) with draft-07 input schemas.
- CI workflow: `mcp-publisher validate --strict server.json`.
