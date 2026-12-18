# Vaneform MCP: setup examples

Vaneform runs a hosted MCP server at `https://vaneform.com/mcp` (Streamable HTTP). The open-source local proxy, CLI and agent skill live in [vaneform/vaneform-mcp](https://github.com/vaneform/vaneform-mcp) (MIT). That repo is the source of truth for install details.

Discovery (`initialize`, `tools/list`) is open. **Tool calls need a Vaneform API key** (free accounts work; see [api.md](api.md) for credits).

## Tools

`lookup_domain`, `compare_bulk` and `compare_tld` share the same traffic and registry checks. Free and Pro read cached data first. When requested, missing monthly visits and missing or expired registration records are checked independently. For `partial` results, check `scale.visits` directly. Leave absent traffic blank.

A standard lookup with usable data costs 1 Research Credit. An overall `missing` or `error` result costs 0. Repeats for the same account, host and charge kind within 24 hours cost 0. A usable Pro `include=search` footprint costs 200 credits total. See `tools/list` for tool arguments.

| Tool | What it does | Cost |
|---|---|---|
| `lookup_domain` | Domain snapshot: visits, registry, site profile, link-rank popularity | 1 credit per new usable domain |
| `compare_bulk` | Side-by-side visits and registry for several domains | 1 credit per new domain with data |
| `compare_tld` | One name across suffixes (default `com,ai,io`) | 1 credit per new domain with data |
| `get_account` | Plan and remaining credits | free |
| `lookup_keyword` | US keyword brief: volume, difficulty, CPC, Google occupancy (Pro) | 60 credits per successful cache miss |
| `research_site` | Early-access site overview, Google and Meta ads, AdSense related sites, outbound links, website opportunities, DR changes | 0 credits |
| `save_research`, `get_research_workspace`, `monitor_research`, `manage_research` | Save queries with folders and private notes, and watch ads or publisher connections daily or weekly | 0 credits |

Repeating a domain lookup within 24 hours is free.

## Claude Code

```bash
claude mcp add --transport http --scope user vaneform https://vaneform.com/mcp \
  --header "Authorization: Bearer vf_live_…"
```

## Cursor (`~/.cursor/mcp.json` or `.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "vaneform": {
      "url": "https://vaneform.com/mcp",
      "headers": { "Authorization": "Bearer vf_live_…" }
    }
  }
}
```

## Claude Desktop (local stdio proxy)

```json
{
  "mcpServers": {
    "vaneform": {
      "command": "npx",
      "args": ["-y", "github:vaneform/vaneform-mcp"],
      "env": { "VANEFORM_API_KEY": "vf_live_…" }
    }
  }
}
```

## Codex

```bash
export VANEFORM_API_KEY=vf_live_…
codex mcp add vaneform --url https://vaneform.com/mcp --bearer-token-env-var VANEFORM_API_KEY
```

## Check discovery without a key

```bash
curl -sS https://vaneform.com/mcp \
  -H "Content-Type: application/json" -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

Example prompts once connected: "How much traffic does notion.so get?", "Compare figma.com and canva.com", "Is vaneform available as .ai and .io?"
