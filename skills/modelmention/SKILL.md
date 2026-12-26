---
name: modelmention
description: Check AI crawler access, grade pages for GEO readiness, audit JSON-LD schema, generate /llms.txt, and run live ChatGPT/Gemini/Perplexity brand visibility & citation-gap audits with ModelMention.
---

# ModelMention MCP

ModelMention (https://modelmention.io) measures whether ChatGPT, Gemini, and Perplexity recommend your brand over competitors, and surfaces the exact third-party pages, directories, and threads driving those recommendations.

## Connect

- **MCP endpoint:** `https://modelmention.io/mcp` (Streamable HTTP, stateless JSON-RPC 2.0)
- **Claude Code:**

  ```bash
  claude mcp add --transport http modelmention https://modelmention.io/mcp \
    --header "Authorization: Bearer YOUR_API_KEY"
  ```

- **Cursor / VS Code (`mcp.json`):**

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

- Leave out the `Authorization` header to use all 4 free diagnostic tools with no account.

## Auth

- **Free tools (no key required):** `check_ai_crawlers`, `grade_geo_page`, `check_ai_schema`, `generate_llms_txt` (30 calls/day per IP), plus `run_visibility_audit` (3 free audits/day per IP) and `get_audit_report`.
- **Account tools:** Create an API key at https://modelmention.io/dashboard/settings#mcp-api and pass it as `Authorization: Bearer mm_live_...` to unlock full cited URLs, higher audit limits, and `list_projects` / `get_project_visibility`.

## Tools

| Tool | Use | Auth |
|---|---|---|
| `check_ai_crawlers` | Check `robots.txt` access for GPTBot, OAI-SearchBot, ChatGPT-User, ClaudeBot, PerplexityBot, and Google-Extended, plus `/llms.txt` and JSON-LD presence. | Free |
| `grade_geo_page` | Grade any URL 0–100 on GEO retrieval readiness (headings, lists/tables, canonical, meta description, schema, depth, indexability) with actionable fixes. | Free |
| `check_ai_schema` | Inspect JSON-LD structured data for AI entity signals (`Organization`, `SoftwareApplication`, `Product`, `FAQPage`, `sameAs`) and syntax errors. | Free |
| `generate_llms_txt` | Crawl a site and `/sitemap.xml` to generate a ready-to-save `/llms.txt` file. | Free |
| `run_visibility_audit` | Start a live multi-model AI visibility audit (ChatGPT, Gemini, Perplexity) for a brand vs competitors. Returns `audit_uuid`. | Free (3/day) |
| `get_audit_report` | Poll or fetch a completed audit's visibility %, competitor scores, and top cited third-party domains (plus full cited URLs with an API key). | Free |
| `list_projects` | List your tracked ModelMention projects and brands. | API key |
| `get_project_visibility` | Fetch visibility %, share of voice, sentiment, top cited domains, and recommendations for a tracked project. | API key |
