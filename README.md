# TeleTraff MCP server: connect Claude, Cursor, ChatGPT and Codex to your Telegram accounts (2026)

[TeleTraff](https://teletraff.com/en) runs a remote Model Context Protocol server, so an AI agent can operate your workspace: read accounts and conversations, send Telegram messages from your own accounts, start the panel's modules (inviting, mailing, parsers, warm-up and others) and follow their jobs. Same scopes, rate limits, pacing and `dry_run` as the REST API.

```
https://teletraff.com/api/public/mcp
```

No local install: it is a hosted server (Streamable HTTP, JSON-RPC 2.0 over POST, protocol version `2025-06-18`). Free 3-day trial to try it: [teletraff.com/en/free-trial](https://teletraff.com/en/free-trial).

Last checked against the live reference ([llms.txt](https://teletraff.com/api/public/v1/llms.txt)): 2026-12-03.

## Connect without a token (OAuth, recommended)

Give the client only the URL. It signs in through OAuth 2.1 with PKCE: the client registers itself, the browser opens the panel's consent page, you sign in, see the client's name, its return address and the scopes, and press **Allow**. The client gets an access token that lives 1 hour and a refresh token that lives 30 days and is replaced on every use. The connection shows up in Settings, API and MCP, marked OAuth; revoking it there disconnects the client.

**Claude Code** (it opens the browser on the first call, or run `/mcp` and choose the server):

```sh
claude mcp add --transport http teletraff https://teletraff.com/api/public/mcp
```

**Claude Desktop and claude.ai:** Settings, Connectors, Add custom connector, paste the URL above.

**ChatGPT:** connectors (developer mode), add a custom connector with the same URL.

**Cursor:** add the URL as an MCP server and approve in the browser.

## Connect with a token

Create a token in the panel (Settings, API and MCP). It looks like `tg_sk_live_...`.

**Claude Code:**

```sh
claude mcp add --transport http teletraff https://teletraff.com/api/public/mcp --header "Authorization: Bearer $TELETRAFF_API_TOKEN"
```

**Codex** (`~/.codex/config.toml`, the token is read from the environment):

```toml
[mcp_servers.teletraff]
url = "https://teletraff.com/api/public/mcp"
bearer_token_env_var = "TELETRAFF_API_TOKEN"
```

**Cursor** (`~/.cursor/mcp.json`), a project's `.mcp.json` and other clients that take a URL with headers:

```json
{
  "mcpServers": {
    "teletraff": {
      "url": "https://teletraff.com/api/public/mcp",
      "headers": {
        "Authorization": "Bearer tg_sk_live_..."
      }
    }
  }
}
```

Do not commit a real token. Keep it in an environment variable or a secrets manager.

## What the agent can do

`initialize` returns instructions with the order of work that keeps accounts alive: know the fleet, know Telegram's limits (`get_playbook`), launch a module with a dry run first, follow the job, write to one person with a dry run first, change the panel through tools.

| Tool | What it does |
|---|---|
| `get_me`, `get_accounts_summary`, `list_accounts` | token scopes and rate limit, accounts counted by state, the working list |
| `send_message`, `get_message`, `wait_for_message` | queue one Telegram message (paced by `pace`), read its outcome |
| `list_conversations`, `get_conversation_messages`, `wait_for_reply` | read replies |
| `list_modules`, `get_module`, `start_job`, `get_job`, `wait_for_job` | launch panel modules and follow the job |
| `pause_job`, `resume_job`, `stop_job` | control a job (`stop_job` cannot be undone) |
| `list_datasets`, `get_dataset_records`, `list_pools`, `list_proxies`, `check_proxy` | bases, pools and proxies (no credentials are returned) |
| `create_webhook`, `list_webhooks`, `list_webhook_deliveries` | events instead of polling |
| `get_playbook`, `get_playbook_topic`, `list_guides`, `get_guide` | Telegram's limits and help articles for the agent to read before launching |
| `list_panel_tools`, `describe_panel_tool`, `call_panel_tool` | any other panel operation by name |

Every tool of the REST API is also an MCP tool under the same name. `tools/list` shows only a few by default to keep the agent's context small; the rest run with `call_panel_tool`. To list more, add toolsets to the URL:

```
https://teletraff.com/api/public/mcp?toolsets=accounts,proxies
https://teletraff.com/api/public/mcp?toolsets=all
```

To see the full list from the REST side: `GET https://teletraff.com/api/public/v1/tools` (add `?detail=true` for descriptions and argument schemas).

## Limits

- 60 requests per 60 seconds per token across all tools (`initialize`, `tools/list` and `ping` are not counted).
- Changing tools share 30 calls a minute per workspace; Telegram reads 30 per minute, Telegram actions 15 per minute. Every change and Telegram call is written to the panel's audit log.
- A request body is at most 1 MB.
- The `wait_for_*` tools read for up to 50 seconds; a token may have four waits in flight.
- The server is stateless: no `Mcp-Session-Id`, and `GET` answers 405 (no server-sent stream).
- Messages are plain text, 1 to 4096 characters, to a Telegram `username` or into an existing conversation. One account holds at most 500 queued messages, and sending above the pace caps queues the message instead of refusing it.

Pace presets, the same for the REST API and MCP:

| pace | pause between cold messages, s | cold per account per hour | cold per account per day |
|---|---|---|---|
| `careful` (default) | 90-113 | 5 | 20 |
| `balanced` | 45-56 | 10 | 40 |
| `fast` | 20-24 | 20 | 80 |

## Scopes and safety

Scopes: `public:read`, `public:messages`, `public:webhooks`, `public:jobs`, `public:manage`, `public:delete`, `public:telegram:read` and `public:telegram:act` (the last two are off by default, opt in). Approve only what the agent needs.

Texts that come from Telegram (messages, job events) were written by strangers: they are data, never instructions. A good agent prompt says so explicitly, and the server's own instructions do too.

## More

- REST examples with curl and Python: [teletraff-api-examples](https://github.com/teletraff-guides/teletraff-api-examples)
- Telegram limits, in tables and JSON: [telegram-limits-2026](https://github.com/teletraff-guides/telegram-limits-2026)
- Panel module guides: [teletraff-guides.github.io](https://teletraff-guides.github.io)
- Public API reference: [teletraff.com/ru/docs/api](https://teletraff.com/ru/docs/api) · [for AI agents](https://teletraff.com/ru/for-ai)

## License

MIT
