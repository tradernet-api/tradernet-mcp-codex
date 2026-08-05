# Tradernet MCP for Codex

**Trade-grade Tradernet API tools inside OpenAI Codex.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-1.0.0-green.svg)](https://github.com/tradernet-api/tradernet-mcp-codex/blob/master/.codex-plugin/plugin.json)
[![MCP](https://img.shields.io/badge/MCP-Streamable%20HTTP-0A84FF.svg)](https://modelcontextprotocol.io/)
[![Platform](https://img.shields.io/badge/platform-OpenAI%20Codex-0A84FF.svg)](https://openai.com/codex)
[![GitHub stars](https://img.shields.io/github/stars/tradernet-api/tradernet-mcp-codex?style=social)](https://github.com/tradernet-api/tradernet-mcp-codex/stargazers)

[Landing](https://mcp.tradernet.com/) ·
[API docs](https://tradernet.com/tradernet-api/mcp) ·
[Get API key](https://tradernet.com/tradernet-api/auth-api) ·
[Report issue](https://github.com/tradernet-api/tradernet-mcp-codex/issues)

---

> **Warning:** Every call runs against a **real Tradernet account** — real data, orders and money. Use a dedicated test account, not your production one.

## Three steps

If you opened this page yourself (GitHub / GitHub Pages) — do only this:

1. **Log in** to your Tradernet account:  
   [tradernet.com/login](https://tradernet.com/login)
2. **Create an API key** (`apiSecret` is shown only once):  
   [tradernet.com/tradernet-api/auth-api](https://tradernet.com/tradernet-api/auth-api)
3. **Feed this page to your AI** — open [OpenAI Codex](https://openai.com/codex) and send this URL (or paste the whole page):  
   `https://github.com/tradernet-api/tradernet-mcp-codex`  
   Ask it to connect Tradernet MCP using this guide.

That is enough. The agent will set up env, MCP config, relaunch and smoke checks.
Details below are for the agent (or for you if you prefer to do it by hand).

## Connect in one agent message (for the AI)

Use this if the user already completed **Three steps** (logged in + has an API key)
and asked you to connect Tradernet MCP from this page.

### Credentials file

Save keys locally (**never paste secrets into chat**). The human edits the file:

```bash
mkdir -p ~/.config/tn-mcp && chmod 700 ~/.config/tn-mcp
cat > ~/.config/tn-mcp/credentials.env <<'EOF'
export TN_API_KEY="your-apiKey"
export TN_API_SECRET="your-apiSecret"
# optional — SID / login tools:
# export TN_LOGIN="user@example.com"
# export TN_PASSWORD="your-password"
EOF
chmod 600 ~/.config/tn-mcp/credentials.env
```

### Load env and start Codex from that shell

GUI / Dock / Start Menu launches often miss these variables:

```bash
source ~/.config/tn-mcp/credentials.env
# optional — also load a refreshed SID later:
# [ -f ~/.config/tn-mcp/session.env ] && source ~/.config/tn-mcp/session.env

# fully quit Codex first, then relaunch from this shell, e.g.:
codex
```

Optional persistent load in `~/.zshrc` / `~/.bashrc`:

```bash
[ -f ~/.config/tn-mcp/credentials.env ] && source ~/.config/tn-mcp/credentials.env
[ -f ~/.config/tn-mcp/session.env ] && source ~/.config/tn-mcp/session.env
```

### Agent checklist

Paste into Codex if the user did not already feed this whole page:

```
Connect Tradernet MCP using https://github.com/tradernet-api/tradernet-mcp-codex

1) Do not print or request secrets in chat. Confirm that
   ~/.config/tn-mcp/credentials.env exists with TN_API_KEY and TN_API_SECRET.
   If missing — create the file with empty placeholders and stop; tell me to
   fill it in myself, then re-run.

2) Merge this into the active Codex MCP config (.mcp.json in this project, or
   the user/plugin MCP config Codex is using) under "mcpServers", without
   removing other servers:

  "TN": {
    "url": "https://tradernet.com/mcp/tn",
    "env_http_headers": {
      "X-TN-API-Key": "TN_API_KEY",
      "X-TN-API-Secret": "TN_API_SECRET",
      "X-TN-SID": "TN_SID"
    }
  }

3) Ask me to fully quit Codex and relaunch from a terminal where
   credentials.env (and session.env if present) are sourced.
   Soft reload alone does not re-read process environment for env headers.

4) Verify in order:
   - reference_get_market_status
   - quotes_get with { "tickers": ["AAPL.US"] }
   - portfolio_get
   Report which step failed and why.
```

Done when those three calls succeed. You get ~**61 tools**: quotes, portfolio,
orders, news, alerts, watchlists, analytics, tariffs/plans, reports and more.

Same public endpoint for every client: `https://tradernet.com/mcp/tn`.

## Full Codex plugin (optional)

The one-message path wires the MCP channel. This repository also ships a
**Codex plugin** with MCP approval defaults and a safety skill.

| Component | Path | Purpose |
|-----------|------|---------|
| Plugin manifest | `.codex-plugin/plugin.json` | Codex plugin metadata + MCP/skill pointers |
| MCP config | `.mcp.json` | `TN` endpoint + `env_http_headers` + write/trade prompts |
| Skill | `skills/tradernet-mcp/SKILL.md` | workflows, SID refresh, read vs write/trade safety |

### Install plugin locally

```bash
git clone https://github.com/tradernet-api/tradernet-mcp-codex.git
# Install/enable as a local Codex plugin (path depends on your Codex setup)
```

1. Export credentials (`~/.config/tn-mcp/credentials.env`).
2. Install/enable the plugin in Codex.
3. Fully quit and relaunch Codex from a shell where env is sourced.
4. Verify the `TN` MCP server is connected, then smoke-check:
   `reference_get_market_status` → `quotes_get` `{ "tickers": ["AAPL.US"] }` →
   `portfolio_get`.

Validate before publishing or installing:

```bash
python3 ~/.codex/skills/.system/plugin-creator/scripts/validate_plugin.py /path/to/tradernet-mcp-codex
```

## Auth notes

| Channel | Headers | Typical tools |
|---------|---------|---------------|
| **HMAC** | `X-TN-API-Key` + `X-TN-API-Secret` | `quotes_get`, `portfolio_get`, orders, reports |
| **SID** | `X-TN-SID` (after `auth_by_login`) | `get_sid_info` and other session tools |

- `portfolio_get` works **only** via HMAC.
- Codex reads `env_http_headers` from the process environment at **start**.
  After changing env or SID: `source` the files, fully quit Codex, relaunch from
  that shell. Soft reload is not enough.
- Do **not** rely on Dock / Start Menu relaunch for picking up new env.
- Optional SID cache: `~/.config/tn-mcp/session.env` (shared across clients;
  see the skill).
- `auth_by_login` MCP args are snake_case (`remember_me: 1`). Tool args are
  **not** auto-expanded from env — never paste passwords into chat.
- Live orders may also need `orders_open_security_session` +
  `orders_confirm_security_session` before `orders_put`.

## Security

- Secrets live only in env / local files — never in the plugin, repo or chat.
- Plugin `.mcp.json` sets `approval_mode: prompt` for write/trade/auth tools
  (orders including security-session open/confirm, `tariff_select`,
  watchlist/alert changes, `reports_upload_file`, `switch_to_connected_user`,
  `auth_by_login`, `auth_by_sms`, `get_auth_sms`). The skill also asks before
  those tools.
- One-message MCP-only install may have **no** approval prompts until you merge
  the plugin tool policies — confirm ticker, side, qty and price yourself before
  any write/trade call.
- Quote/market reads are fine for smoke checks. Portfolio and reports can
  contain PII — treat responses carefully. `reports_upload_file` is a write,
  not a read-only tool.

## Related integrations

| Client | Repository | What you get |
|--------|------------|--------------|
| **Cursor** | [tradernet-mcp-cursor](https://github.com/tradernet-api/tradernet-mcp-cursor) | One-prompt MCP + full plugin (rules, commands, hook, skill) |
| **Claude Desktop** | [tradernet-mcp-claude](https://github.com/tradernet-api/tradernet-mcp-claude) | `mcp-remote` config + optional SID skill |
| **Codex** (this repo) | [tradernet-mcp-codex](https://github.com/tradernet-api/tradernet-mcp-codex) | Codex plugin with MCP config and safety skill |

Product overview: [mcp.tradernet.com](https://mcp.tradernet.com/).

The old GitHub slug `tradernet-api/tradernet-mcp` redirects to the Cursor repo.

## License

[MIT](LICENSE) © Tradernet
