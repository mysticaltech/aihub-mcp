# AiHub Remote MCP Server (`https://aihub.com/mcp`)

**Source-audited, time-indexed AI intelligence built natively for AI agents.**

Instead of burning tokens scraping noisy blogs and SEO re-bloggers, connect your agent directly to [AiHub](https://aihub.com) over **Streamable HTTP** with **OAuth 2.1** (RFC 9728 / RFC 8414 dynamic client registration + PKCE S256) or personal API keys (`aihub_live_...`).

- **Endpoint:** `https://aihub.com/mcp`
- **Protocol versions:** `2026-07-28`, `2025-11-25`, `2025-06-18`, `2025-03-26`
- **Auth:** OAuth 2.1 (browser sign-in on first connect) or `Authorization: Bearer aihub_live_...`
- **Discovery:** [`/llms.txt`](https://aihub.com/llms.txt) · [`/.well-known/mcp/server-card.json`](https://aihub.com/.well-known/mcp/server-card.json) · [`/developers`](https://aihub.com/developers)
- **Registry ID:** `com.aihub/aihub`

---

## Quick Connect (10 seconds)

### Claude Code
```bash
claude mcp add --transport http aihub https://aihub.com/mcp
```

### Cursor / VS Code (`mcp.json`)
```json
{
  "mcpServers": {
    "aihub": {
      "url": "https://aihub.com/mcp"
    }
  }
}
```

### OpenAI Codex CLI
```bash
codex mcp add aihub --url https://aihub.com/mcp
```

### Claude.ai / ChatGPT Connectors
Add `https://aihub.com/mcp` under **Settings → Connectors**. OAuth 2.1 discovery (`/.well-known/oauth-protected-resource/mcp`) triggers automatically on connect.

### API Key (`curl` / headless scripts)
Create a Free account at [aihub.com/account](https://aihub.com/account) (100 calls/day, 15 req/min, 1 API key included) and mint an `aihub_live_...` key:
```bash
curl -sS https://aihub.com/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'Authorization: Bearer aihub_live_YOUR_KEY' \
  --data '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"compare_models","arguments":{"category":"models_coding","limit":5}}}'
```

---

## 14 Read-Only Tools

All tools are strictly read-only (`readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`) and return both concise Markdown (`content[0].text`) and typed JSON (`structuredContent`):

| Tool | What It Does |
| --- | --- |
| `compare_models` | Side-by-side comparison joining token pricing ($/1M), context windows, GitHub stars/licenses, receipted benchmarks, and release signals in one call. |
| `get_state_of_ai` | Living State-of-AI Catch-Up Atlas across `7d`, `30d`, `90d` (Pro), and `all` (Pro) with optional `compareTo` cross-horizon diffs. |
| `inspect_claims` | Audit AI scientific, math, formal-proof, bio, and security breakthroughs separating `verified`, `published`, `claimed`, and `disputed` statuses with opposing claim/counter receipts and empirical source scorecards. |
| `list_source_scorecards` | Empirical first-mover, median lead-time, and corroboration scorecards filtered by role (`primary`, `press`, `community`). |
| `get_entity_timeline` | Dated, deduplicated milestone dossiers across 140+ labs, models, coding agents, repos, and researchers (rolling 30d on Free; 280 multi-month milestones + D1 archive fallback on Pro). |
| `get_daily_briefing` | Structured 24-hour briefing: lead hero, top stories, verified Brain Signals, X pulse, quick takes, topic radar, and AI market pulse. |
| `get_my_briefing` | Personalized watchlist briefing filtered to the signed-in account's followed topics and entities. |
| `whats_new_since` | Stateless chronological diff since an ISO UTC timestamp or watermark cursor. |
| `search` | Search live stories, X visibility posts, signals, breakthroughs, entities, atlas entries, benchmarks, source scorecards, and the 41k+ full-text archive. |
| `fetch` | Retrieve complete receipt-backed details for any canonical ID returned by `search` or other tools. |
| `list_stories` | Ranked news stories filterable by category, source, or recency. |
| `list_signals` | Typed operational & launch signals (`model_release`, `quota_reset`, `outage`, `pricing`, `dev_tool`, `policy`) with multi-surface receipts. |
| `list_x_pulse` | Current direct-status X visibility layer (strictly separated from verified web evidence). |
| `get_my_usage` | Inspect current plan tier, daily/minute rate quota usage, archive depth, and watchlist inventory. |

### 4 Built-In Prompts
- `morning_ai_briefing` — Verified developments, watchlist follow-ups, and X visibility signals.
- `catch_up_atlas` — Compress multi-week shifts across models, coding agents, benchmarks, and breakthroughs.
- `audit_ai_claim` — Audit a scientific or benchmark claim using transition history and source scorecards.
- `entity_dossier` — Synthesize a receipt-backed dossier combining timeline milestones, signals, and linked claims.

### 6 Live Resources
- `aihub://methodology/source-scoring`
- `aihub://taxonomy/reference`
- `aihub://topics/radar`
- `aihub://briefing/latest`
- `aihub://frontier/30d`
- `aihub://signals/latest`

---

## Epistemic Guarantees

1. **Visibility is not truth:** Social/X posts are strictly framed as visibility signals and never mixed into verified web evidence or peer-reviewed breakthrough rows.
2. **Primary sources first:** Breakthroughs and Source Scorecards classify origins into `primary` (labs, papers, official repos/handles), `press` (audited journalism), and `community`, filtering out SEO rewrite mills, tabloids, PR wires, and wire-echo bots.
3. **Every claim carries a dated receipt:** Direct canonical URLs and UTC ISO-8601 timestamps on every row — zero request-path model hallucination.

---

## Plans & Quotas

| Tier | Quotas | Included Depth |
| --- | --- | --- |
| **Free ($0)** | 100 req/day · 15 req/min · 1 API key | All 14 MCP tools · `7d`/`30d` Frontier · Top 5/5 Source Scorecards · 30d / 30-row entity & archive depth |
| **Pro ($9/mo or $79/yr)** | 50,000 req/day · 600 req/min · 5 API keys | `90d`/`all` Frontier + quarterly shift briefs · Full 40+ Source Scorecards · 280-row multi-month entity dossiers · 41k+ FTS5 full-archive search · Markdown/CSV exports · Daily morning watchlist email |
| **Team ($29/mo or $249/yr)** | 250,000 req/day · 2,000 req/min · 20 API keys | Everything in Pro + 5 signed HMAC-SHA256 real-time webhooks |

Manage credentials, connected OAuth apps, and billing at [aihub.com/account](https://aihub.com/account) · [Pricing](https://aihub.com/pricing) · [Terms](https://aihub.com/terms) · [Privacy](https://aihub.com/privacy).
