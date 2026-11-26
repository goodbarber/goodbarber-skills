# Setup

The GoodBarber plugin bundles two things:

- the **GoodBarber MCP server** (`https://mcp.goodbarber.dev/v2/mcp`, MCP 2026-07-28 protocol over Streamable HTTP, OAuth 2.1), declared in `.mcp.json`;
- **44 skills** (eCommerce, CMS, Community, Membership) that orchestrate the MCP tools into complete workflows: `content_*` for content, `catalog_*`, `sales_*` and `shop_commit` for the shop, `members_*` for people and subscriptions, `stats_get` for analytics and `push_send` for push notifications.

## 1. Get your Public API key

1. Open your app's GoodBarber back office.
2. Go to the **Public API / MCP server** page.
3. Generate (or copy) your **Public API key**.

## 2. Authorize the MCP server

Nothing to configure by hand. On the first GoodBarber tool call, your client (Claude Code, Grok Build) opens the GoodBarber authorization page in your browser:

1. Paste your **Public API key**.
2. Validate.

The OAuth flow completes and the token is stored by the client. Do **not** open the server's `/authorize` address manually: the client generates the required parameters (`redirect_uri`, `client_id`, `state`, `code_challenge`) and a manual visit fails.

## 3. Check the connection

Ask Claude: *"What GoodBarber tools do you have?"* or run `/mcp` and confirm `goodbarber` is connected. In Grok Build, run `/mcps` (connection) and `/skills` (the 44 skills). Then try a skill, for example: *"Show me my best sellers this month"*.

## Several apps on the same account

When one connection covers several apps, every tool call names its app with an `app` argument: the assistant reads the apps of the connection (id and name) with `myapp_get_app` called without `app`, then passes the id (a call that leaves `app` out is refused with the list of the connection's apps).

To bind a server to one app, add it with that app's own address:

```bash
claude mcp add goodbarber-<app_id> --transport http https://mcp.goodbarber.dev/v2/<app_id>/mcp
```

Replace `<app_id>` in that address with the GoodBarber app ID shown in your back office. On one app's address, the tools take no `app` argument.

## Which skills apply to my app

Skills are grouped by product family and load all together; each one states the app type it targets.

| Family | Skills | For |
|--------|--------|-----|
| `shop-*` | 18 | eCommerce apps |
| `cms-*` | 11 | any app with content sections (articles, agenda, maps, galleries, videos, sounds) |
| `membership-*` | 10 | Membership apps |
| `community-*` | 5 | Community apps |

A GoodBarber app combines at most two product families, so skills for the other families simply have no matching tools and stay unused.

## Troubleshooting

- **401 / "authorization required" loops**: revoke the connection with `/mcp` and reconnect; paste a freshly generated Public API key.
- **A skill says a tool is missing**: the skill targets another product family than your app (see the table above).
- **A call is refused**: the answer reads `Refused (<code>): <message>` and names the argument to fix; the skills fix it and call again, never resending the same call unchanged.
- **A write answers `upstream_outcome_unknown` or `timeout`**: it may have been applied. The skills read the current state before writing again and never send that push again: check the push history in the back office.
- **Multiple apps**: make sure each per-app server was authorized for that app.
