# Hypr Markets MCP server

[![Hypr Markets MCP connector](https://glama.ai/mcp/connectors/markets.hypr.app/operator/badges/score.svg)](https://glama.ai/mcp/connectors/markets.hypr.app/operator)

Create and run a white-label [Hyperliquid](https://hyperliquid.xyz) trading terminal from an AI agent.

[Hypr Markets](https://app.hypr.markets) is a white-label terminal suite on Hyperliquid. With this MCP server an agent can
create a terminal, set its brand, markets and builder fee, upload a logo and show a live preview. A person stays in charge of
every step that involves identity, money or a legal commitment: claiming the terminal, signing the operator agreement and
approving it going live.

This is a hosted remote server. There is nothing to install.

| | |
|---|---|
| Server URL (sign in with OAuth) | `https://app.hypr.markets/api/mcp/oauth` |
| Server URL (API key header) | `https://app.hypr.markets/api/mcp` |
| Transport | Streamable HTTP |
| Registry name | `markets.hypr.app/operator` |
| Agent guide | <https://app.hypr.markets/api/agent/skill.md> |
| REST API (OpenAPI 3.1) | <https://app.hypr.markets/api/v1/openapi.json> |

## Connect

**Claude (claude.ai, Claude Desktop):** Settings → Connectors → Add custom connector → paste
`https://app.hypr.markets/api/mcp/oauth`, then sign in.

**Claude Code:**

```sh
claude mcp add --transport http hypr-markets https://app.hypr.markets/api/mcp/oauth
```

**Cursor:** install the plugin in this repository (it adds the server and six skills), or add to `~/.cursor/mcp.json`:

```json
{ "mcpServers": { "hypr-markets": { "url": "https://app.hypr.markets/api/mcp/oauth" } } }
```

**ChatGPT (developer mode), Gemini, Grok or any other MCP client:** add `https://app.hypr.markets/api/mcp/oauth` as a remote
MCP server and sign in. Clients that cannot do OAuth can use `https://app.hypr.markets/api/mcp`: `describe_options` and
`create_broker` work without a key, and every other tool takes the agent key that `create_broker` returns, either as an
`Authorization: Bearer <key>` header or as the `apiKey` argument.

## Tools

| Tool | What it does | Read-only |
|---|---|---|
| `describe_options` | Start here: everything that can be configured, and what each plan allows | yes |
| `create_broker` | Create a new, unclaimed terminal; returns an agent key and a claim link for the person | no |
| `get_status` | Claimed or not, live or draft, plan, validation, pending approvals | yes |
| `get_config` | Draft and published configuration | yes |
| `update_config` | Change one section of the draft (brand, markets, fees, compliance, site, trading, growth, engage) | no |
| `validate` | Dry run of the publish checks | yes |
| `upload_asset` | Logo, favicon or social image | no |
| `preview` | Short-lived URL showing the draft on the terminal | yes |
| `check_builder_wallet` | Checks the wallet that receives builder fees | yes |
| `connect_domain` | Add a custom domain and get the DNS records | no |
| `request_publish` | Ask the person to approve going live; returns an approval link | no |
| `get_approval` | Status of approval requests | yes |
| `get_activity` | Audit log: what changed and who changed it | yes |

Resources: `hypr://docs/skill`, `hypr://docs/fees`, `hypr://docs/launch-checklist`, `hypr://docs/config-schema`.

## What the agent cannot do

By design, an agent cannot publish a terminal, take ownership, change billing, claim builder fees, create API keys or
delete anything. Publishing always goes through an approval link that the person opens, reviews and signs. The server
never asks for private keys.

## Cursor plugin

This repository is also a Cursor plugin (`.cursor-plugin/plugin.json`, `mcp.json`, `skills/`). Skills:

- `launch-terminal`: create and customize a terminal end to end
- `brand-and-preview`: brand name, colours, logo and preview
- `builder-fees`: set and explain the builder fee and wallet
- `go-live-approval`: final checks, claim and publish approval
- `custom-domain`: connect your own domain
- `status-and-activity`: state of a terminal and its audit log

## Support

Questions and issues: open an issue in this repository, or use <https://app.hypr.markets>.

Trading perpetual futures carries a high risk of loss. Hypr Markets is non-custodial software.
