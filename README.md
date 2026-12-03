# Stook MCP connectors

Stook makes your business AI augmented, not AI replaceable. It is a growth tool for existing businesses: search, AI answers, social media and leads in one place. It reads Google Analytics 4 and Search Console, checks whether AI answers cite your site, writes and publishes search pages, posts to X, LinkedIn and YouTube, and sends outreach from your own Gmail, inside daily limits, listing everything it did.

Site: https://stook.munodha.com · Setup guide: https://stook.munodha.com/connect/ · Privacy: https://stook.munodha.com/privacy/

This repository describes the two hosted Stook MCP servers. Both are remote servers (Streamable HTTP), so there is nothing to install.

## 1. Public connector, no sign in

URL: `https://stook.munodha.com/mcp`

| Tool | What it does |
|---|---|
| `audit_page` | Checks one public page for search and AI answer readiness and returns a score out of 100 with the failing checks and their fixes |
| `check_ai_visibility` | Asks Perplexity up to 3 questions and reports whether a domain is cited in each answer |
| `build_pillar_map` | Builds a free search plan for any site: 3 to 5 pillars, the question clusters under each, and the pages the site is missing |
| `start_free` | The link to start Stook free, and a personal URL with higher free daily limits |

Free daily limits apply and reset at midnight India time.

## 2. Signed in connector for your own Stook account

URL: `https://app.stook.munodha.com/mcp`

Sign in uses OAuth 2.1 (dynamic client registration, PKCE S256) with the same Google account you use for Stook, followed by a Stook consent page.

| Tool | What it does |
|---|---|
| `list_products` | Products in your account |
| `get_numbers` | Sessions, search clicks and impressions, top queries, pages seen but not clicked, outreach and leads |
| `get_today` | What Stook did and what needs you |
| `list_drafts`, `decide_draft` | Posts, emails, pages, replies and videos, and approve or skip when approval is switched on |
| `next_search_page`, `draft_page` | The next page your search map asks for, written and scored |
| `research_leads`, `find_local_businesses` | Contacts with a published email, and local businesses through CarryLeads |
| `check_ai_answer` | One buyer question in Perplexity, cited or not |
| `make_video` | A short vertical video made from your live site |
| `write_launch_plan` | A launch plan for a new product idea |
| `get_settings`, `update_settings` | Every automation switch and job time |
| `build_pillar_map` | The free pillar map, as above |

A REST API with API keys (from Stook Settings) covers the same tools: `https://app.stook.munodha.com/api/v1/openapi.json`.

## Add it to your AI app

- **Claude (claude.ai and Claude Desktop):** Settings, Connectors, Add custom connector, then paste one of the URLs above.
- **ChatGPT:** Settings, Connectors, add a custom connector with the URL (developer mode where required).
- **Claude Code:** `claude mcp add --transport http stook https://app.stook.munodha.com/mcp`
- **Codex:** add to `~/.codex/config.toml`:

  ```toml
  [mcp_servers.stook]
  url = "https://app.stook.munodha.com/mcp"
  ```

- **Cursor:** add to `.cursor/mcp.json`:

  ```json
  { "mcpServers": { "stook": { "url": "https://app.stook.munodha.com/mcp" } } }
  ```

Both servers are listed in the official MCP Registry as `com.munodha.stook/stook` and `com.munodha.stook/stook-public`. The files `server.json` and `server-public.json` here are those entries.

## Contact

support@munodha.com. Stook is made by Munodha.
