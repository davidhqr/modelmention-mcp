# ModelMention MCP & Agent Skill

Official Model Context Protocol (MCP) server and Agent Skill for [ModelMention](https://modelmention.io) — AI search visibility (GEO) diagnostics, crawler/schema/`llms.txt` checks, live multi-model brand audits (ChatGPT, Gemini, Perplexity), and third-party citation gap analytics.

## Hosted MCP Endpoint

- **URL:** `https://modelmention.io/mcp` (Streamable HTTP, JSON-RPC 2.0)
- **Free tools (no API key required):** `check_ai_crawlers`, `grade_geo_page`, `check_ai_schema`, `generate_llms_txt`
- **Account tools (`Authorization: Bearer mm_live_...`):** `run_visibility_audit`, `get_audit_report`, `list_projects`, `get_project_visibility`
- **Get an API key:** https://modelmention.io/dashboard/settings#mcp-api

## Install

### Claude Code
```bash
claude mcp add --transport http modelmention https://modelmention.io/mcp \
  --header "Authorization: Bearer YOUR_API_KEY"
```
*(Omit `--header` to use the 4 free diagnostic tools with no account.)*

### Cursor / VS Code (`mcp.json`)
```json
{
  "mcpServers": {
    "modelmention": {
      "url": "https://modelmention.io/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY"
      }
    }
  }
}
```

### Agent Skill (`skills.sh`)
```bash
npx skills add davidhqr/modelmention-mcp
```
