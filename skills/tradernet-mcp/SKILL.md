---
name: tradernet-mcp
description: >-
  Use Tradernet MCP tools from Codex safely: quotes, news, portfolio reads,
  orders, reports, tariffs, watchlists, alerts, SID refresh, and explicit
  confirmation for real-account write or trade operations. Prefer connecting
  from https://github.com/tradernet-api/tradernet-mcp-codex when the user feeds
  that page.
---

# Tradernet MCP for Codex

Tradernet MCP gives Codex access to ~61 Tradernet API tools over Streamable
HTTP (`https://tradernet.com/mcp/tn`): quotes, portfolio, orders, news, alerts,
watchlists, analytics, tariffs/plans, reports, and SID session utilities.

Use this skill whenever the user asks for Tradernet market data, portfolio
reads, orders, reports, tariffs, watchlists, alerts, SID refresh, or MCP
connection troubleshooting — including when they feed the GitHub README / URL
and ask to connect Tradernet MCP.

## Human path (Three steps)

If the user only opened the GitHub page, they should: (1) log in to Tradernet,
(2) create an API key, (3) feed this repo URL to Codex. You then run the
connect checklist below. Do not ask them to hand-assemble bash unless they
prefer to do it themselves.

## Connect checklist (for the AI)

1. Do not print or request secrets in chat. Confirm
   `~/.config/tn-mcp/credentials.env` exists with `TN_API_KEY` and
   `TN_API_SECRET`. If missing — create **that exact path** with empty
   placeholders and **stop**; tell the user to fill values themselves.
2. Merge server `TN` into the active Codex MCP config under `mcpServers`
   without removing other servers. Use `env_http_headers` (env **names**, not
   secret values) as in this repo `.mcp.json`. Prefer also merging the
   write/trade `approval_mode: prompt` entries from `.mcp.json` when possible.
3. Ask the user to fully quit Codex and relaunch from a terminal where
   `credentials.env` (and `session.env` if present) are sourced. Soft reload
   and Dock / Start Menu relaunch are not enough.
4. Smoke-check in order: `reference_get_market_status` → `quotes_get` with
   `{ "tickers": ["AAPL.US"] }` → `portfolio_get`. Report which step failed.

## Safety defaults

- Treat every Tradernet MCP call as operating against a **real** Tradernet
  account with real money.
- Never print, store in the repo, or commit `TN_API_KEY`, `TN_API_SECRET`,
  `TN_LOGIN`, `TN_PASSWORD`, or `TN_SID`.
- Keep secrets in `~/.config/tn-mcp/credentials.env` and optional
  `~/.config/tn-mcp/session.env` (dir mode `700`, files mode `600`).
- Never solicit passwords or API secrets in chat.
- Before any write, trade, tariff, upload, alert, watchlist, security-session,
  auth, or account-switch action, confirm the exact tool name and material
  parameters with the user.
- If a tool name looks mutating / auth-related but is **not** on the known
  allowlist below, **ask** before running it — do not fail open.
- Safe **read** tools (quotes, news, market status, historical candles,
  portfolio reads, report **downloads**/URLs, tariff list) can run when the
  user asks for them. `reports_upload_file` is a **write**, not read-only.
- Portfolio and report payloads can contain PII — do not paste raw dumps into
  shared logs or tickets.

## Environment

The plugin MCP config maps HTTP headers from environment variable **names**
via `env_http_headers` (no secrets in `.mcp.json`):

```bash
export TN_API_KEY="your-api-key"
export TN_API_SECRET="your-api-secret"
# optional for SID login tools:
# export TN_LOGIN="user@example.com"
# export TN_PASSWORD="your-password"
```

`TN_SID` is optional. HMAC tools such as quotes, portfolio, order history, and
many reports work with `TN_API_KEY` and `TN_API_SECRET`.

| Channel | Headers | Typical tools |
|---------|---------|---------------|
| **HMAC** | `X-TN-API-Key` + `X-TN-API-Secret` | `quotes_get`, `portfolio_get`, orders, reports |
| **SID** | `X-TN-SID` (after `auth_by_login`) | `get_sid_info` and other session tools |

