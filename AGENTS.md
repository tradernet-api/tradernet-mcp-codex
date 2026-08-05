# AGENTS.md — tradernet-mcp-codex

Codex client integration for Tradernet MCP (Streamable HTTP). This repo does
**not** host the remote MCP server; it ships Codex plugin metadata, MCP config,
and a safety skill.

## Human entry (GitHub / Pages)

README **Three steps** (login → create API key → feed this repo URL to Codex)
comes first. Technical agent path is below that.

## Components

| Name | Path | Purpose | Interface | Dependencies |
|------|------|---------|-----------|--------------|
| Codex plugin | `.codex-plugin/plugin.json` | Plugin manifest; homepage `https://mcp.tradernet.com/` | Codex plugin loader | `.mcp.json`, `skills/` |
| MCP config | `.mcp.json` | Server `TN` → `https://tradernet.com/mcp/tn` with `env_http_headers` and write/trade `approval_mode: prompt` | Codex MCP | Env: `TN_API_KEY`, `TN_API_SECRET`, optional `TN_SID` |
| Skill | `skills/tradernet-mcp/SKILL.md` | Connect checklist, SID refresh to `~/.config/tn-mcp/session.env`, data quirks, dangerous-tool confirmation | Codex skills | Tradernet MCP tools (~61) |

## Auth / secrets (do not invent alternatives)

- Credentials: `~/.config/tn-mcp/credentials.env` (`TN_API_KEY`, `TN_API_SECRET`; optional `TN_LOGIN` / `TN_PASSWORD`)
- SID cache: `~/.config/tn-mcp/session.env` (`export TN_SID=...`)
- Never solicit secrets in chat; never commit `credentials.env` / `session.env`
- Env headers are read at Codex process start — source files, fully quit, relaunch from that shell
- One-message MCP-only merge may lack approval prompts until plugin `.mcp.json` policies are merged

## Related client repos

- Cursor: https://github.com/tradernet-api/tradernet-mcp-cursor
- Claude Desktop: https://github.com/tradernet-api/tradernet-mcp-claude
- Landing: https://mcp.tradernet.com/
