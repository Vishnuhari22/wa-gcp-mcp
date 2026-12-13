# Wealth Advisory — Agent-as-MCP Platform (`wa-gcp-mcp`)

GCP-native **Agent-as-MCP** monorepo for the Wealth Advisory platform.  
Each of the 6 remaining modules (`client_report`, `market_research`, `client_impact`, `portfolio_rebalance`, `client_monitor`, `morning_notes`) is engineered as a **stateless Streamable HTTP FastMCP server** (`/mcp`) following the `meeting-prep-mcp-2` reference architecture.

---

## 1. Platform Architecture (Host / Client / 7 MCP Servers)

```text
React Frontend (gcp-wa-actual-FE)
        │
        ▼
┌──────────────────────────────────────────────────────────┐
│  MCP HOST:  wa-gcp-backend (Thin FastAPI on Cloud Run)   │
│   ├── assist/router.py          (intent -> 1 module)     │
│   ├── <module>/router.py        (REST / SSE / WS routes) │
│   └── MCP CLIENT: _call_mcp_tool(url, tool_name, args)   │
└─────────────────────────────┬────────────────────────────┘
                              │ Streamable HTTP POST /mcp (JSON-RPC 2.0)
     ┌────────────────────────┼────────────────────────┐
     ▼                        ▼                        ▼
client_report MCP      market_research MCP      client_impact MCP  (+ 4 more)
  (Port 8006)              (Port 8007)             (Port 8008)
```

- **MCP Host (`wa-gcp-backend`):** Handles Firebase Auth, CORS, frontend REST/SSE/WS contracts, and `assist` intent routing.
- **MCP Client (`_call_mcp_tool` in `wa-gcp-backend`):** Sends JSON-RPC 2.0 `tools/call` requests to the target module's `/mcp` URL (`MCP_CLIENT_REPORT_URL`, `MCP_MARKET_RESEARCH_URL`, `MCP_CLIENT_IMPACT_URL`, with `MCP_SERVER_URL` fallback).
- **MCP Servers (1 per module in `wa-gcp-mcp`):** Each module has its own `server.py` + `Dockerfile` (per-module Cloud Run services prevent container bloat, dependency conflicts like `cryptography`/`pyopenssl`, and IAM over-privilege).

---

## 2. Verified GCP Enterprise Environment

- **GCP Project:** `agentic-wealthadvisor`
- **Firestore (Native Mode):** `(default)` in `us-west1` (operational DB, step cache, progress tracking — **NO BigQuery** for operational reads/writes)
- **Vertex AI:** `VERTEX_LOCATION=global`, `VERTEX_MODEL_ID=gemini-3.5-flash-lite` (auth via GCP Enterprise ADC, `GOOGLE_GENAI_USE_VERTEXAI=TRUE`; do NOT use `gemini-2.5-flash` which returns `404` in this project)
- **GCS Bucket:** `wa-client-reports-agentic-wealthadvisor` (`us-west1`)
- **Prior 1:1 GCP Migration Reference Code:** Already migrated and verified in `wa-gcp-backend` branches `feat/gcp-migrate-client-report`, `feat/gcp-migrate-market-research` (if pushed), and `feat/gcp-migrate-client-impact`.

---

## 3. Repository Structure

```text
wa-gcp-mcp/
├── README.md
├── AGENT.md                     # Strict engineering rules & build checklist for AI agents
├── .gitignore                   # Blocks .env & *credentials*.json (ALLOWS skills/*.json & data/*.json!)
├── .env.example
├── requirements.txt
├── common/                      # Shared across all 6 MCP servers
│   ├── adk_runner.py            # Vertex AI ADK LlmAgent factory + thread/loop-safe runner
│   ├── envelope.py              # Standard Agent Design Guide envelope builder
│   ├── firestore_cache.py       # Step-level Firestore cache (get_cached / put_cached / today)
│   ├── progress.py              # Firestore progress writer ({module}_progress/{task_id})
│   └── gcs_storage.py           # Shared GCS upload / download / signed URL helpers
├── client_report/               # Wave 1 — Phase 1 (Port 8006, Dockerfile w/ wkhtmltopdf)
├── market_research/             # Wave 1 — Phase 2 (Port 8007)
├── client_impact/               # Wave 1 — Phase 3 (Port 8008)
├── portfolio_rebalance/         # Wave 2 — Phase 4 (Port 8009)
├── client_monitor/              # Wave 2 — Phase 5 (Port 8010)
└── morning_notes/               # Wave 2 — Phase 6 (Port 8011)
```