- `portfolio_get` works **only** via HMAC.
- Env headers are read when Codex **starts**. After changing env or SID:
  `source` the files, fully quit Codex, relaunch from that shell. Soft reload
  and Dock / Start Menu relaunch are not enough.
- Prefer SID cache at `~/.config/tn-mcp/session.env` (shared across clients).
  Do not store live SID under a project path that is easy to commit.
- Older Codex installs may still have `~/.codex/tn-mcp/session.env`. If found,
  migrate the `TN_SID` line into `~/.config/tn-mcp/session.env` (mode `600`)
  and stop writing the old path.

## SID refresh workflow

Use this when the user asks to refresh SID, when a SID tool returns
`401 Invalid credentials`, or when `get_sid_info` fails.

1. Confirm `TN_LOGIN` and `TN_PASSWORD` exist in
   `~/.config/tn-mcp/credentials.env` without printing their values. If
   missing, ask the user to edit that file themselves — never solicit a
   password in chat.
2. Call `auth_by_login` with snake_case args and `remember_me: 1`. MCP tool
   args are **not** auto-expanded from env. Read values from the user's
   environment in the shell without printing them, e.g.:

   ```bash
   # values stay in the shell; do not paste into chat
   : "${TN_LOGIN:?}" "${TN_PASSWORD:?}"
   ```

   Then invoke the tool with those values. Prefer a short confirmation that
   the user authorizes a login call.
3. Validate the returned SID with `get_sid_info`.
4. If the user approved local SID caching, store **only**:

   ```bash
   mkdir -p ~/.config/tn-mcp && chmod 700 ~/.config/tn-mcp
   umask 077
   printf 'export TN_SID="%s"\n' "<SID>" > ~/.config/tn-mcp/session.env
   chmod 600 ~/.config/tn-mcp/session.env
   ```

   Do not mirror SID into the project tree.
5. Ask the user to `source` credentials + session files, fully quit Codex, and
   relaunch from that shell so `X-TN-SID` is picked up. For the current thread,
   pass the SID explicitly to SID-based tools when needed.

## Data quirks

- Numbers often arrive as strings (`"p": "10.08600000"`). Cast before math.
- `quotes_get` — `tickers` is a **list**, even for one symbol:
  `{ "tickers": ["AAPL.US"] }`.
- `quotes_get_hloc` — ticker is a **string**; candle order is
  `[HIGH, LOW, OPEN, CLOSE]`.
- Prefer pagination / filters on large responses (`max_count`, date ranges,
  compact tariff scopes).

## Common read workflows

For a market snapshot:

- `reference_get_market_status` for connectivity / market status
- `quotes_get` for current quotes
- `quotes_get_hloc` for daily or intraday candles
- `quotes_get_news_list` for ticker news
- `reference_get_options` for the option chain
- `portfolio_get` for an HMAC portfolio snapshot

Smoke-check order: `reference_get_market_status` → `quotes_get` →
`portfolio_get`.

## Write and trade tools

The following tools require explicit user confirmation immediately before use
(plugin `.mcp.json` also prompts for them when installed):

- `orders_put`
- `orders_delete`
- `orders_set_stop_loss`
- `orders_open_security_session`
- `orders_confirm_security_session`
- `tariff_select`
- `alerts_add`
- `alerts_delete`
- `quotes_add_list`
- `quotes_add_list_ticker`
- `quotes_delete_list`
- `quotes_delete_list_ticker`
- `quotes_update_list`
- `quotes_make_list_selected`
- `reports_upload_file`
- `switch_to_connected_user`
- `auth_by_login`
- `auth_by_sms`
- `get_auth_sms`

Live orders may need `orders_open_security_session` +
`orders_confirm_security_session` before `orders_put`.

For linked-account selectors, verify the target with
`list_connected_users_assets` before any write or trade tool. Do not rely on a
typo-prone selector. Before placing an order, check the ticker with
`orders_check_allowed_ticker` and confirm price, quantity, and side with the
user.
