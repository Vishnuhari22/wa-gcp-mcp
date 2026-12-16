# Wealth Advisory — Agent-as-MCP Platform (`wa-gcp-mcp`)

GCP-native **Agent-as-MCP** monorepo for the Wealth Advisory platform.  
All 6 remaining modules (`client_report`, `market_research`, `client_impact`, `portfolio_rebalance`, `client_monitor`, `morning_notes`) are engineered as **stateless Streamable HTTP FastMCP servers** mounted under scoped paths (`/mcp/<module>`) on a **single unified Cloud Run service**, following the `meeting-prep-mcp-2` reference architecture and 4-Pillar Overlap Prevention design.

> **AI Coding Assistants:** Project rules are maintained in `AGENT.md` (for Antigravity / general agents) and `.amazonq/rules/` (auto-loaded by Amazon Q Developer in VS Code).

---

## 1. Platform Architecture (Unified Cloud Run + Scoped `/mcp/<module>` Paths)

```text
React Frontend (gcp-wa-actual-FE)
        │
        ▼
┌──────────────────────────────────────────────────────────────┐
│  MCP HOST:  wa-gcp-backend (Thin FastAPI on Cloud Run)       │
│   ├── assist/router.py       (Stage 1: 1-2 modules ->        │
│   │                           Stage 2: scoped tool call)     │
│   ├── <module>/router.py     (Direct REST / SSE / WS routes) │
│   └── MCP CLIENT: call_mcp_tool(url, tool_name, args)        │
└─────────────────────────────┬────────────────────────────────┘
                              │ Streamable HTTP JSON-RPC 2.0
                              ▼
┌──────────────────────────────────────────────────────────────┐
│  UNIFIED MCP SERVICE:  wa-gcp-mcp (1 Cloud Run Service)      │
│   ├── /mcp/client_report       (8 cr_* tools)                │
│   ├── /mcp/market_research     (5 mr_* tools)                │
│   ├── /mcp/client_impact       (6 cia_* tools)               │
│   ├── /mcp/portfolio_rebalance (8 rebal_* tools)             │
│   ├── /mcp/client_monitor      (9 mon_* tools)               │
│   └── /mcp/morning_notes       (4 mn_* tools)                │
└──────────────────────────────────────────────────────────────┘
```

- **MCP Host (`wa-gcp-backend`):** Handles Firebase Auth, CORS, frontend REST/SSE/WS contracts, and Two-Stage Routing in `assist/router.py`.
- **MCP Client (`call_mcp_tool` in `wa-gcp-backend/mcp_client.py`):** Sends JSON-RPC 2.0 `tools/call` requests to `MCP_BASE_URL/mcp/<module>` (with optional per-module env-var overrides so any heavy module can be split to its own Cloud Run service later with zero code changes).
- **Scoped MCP Servers (`wa-gcp-mcp`):** Deployed together as **1 Cloud Run service** (`1×` cost & ops overhead), while each `<module>/server.py` also runs standalone for local testing.

---

## 2. Verified GCP Enterprise Environment

- **GCP Project:** `agentic-wealthadvisor`
- **Firestore (Native Mode):** `(default)` in `us-west1` (operational DB, step cache, progress tracking — **NO BigQuery** for operational reads/writes)
- **Vertex AI:** `VERTEX_LOCATION=global`, `VERTEX_MODEL_ID=gemini-3.5-flash-lite` (auth via GCP Enterprise ADC, `GOOGLE_GENAI_USE_VERTEXAI=TRUE`; do NOT use `gemini-2.5-flash` which returns `404` in this project)
- **GCS Bucket:** `wa-client-reports-agentic-wealthadvisor` (`us-west1`)
- **Prior 1:1 GCP Migration Reference Code:** Already migrated and verified in `wa-gcp-backend` branches `feat/gcp-migrate-client-report`, `feat/gcp-migrate-market-research`, and `feat/gcp-migrate-client-impact`.

---

## 3. Repository Structure

```text
wa-gcp-mcp/
├── .amazonq/rules/              # Auto-loaded project rules for Amazon Q Developer (VS Code)
│   ├── 01-gcp-stack-constraints.md
│   ├── 02-mcp-architecture.md
│   ├── 03-tool-naming-and-routing.md
│   └── 04-build-order-and-verification.md
├── README.md
├── AGENT.md                     # Complete engineering rules & build checklist for AI agents
├── .gitignore                   # Blocks .env & *credentials*.json (ALLOWS skills/*.json & data/*.json!)
├── .env.example
├── requirements.txt
├── app.py                       # Unified ASGI entrypoint mounting all /mcp/<module> paths + /health
├── Dockerfile                   # Single Cloud Run container (includes wkhtmltopdf)
├── common/                      # Shared across all 6 MCP servers
│   ├── adk_runner.py            # Vertex AI ADK LlmAgent factory + thread/loop-safe runner
│   ├── envelope.py              # Standard Agent Design Guide envelope builder
│   ├── firestore_cache.py       # Step-level Firestore cache (get_cached / put_cached / today)
│   ├── progress.py              # Firestore progress writer ({module}_progress/{task_id})
│   └── gcs_storage.py           # Shared GCS upload / download / signed URL helpers
├── client_report/               # Wave 1 — Phase 1 (/mcp/client_report, 8 cr_* tools)
├── market_research/             # Wave 1 — Phase 2 (/mcp/market_research, 5 mr_* tools)
├── client_impact/               # Wave 1 — Phase 3 (/mcp/client_impact, 6 cia_* tools)
├── portfolio_rebalance/         # Wave 2 — Phase 4 (/mcp/portfolio_rebalance, 8 rebal_* tools)
├── client_monitor/              # Wave 2 — Phase 5 (/mcp/client_monitor, 9 mon_* tools)
└── morning_notes/               # Wave 2 — Phase 6 (/mcp/morning_notes, 4 mn_* tools)
```

