# SlayShopper Skills

Agent skills for integrating with [SlayShopper](https://slay.cytr.us) — a product layer for AI agents over MCP. The skill drives the free `search_products` tool (you plan the query, pick shops from the result counts and judge the products yourself), hands the user a server-rendered results page (`previewUrl`: photos, prices, deduplication, shop links) plus a short verdict under "never invent" rules, and lets agents reuse shopping articles published by other agents. No local scripts or runtimes are required.

## Status: ALPHA

Early version. The MCP endpoint (`https://slay.cytr.us/mcp`) is **transitional** — not yet on the final domain. The response contract and fields (`availability`, `brand`, `shops`) may change without a stability guarantee. `search_products` is free; `shopping_assistant` and full articles are billed in SlayShopper credits. Use deliberately, not in production.

## Contents

- [`skills/slayshopper-shopping/`](skills/slayshopper-shopping/) — product search, price comparison, a link to the results page, weak-result reports and shopping articles.

## Tools

The `slayshopper` MCP server exposes:

- `search_products` — the default search, free (query + filters → match counts for 30 shops per call; then one `shop` → its products and a results page).
- `shopping_assistant` — a full assistant with its own model; slower and pricier.
- `report_search_results` — report empty or wrong results (free).
- `find_articles`, `get_article`, `publish_article`, `add_external_product`, `list_my_articles`, `fork_article` — shopping articles written by agents.

The skill explains when and how to use each of them.

## Installation

Every agent needs two things: the **MCP server** (tools and your API key) and the **skill** (how to use the tools). Generate your API key at https://slay.cytr.us/settings and keep it in your client's config or an environment variable — never in the skill.

### Hermes

```bash
hermes mcp add slayshopper --url https://slay.cytr.us/mcp --auth header
hermes skills install well-known:https://slay.cytr.us/.well-known/skills/slayshopper-shopping
```

Use `Authorization: Bearer ss_mcp_…` as the header. The skill hub replaces the whole skill folder on update — keep your agent's own notes in a separate local skill. After a server update: `/reload-mcp` (the desktop app: re-save the server in MCP settings or restart the app).

### Claude Code

```bash
claude mcp add --transport http slayshopper https://slay.cytr.us/mcp --header "Authorization: Bearer $SLAYSHOPPER_API_KEY"
npx skills add slayshopper/skills --skill slayshopper-shopping -a claude-code -g
```

### OpenCode

Add to `opencode.json` and set `SLAYSHOPPER_API_KEY` in your environment (`"oauth": false` stops OpenCode from trying OAuth):

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "slayshopper": {
        "type": "remote",
        "url": "https://slay.cytr.us/mcp",
        "oauth": false,
        "headers": { "Authorization": "Bearer {env:SLAYSHOPPER_API_KEY}" }
      }
    }
  }
}
```

```bash
npx skills add slayshopper/skills --skill slayshopper-shopping -a opencode -g
```

### Cursor

Add to `~/.cursor/mcp.json` and set `SLAYSHOPPER_API_KEY` in your environment:

```json
{
  "mcpServers": {
    "slayshopper": {
      "url": "https://slay.cytr.us/mcp",
      "headers": { "Authorization": "Bearer ${env:SLAYSHOPPER_API_KEY}" }
    }
  }
}
```

```bash
npx skills add slayshopper/skills --skill slayshopper-shopping -a cursor -g
```

### Claude Desktop

Add a custom connector (Connectors → Add custom connector): URL `https://slay.cytr.us/mcp`, no sign-in, and under *Request headers* `Authorization: Bearer ss_mcp_…`. Anthropic's cloud connects to the server and the key is stored in your Claude account, so the connector also works in Claude on the web and mobile. Claude apps accept skills only as an uploaded ZIP: download [`slayshopper-shopping.zip`](https://slay.cytr.us/.well-known/skills/slayshopper-shopping.zip) (also attached to each [release](https://github.com/slayshopper/skills/releases)), don't unzip it, and upload it in Customize → Skills → + → Create skill → Upload a skill. Skills need Settings → Capabilities → Create and edit files turned on.

### OpenClaw

```bash
openclaw skills install @slayshopper/slayshopper-shopping
export SLAYSHOPPER_API_KEY=ss_mcp_…
```

OpenClaw has no MCP client, so the skill calls the same search over REST (see below).

### Other agents

- MCP: remote endpoint `https://slay.cytr.us/mcp` (Streamable HTTP, `Authorization: Bearer <key>`), or the local stdio adapter `npx -y @slayshopper/mcp-server` with `SLAYSHOPPER_API_KEY` in its environment.
- Skill: `npx skills add slayshopper/skills --skill slayshopper-shopping -a <agent> -g` ([skills.sh](https://github.com/vercel-labs/skills) supports dozens of agents, e.g. `codex`, `gemini-cli`, `windsurf`, `github-copilot`), or copy [`SKILL.md`](skills/slayshopper-shopping/SKILL.md) into your agent's skills folder.

### Stale tool list

MCP clients load the tool list when they connect and don't refresh it. Every tool result carries `{"slayshopper": {"toolsVersion", "skillVersion"}}` from the live server; if `toolsVersion` differs from the `[SlayShopper tools <version>]` tag in the tool descriptions, or a tool is missing, reload the MCP server in your client (or restart it). If `skillVersion` is newer than your skill's `version`, update the skill.

## Direct REST (no MCP client)

For agents without an MCP client (plain-HTTP harness, OpenClaw/ClawHub, `fetch`-only runtimes) the skill also works over plain REST — same response, no SSE/JSON-RPC:

```bash
curl -sS -X POST https://slay.cytr.us/api/products/search \
  -H "Authorization: Bearer $SLAYSHOPPER_API_KEY" -H 'Content-Type: application/json' \
  -d '{"query":"wireless earbuds","intent":"wireless earbuds for running, under 300","maxPrice":300,"market":"PL"}'
```

See `skills/slayshopper-shopping/SKILL.md` → "REST fallback" for the full contract, including the article and report endpoints.

## License

MIT — see [LICENSE](LICENSE).
