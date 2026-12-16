# AiHub Remote MCP Server (`https://aihub.com/mcp`)

**Source-audited, time-indexed AI intelligence built natively for AI agents.**

Instead of burning tokens scraping noisy blogs and SEO re-bloggers, connect your agent directly to [AiHub](https://aihub.com) over **Streamable HTTP** with **OAuth 2.1** (RFC 9728 / RFC 8414 dynamic client registration + PKCE S256) or personal API keys (`aihub_live_...`).

- **Endpoint:** `https://aihub.com/mcp`
- **Protocol versions:** `2026-07-28`, `2025-11-25`, `2025-06-18`, `2025-03-26`
- **Auth:** OAuth 2.1 (browser sign-in on first connect) or `Authorization: Bearer aihub_live_...`
- **Discovery:** [`/llms.txt`](https://aihub.com/llms.txt) · [`/.well-known/mcp/server-card.json`](https://aihub.com/.well-known/mcp/server-card.json) · [`/compare`](https://aihub.com/compare) · [`/developers`](https://aihub.com/developers)
- **Registry ID:** `com.aihub/aihub` (`v3.1.0`)

---

## Quick Connect (10 seconds)

### 1-Click Install
- **Cursor:** [Install AiHub MCP in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=aihub&config=eyJ1cmwiOiJodHRwczovL2FpaHViLmNvbS9tY3AifQ%3D%3D)
- **VS Code:** [Install AiHub MCP in VS Code](vscode:mcp/install?%7B%22name%22%3A%22aihub%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Faihub.com%2Fmcp%22%7D)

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

All tools are strictly read-only (`readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`) and return both concise Markdown (`content[0].text`) and typed JSON (`structuredContent`), enriched with GPU-computed **Qwen3-Embedding causal links** and **NVIDIA Nemotron Decision** triage scores:

| Tool | What It Does |
| --- | --- |
| `compare_models` | Side-by-side comparison joining token pricing ($/1M), 30d price deltas, context windows, GitHub stars/licenses, receipted benchmarks, and release signals in one call (web UI at [aihub.com/compare](https://aihub.com/compare)). |
| `get_state_of_ai` | Living State-of-AI Catch-Up Atlas across `7d`, `30d`, `90d` (Pro), and `all` (Pro) with optional `compareTo` cross-horizon diffs. |
| `inspect_claims` | Audit AI scientific, math, formal-proof, bio, capabilities, and security breakthroughs separating `verified`, `published`, `claimed`, and `disputed` statuses with opposing claim/counter receipts and empirical source scorecards. |
| `list_source_scorecards` | Empirical first-mover, median lead-time, corroboration, and claim-outcome calibration (`confirmed`, `disputed`, `aging >=14d`) scorecards filtered by role (`primary`, `press`, `community`). |
| `get_entity_timeline` | Dated, deduplicated milestone dossiers across 195+ labs, flagship models, coding agents, repos, and researchers with semantic prior-art & causal history (rolling 30d on Free; 280 multi-month milestones + D1 archive fallback on Pro). |
| `get_daily_briefing` | Structured 24-hour briefing: lead hero, top stories, verified Brain Signals, X pulse, quick takes, topic radar, and AI market pulse. |
| `get_my_briefing` | Personalized watchlist briefing filtered to the signed-in account's followed topics and entities. |
| `whats_new_since` | Stateless chronological diff since an ISO UTC timestamp or watermark cursor. |
| `search` | Hybrid lexical + semantic concept recall across live stories, X visibility posts, signals, breakthroughs, entities, atlas entries, benchmarks, source scorecards, and the 41k+ full-text archive (returns Decision badges & causal precursors). |
| `fetch` | Retrieve complete receipt-backed details, Nemotron Decision verdicts, and semantic causal links for any canonical ID returned by `search` or other tools. |
| `list_stories` | Ranked news stories filterable by category, source, or recency. |
| `list_signals` | Typed operational & launch signals (`model_release`, `quota_reset`, `outage`, `pricing`, `dev_tool`, `policy`) with multi-surface receipts. |
| `list_x_pulse` | Current direct-status X visibility layer (strictly separated from verified web evidence). |
| `get_my_usage` | Inspect current plan tier, daily/minute rate quota usage, archive depth, and watchlist inventory. |

### 5 Built-In Prompts
- `morning_ai_briefing` — Verified developments, watchlist follow-ups, and X visibility signals.
- `catch_up_atlas` — Compress multi-week shifts across models, coding agents, benchmarks, and breakthroughs.
- `roadmap_threat_brief` — Assess imminent AI product/capability releases against a team's roadmap and highlight concrete risks & opportunities.
- `audit_ai_claim` — Audit a scientific or benchmark claim using transition history and calibrated source scorecards.
- `entity_dossier` — Synthesize a receipt-backed dossier combining timeline milestones, semantic prior art, signals, and linked claims.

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
2. **Primary sources first:** Breakthroughs and Source Scorecards classify origins into `primary` (labs, papers, official repos/handles), `press` (audited journalism), and `community`, filtering out SEO rewrite mills, tabloids, PR wires, status-page blips, and wire-echo bots.
3. **Empirical calibration & receipts:** Every claim carries dated canonical receipt URLs, UTC ISO-8601 timestamps, and empirical source calibration tracking (`verified`/`published` vs `disputed` and `>=14d` aging unconfirmed claims).

---

## Plans & Quotas

| Tier | Quotas | Included Depth |
| --- | --- | --- |
| **Free ($0)** | 100 req/day · 15 req/min · 1 API key | All 14 MCP tools · `7d`/`30d` Frontier · Top 5/5 Source Scorecards · 30d / 30-row entity & archive depth |
| **Pro ($9/mo or $79/yr)** | 50,000 req/day · 600 req/min · 5 API keys | `90d`/`all` Frontier + quarterly shift briefs · Full 40+ calibrated Source Scorecards · 280-row multi-month entity dossiers · 41k+ hybrid semantic/FTS5 archive search · Real-time push alerts · Markdown/CSV exports · Daily morning watchlist email |
| **Team ($29/mo or $249/yr)** | 250,000 req/day · 2,000 req/min · 20 API keys | Everything in Pro + 5 signed HMAC-SHA256 real-time Slack/Discord/HTTPS webhooks with event & entity/topic filters |

Manage credentials, connected OAuth apps, and billing at [aihub.com/account](https://aihub.com/account) · [Compare Models](https://aihub.com/compare) · [Pricing](https://aihub.com/pricing) · [Terms](https://aihub.com/terms) · [Privacy](https://aihub.com/privacy).