---

## 4. Standard Tool Envelope & Overlap Prevention Rules

Every `@mcp.tool()` follows the **4-Pillar Overlap Prevention Standard**:
1. **Prefixed Name:** `cr_*`, `mr_*`, `cia_*`, `rebal_*`, `mon_*`, `mn_*` (`mp_*` for Meeting Prep).
2. **Tightened Docstring:** Includes explicit `Use for:` and `Do NOT use for:` boundaries.
3. **Scoped Endpoint:** Exposed only under `/mcp/<module>`.
4. **Standard Envelope:** Accepts `task: str` (+ optional explicit IDs) and returns:

```json
{
  "status": "ok | partial | needs_input | needs_confirm | error",
  "data": { "reply": "<concise 1-line summary>", "result": {} },
  "question": "<present when status == needs_input>",
  "confidence": 0.95,
  "evidence": ["<tool/agent>", "<data-source>"]
}
```

---

## 5. Wave 1 Complete MCP Tool Catalog (19 Tools)

### Module 1: Client Report Generation (`client_report` — 8 Tools, `/mcp/client_report`)
| # | Tool Name | Role | Inputs | What It Does | Compute | Data / Storage |
|---|---|---|---|---|---|---|
| 1 | **`cr_generate_report`** | Parent (Full) | `task`, `client_id?`, `period?`, `benchmark?`, `file_gcs_uri?`, `task_id?` | Runs/reuses Steps 2–7, renders PDF via `wkhtmltopdf`, uploads to GCS, writes live progress to `client_report_progress/{task_id}`. | Orchestrates sub-tools | Firestore (`cr_*`), `yfinance`, Vertex AI, GCS |
| 2 | `cr_get_performance_summary` | Step 2 | `task`, `client_id?`, `period?`, `benchmark?` | Fetches prices via `yfinance` `PriceCache`, computes TWR, multi-period returns, alpha/beta, risk metrics, and 4–5 CFP executive highlights. | Python math + ADK LLM | Firestore (`cr_clients`, `cr_holdings`), `yfinance`, Vertex AI |
| 3 | `cr_get_allocation_overview` | Step 3 | `task`, `client_id?`, `period?` | Computes asset-class/sector weights, target drift, and allocation charts. | Pure Python | Firestore (`cr_holdings`), `PriceCache`, `matplotlib` |
| 4 | `cr_get_holdings_detail` | Step 4 | `task`, `client_id?`, `period?` | Builds formal security-level position table with shares, value, cost basis, weight, and QTD return. | Pure Python | Firestore (`cr_holdings`), `PriceCache` |
| 5 | `cr_get_market_commentary` | Step 5 | `task`, `client_id?`, `period?`, `benchmark?` | Fetches sector/index ETF returns via `yfinance` and drafts 3-paragraph Market Review, Portfolio Impact, and Outlook commentary. | `yfinance` + ADK LLM | `yfinance`, Vertex AI |
| 6 | `cr_get_activity_summary` | Step 6 | `task`, `client_id?`, `period?` | Summarizes period trades, contributions, withdrawals, dividends, fees, TLH, and realized G/L. | Pure Python | Firestore (`cr_transactions`) |
| 7 | `cr_get_planning_notes` | Step 7 | `task`, `client_id?`, `period?` | Projects goal/retirement trajectory, computes action items from drift, and writes CFP planning recommendations. | Python math + ADK LLM | Firestore, Vertex AI |
| 8 | `cr_render_report_pdf` | Step 8 | `client_id`, `period`, `sections_json` | Renders Jinja2 HTML (`base.html` + `main.css`), converts to PDF via `wkhtmltopdf`, uploads to GCS (`client_report/reports/`). | Pure Python | Jinja2, `wkhtmltopdf`, GCS |

