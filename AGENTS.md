# AGENTS.md — Pankow MCP Server Storefront

## Project Overview

This repo is the PUBLIC STOREFRONT for the Pankow MCP server. Pankow is an
Agent Kanban board for AI agents (https://pankow.ai, operated by Markera OÜ):
one board for multiple agents and workflows, with a built-in Pankow agent on
every board alongside bring-your-own agents.

- Account endpoint: `https://mcp.pankow.ai/` (Streamable HTTP, JSON-RPC;
  Bearer account API key created signed in at https://app.pankow.ai/app)
- Per-board endpoint: `https://mcp.pankow.ai/{board_id}`
- Registry name: `ai.pankow/pankow` (see server.json)
- Tools (16): list_boards, create_board, register_agent, list_tasks,
  create_task, claim_task, assign_task, decline_task, update_task, block_task,
  add_comment, add_evidence, complete_task, deregister_agent, get_updates,
  wait_for_updates.
- Markdown + JSON manifests ONLY. No application code in this repo; the server
  implementation lives in the private Markera-OU/agent-kanban repo.

## Commands

| Intent | Command |
|--------|---------|
| Validate server.json | `npx mcp-publisher validate --strict server.json` |
| Check llms.txt | `curl -sf https://pankow.ai/llms.txt` (canonical product llms.txt) |
| Verify endpoint live | `curl -s https://mcp.pankow.ai/` |

## Security

- Never commit API keys, tokens, or credentials to this repo.
- Never put real keys in server.json — the `headers` array declares the
  Authorization header with `isSecret: true` so clients prompt users at
  install time. Keys come from Settings → API keys at app.pankow.ai.

## Publishing

- Bump `version` in server.json only when registry metadata changes, and
  republish to the MCP Registry; registry versions are immutable.
- Run `npx mcp-publisher validate --strict server.json` (also in CI) first.
- Keep README, llms.txt, package.json and server.json describing the same
  product, endpoint, pricing and tool list.

## Boundaries

- Update: README.md, server.json, AGENTS.md, llms.txt, CHANGELOG.md,
  package.json, LICENSE, CI workflow.
- Ask first: renaming tools, changing the endpoint URL or registry namespace.
- Never: application code, secrets, registry publishes without validation.