---

## 4. Standard Tool Envelope (All Modules)

Every `@mcp.tool()` accepts `task: str` (+ optional explicit IDs like `client_id`, `event_id`, `task_id`) and returns:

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

### Module 1: Client Report Generation (`client_report` — 8 Tools, Port `8006`)
| # | Tool Name | Role | Inputs | What It Does | Compute | Data / Storage |
|---|---|---|---|---|---|---|
| 1 | **`generate_report`** | Parent (Full) | `task`, `client_id?`, `period?`, `benchmark?`, `file_gcs_uri?`, `task_id?` | Runs/reuses Steps 2–7, renders PDF via `wkhtmltopdf`, uploads to GCS, writes live progress to `client_report_progress/{task_id}`. | Orchestrates sub-tools | Firestore (`cr_*`), `yfinance`, Vertex AI, GCS |
| 2 | `get_performance_summary` | Step 2 | `task`, `client_id?`, `period?`, `benchmark?` | Fetches prices via `yfinance` `PriceCache`, computes TWR, multi-period returns, alpha/beta, risk metrics, and 4–5 CFP executive highlights. | Python math + ADK LLM | Firestore (`cr_clients`, `cr_holdings`), `yfinance`, Vertex AI |
| 3 | `get_allocation_overview` | Step 3 | `task`, `client_id?`, `period?` | Computes asset-class/sector weights, target drift, and allocation charts. | Pure Python | Firestore (`cr_holdings`), `PriceCache`, `matplotlib` |
| 4 | `get_holdings_detail` | Step 4 | `task`, `client_id?`, `period?` | Builds security-level position table with shares, value, cost basis, weight, and QTD return. | Pure Python | Firestore (`cr_holdings`), `PriceCache` |
| 5 | `get_market_commentary` | Step 5 | `task`, `client_id?`, `period?`, `benchmark?` | Fetches sector/index ETF returns via `yfinance` and drafts 3-paragraph Market Review, Portfolio Impact, and Outlook commentary. | `yfinance` + ADK LLM | `yfinance`, Vertex AI |
| 6 | `get_activity_summary` | Step 6 | `task`, `client_id?`, `period?` | Summarizes period trades, contributions, withdrawals, dividends, fees, TLH, and realized G/L. | Pure Python | Firestore (`cr_transactions`) |
| 7 | `get_planning_notes` | Step 7 | `task`, `client_id?`, `period?` | Projects goal/retirement trajectory, computes action items from drift, and writes CFP planning recommendations. | Python math + ADK LLM | Firestore, Vertex AI |
| 8 | `render_report_pdf` | Step 8 | `client_id`, `period`, `sections_json` | Renders Jinja2 HTML (`base.html` + `main.css`), converts to PDF via `wkhtmltopdf`, uploads to GCS (`client_report/reports/`). | Pure Python | Jinja2, `wkhtmltopdf`, GCS |

### Module 2: Market Research (`market_research` — 5 Tools, Port `8007`)
| # | Tool Name | Role | Inputs | What It Does | Compute | Data / Storage |
|---|---|---|---|---|---|---|
| 1 | **`run_market_research`** | Parent (Full) | `task`, `sector?`, `angle?`, `export_formats?`, `task_id?` | Checks Firestore cache (`mr_reports`), runs sector overview + comps in parallel, generates investment ideas, exports DOCX/PPTX to GCS, stores report. | Orchestrates sub-tools | Firestore (`mr_reports`), `yfinance`, Vertex AI, GCS |
| 2 | `get_sector_overview` | Step 1 | `task`, `sector?`, `angle?` | Reads reference docs (`input-docs/` or GCS) and extracts schema-validated sector & competitive landscape facts (`sector_overview.json`, `competitive_analysis.json`). | ADK LLM (Tier-1 read-only) | Input docs / GCS, Vertex AI |
| 3 | `get_comps_analysis` | Step 2 | `task`, `sector?`, `tickers?` | Pulls live trading multiples via `yfinance` for an 8–15 peer universe and produces normalized comps table (`comps_analysis.json`). | `yfinance` + ADK LLM | `yfinance`, Vertex AI |
| 4 | `generate_investment_ideas` | Step 3 | `task`, `sector`, `angle`, `sector_facts_json?`, `comps_json?` | Synthesizes sector facts & comps into ranked actionable investment ideas (`idea_generation.json`). | ADK LLM | Firestore cache, Vertex AI |
| 5 | `export_research_docs` | Step 4 | `report_id`, `formats?` | Formats stored `mr_reports` into `.docx` and/or `.pptx`, uploads to GCS (`market_research/reports/`), returns GCS keys & V4 signed URLs. | Pure Python (`docx`/`pptx`) | Firestore (`mr_reports`), GCS |