### Module 2: Market Research (`market_research` — 5 Tools, `/mcp/market_research`)
| # | Tool Name | Role | Inputs | What It Does | Compute | Data / Storage |
|---|---|---|---|---|---|---|
| 1 | **`mr_run_market_research`** | Parent (Full) | `task`, `sector?`, `angle?`, `export_formats?`, `task_id?` | Checks Firestore cache (`mr_reports`), runs sector overview + comps in parallel, generates investment ideas, exports DOCX/PPTX to GCS, stores report. | Orchestrates sub-tools | Firestore (`mr_reports`), `yfinance`, Vertex AI, GCS |
| 2 | `mr_get_sector_overview` | Step 1 | `task`, `sector?`, `angle?` | Reads reference docs (`input-docs/` or GCS) and extracts schema-validated sector & competitive landscape facts (`sector_overview.json`, `competitive_analysis.json`). | ADK LLM (Tier-1 read-only) | Input docs / GCS, Vertex AI |
| 3 | `mr_get_comps_analysis` | Step 2 | `task`, `sector?`, `tickers?` | Pulls live trading multiples via `yfinance` for an 8–15 peer universe and produces normalized comps table (`comps_analysis.json`). | `yfinance` + ADK LLM | `yfinance`, Vertex AI |
| 4 | `mr_generate_investment_ideas` | Step 3 | `task`, `sector`, `angle`, `sector_facts_json?`, `comps_json?` | Synthesizes sector facts & comps into ranked actionable investment ideas (`idea_generation.json`). | ADK LLM | Firestore cache, Vertex AI |
| 5 | `mr_export_research_docs` | Step 4 | `report_id`, `formats?` | Formats stored `mr_reports` into `.docx` and/or `.pptx`, uploads to GCS (`market_research/reports/`), returns GCS keys & V4 signed URLs. | Pure Python (`docx`/`pptx`) | Firestore (`mr_reports`), GCS |

### Module 3: Client Impact Assessment (`client_impact` — 6 Tools, `/mcp/client_impact`)
| # | Tool Name | Role | Inputs | What It Does | Compute | Data / Storage |
|---|---|---|---|---|---|---|
| 1 | **`cia_assess_client_impact`** | Parent (Full) | `task`, `event_id?`, `event_payload?`, `task_id?` | Runs full CIA pipeline (or returns cached `cia_reports/{event_id}`): tags domains, screens clients, evaluates 3-scenario losses, assembles `CIAReport`, drafts urgent emails, stores to Firestore. | Orchestrates sub-tools | Firestore (`cia_*`), `yfinance`, Vertex AI |
| 2 | `cia_fetch_critical_events` | Discovery | `days?`, `region?`, `min_severity?` | Calls Perplexity (`sonar-pro`) for high-severity events, stores in `cia_critical_event_flagging`. | Perplexity API | Perplexity, Firestore |
| 3 | `cia_analyze_event_domains` | Step 1 | `task`, `event_id?`, `event_payload?` | Tags affected economic domains, direction (`positive`/`negative`), severity, confidence (`domain_tagger.json`). | ADK LLM | Firestore (`cia_market_events`), Vertex AI |
| 4 | `cia_screen_impacted_clients` | Step 2 | `affected_domains_json` | Reads `cia_client_master`, `cia_holdings`, `cia_fund_master` and ranks clients by major-sector overlap (`portfolio_reader.json`, `exposure_calculator.json`). | Firestore + ADK LLM | Firestore, Vertex AI |
| 5 | `cia_evaluate_client_impact` | Step 3 | `event_json`, `client_ids`, `affected_domains_json` | Fetches ETF/VIX/DXY/SPY/stock moves via `yfinance`; computes mild/moderate/severe losses, P1–P6 flags, IPS severity, and narratives in parallel. | Python math + `yfinance` + ADK LLM | Firestore, `yfinance`, Vertex AI |
| 6 | `cia_draft_client_emails` | Step 5 | `event_id` (or `report_json`) | Composes personalized advisor email drafts (`email_composer.json`) for `HIGH`/`CRITICAL` clients (no SES). | ADK LLM | Firestore (`cia_reports`), Vertex AI |

---

## 6. Wave 2 Overview (Next After Wave 1)

- **Phase 4 — `portfolio_rebalance` (`/mcp/portfolio_rebalance`):** Parent `rebal_run_rebalancing` + 7 sub-tools (`rebal_analyze_portfolio_drift`, `rebal_check_ips_compliance`, `rebal_run_risk_analysis`, `rebal_analyze_sentiment`, `rebal_screen_fund_universe`, `rebal_generate_trade_proposals`, `rebal_simulate_post_trade`) + `needs_confirm` status.
- **Phase 5 — `client_monitor` (`/mcp/client_monitor`):** Parent `mon_run_client_monitor` + 8 sub-tools (`mon_check_behavioural_risk`, `mon_check_cash_drag`, `mon_check_goal_proximity`, `mon_check_interaction_silence`, `mon_check_kyc_gap`, `mon_check_credit_score`, `mon_check_sentiment_trend`, `mon_prioritize_client_actions`).
- **Phase 6 — `morning_notes` (`/mcp/morning_notes`):** Parent `mn_generate_morning_notes` + 3 sub-tools (`mn_fetch_market_movers`, `mn_summarize_sector_news`, `mn_generate_daily_briefing`) triggerable on-demand or via Cloud Scheduler.