### Module 3: Client Impact Assessment (`client_impact` — 6 Tools, Port `8008`)
| # | Tool Name | Role | Inputs | What It Does | Compute | Data / Storage |
|---|---|---|---|---|---|---|
| 1 | **`assess_client_impact`** | Parent (Full) | `task`, `event_id?`, `event_payload?`, `task_id?` | Runs full CIA pipeline (or returns cached `cia_reports/{event_id}`): tags domains, screens clients, evaluates 3-scenario losses, assembles `CIAReport`, drafts urgent emails, stores to Firestore. | Orchestrates sub-tools | Firestore (`cia_*`), `yfinance`, Vertex AI |
| 2 | `fetch_critical_events` | Discovery | `days?`, `region?`, `min_severity?` | Calls Perplexity (`sonar-pro`) for high-severity events, stores in `cia_critical_event_flagging`. | Perplexity API | Perplexity, Firestore |
| 3 | `analyze_event_domains` | Step 1 | `task`, `event_id?`, `event_payload?` | Tags affected economic domains, direction (`positive`/`negative`), severity, confidence (`domain_tagger.json`). | ADK LLM | Firestore (`cia_market_events`), Vertex AI |
| 4 | `screen_impacted_clients` | Step 2 | `affected_domains_json` | Reads `cia_client_master`, `cia_holdings`, `cia_fund_master` and ranks clients by major-sector overlap (`portfolio_reader.json`, `exposure_calculator.json`). | Firestore + ADK LLM | Firestore, Vertex AI |
| 5 | `evaluate_client_impact` | Step 3 | `event_json`, `client_ids`, `affected_domains_json` | Fetches ETF/VIX/DXY/SPY/stock moves via `yfinance`; computes mild/moderate/severe losses, P1–P6 flags, IPS severity, and narratives in parallel. | Python math + `yfinance` + ADK LLM | Firestore, `yfinance`, Vertex AI |
| 6 | `draft_client_emails` | Step 5 | `event_id` (or `report_json`) | Composes personalized advisor email drafts (`email_composer.json`) for `HIGH`/`CRITICAL` clients (no SES). | ADK LLM | Firestore (`cia_reports`), Vertex AI |

---

## 6. Wave 2 Overview (Next After Wave 1)

- **Phase 4 — `portfolio_rebalance` (Port `8009`):** Parent `run_rebalancing` + 7 sub-tools matching `skills/sub/*.json` (`analyze_portfolio_drift`, `check_ips_compliance`, `run_risk_analysis`, `analyze_sentiment`, `screen_fund_universe`, `generate_trade_proposals`, `simulate_post_trade`) + `needs_confirm` status.
- **Phase 5 — `client_monitor` (Port `8010`):** Parent `run_client_monitor` + 7 `SKILL.md` signal sub-tools (`check_behavioural_risk`, `check_cash_drag`, `check_goal_proximity`, `check_interaction_silence`, `check_kyc_gap`, `check_credit_score`, `check_sentiment_trend`) + `prioritize_client_actions`.
- **Phase 6 — `morning_notes` (Port `8011`):** Parent `generate_morning_notes` + 3 sub-tools (`fetch_market_movers`, `summarize_sector_news`, `generate_daily_briefing`) triggerable on-demand or via Cloud Scheduler.
