# Wealth Advisory Platform — 53-Tool Renaming, Metadata Tuning & Registry Implementation Plan

> **Status:** Implementation-Ready Pre-Coding Blueprint  
> **Aligned With:** `wa-gcp-backend/main` (`7223255`) — `registry/schemas.py`, `registry/catalog/meeting_prep.json`, `composer/executor.py`, and all 7 integrated GCP modules.  
> **Locked Team Decision:** **Zero tool merges.** All **53 MCP tools** remain independently exposed. Overlap disambiguation is achieved via **Targeted Renaming (Category C + selected Category B)** + **Metadata & Schema Tuning** across both the FastMCP servers (`wa-gcp-mcp`) and the Backend Tool Registry (`wa-gcp-backend/registry/catalog/*.json`).

---

## 1. End-to-End Integration Architecture (Both Repos)

Every module has **two synchronized halves** so `composer/planner.py`, `composer/executor.py`, `assist/router.py`, and `<module>/router.py` work seamlessly together:

| Repo | What You Build Per Module | Purpose |
|---|---|---|
| **`wa-gcp-mcp`** (~90% of work) | `<module>/server.py` + `skills/` + `test_client.py` + root `app.py` (`/mcp/<module>`) | Executes the actual ADK agent / deterministic Python math and returns the standard envelope. |
| **`wa-gcp-backend`** (~10% of work) | `registry/catalog/<module>.json` + small URL-resolver update in `composer/executor.py` + thin `<module>/router.py` | Publishes the tuned `ToolEntry` metadata (`description`, `capability_tags`, `input_schema`, `output_schema`, `subsumes`, `contained_in`, `composable_with`, `latency_tier`) that `composer/planner.py` uses to pick the exact right tool without overlap confusion. |

> [!IMPORTANT]
> **Meeting Prep (Module 0) Zero-Regression Rule:** `meeting-prep-mcp-2` and `registry/catalog/meeting_prep.json` are already live. Keep its 13 tool names unchanged and only add explicit `Do NOT use for:` cross-module boundaries in `registry/catalog/meeting_prep.json`. Apply clean module prefixes (`cr_`, `mr_`, `cia_`, `rebal_`, `mon_`, `mn_`) to all **40 tools** across the 6 new modules.

---

## 2. Exact Metadata Tuning Standard (1:1 Match With `registry/schemas.py`)

Your backend already defines `ToolEntry` in `wa-gcp-backend/registry/schemas.py`. Every tool across all 6 new modules MUST populate **all** of these fields both in `wa-gcp-mcp/<module>/server.py` (FastMCP) and `wa-gcp-backend/registry/catalog/<module>.json`:

```python
class ToolEntry(BaseModel):
    name: str                        # Prefixed unambiguous tool name (e.g. "cr_get_report_holdings_table")
    category: str                    # Always "mcp_tool"
    label: str                       # Human-readable UI/Composer node label
    description: str                 # Structured 4-part contract: Purpose + Data Source/Horizon + USE THIS when + Do NOT use for
    capability_tags: list[str]       # Distinct domain + scenario tags (never generic overlaps like just ["risk"])
    input_schema: dict[str, Any]     # Scenario-specific typed params (period, event_id, scope, drift_threshold_pct, etc.)
    output_schema: dict[str, Any]    # Explicit data.result field map so composer knows exact downstream __from:nX.field__ paths
    composable_with: list[str]       # Valid downstream tools (e.g. ["compose_email_body", "send_email", "cr_render_report_pdf"])
    depends_on: list[str]            # Upstream prerequisite tools (if any)
    latency_tier: str                # "low" (<5s) | "medium" (5-20s) | "high" (20s+ / parent pipeline)
    subsumes: list[str] = []         # On PARENT tools: lists all granular sub-tools already included
    contained_in: list[str] = []     # On GRANULAR tools: lists parent tool(s) that already include it
    domain: str = "wealth_management"
    requires_oauth: bool = False
```

### How Each Metadata Field Prevents Overlap Hallucination
1. **`description` (Mutual-Exclusion Contract):** Explicitly states `[MODULE | SCOPE | HORIZON]`, exact data source, `USE THIS when...`, and `Do NOT use for...` naming the closest sibling tool in other modules.
2. **`input_schema` (Structural Disambiguation):** Gives the LLM/Composer concrete parameter differences — e.g., `period: "Q4-2025"` (Client Report) vs `event_id` (Client Impact) vs `scope: "book"|"client"` (Client Monitor) vs `drift_threshold_pct` (Rebalancing) vs `sector` + `investment_angle` (Market Research).
3. **`output_schema` (Downstream Binding):** Matches `composer/executor.py`'s `__from:nX.data.result.<field>__` syntax so the planner knows *which* tool produces `holdings_table_rows` vs `holding_trends`, or `trade_proposals` vs `meeting_nbas`.
4. **`subsumes` & `contained_in` (Parent vs. Sub-Tool Guardrail):** Tells `composer/planner.py` never to schedule both a parent tool (`cr_generate_report`) and its sub-tool (`cr_get_report_holdings_table`) in the same graph.
5. **`capability_tags` (Disjoint Tagging):** Always pair a domain tag with a scenario tag (e.g., `["client-report", "quarterly-pdf", "ledger-transactions"]` vs `["meeting-prep", "crm-history", "client-interactions"]`).

---

## 3. Targeted Renaming Table (Category C + Ambiguous Category B)

### A. Category C — False Overlaps (Mandatory Renames)
| # | Module | Old Name | Final Name | Sibling Disambiguated |
|---|---|---|---|---|
| 1 | Client Report | `get_holdings_detail` | **`cr_get_report_holdings_table`** | `get_holding_trends` *(MP)* |
| 2 | Client Report | `get_activity_summary` | **`cr_get_report_transactions`** | `get_recent_activity` *(MP)* |
| 3 | Rebalancing | `analyze_sentiment` | **`rebal_get_fund_news_sentiment`** | `mon_flag_client_mood_trend` *(Monitor)* |
| 4 | Client Monitor | `check_sentiment_trend` | **`mon_flag_client_mood_trend`** | `rebal_get_fund_news_sentiment` *(Rebal)* |
| 5 | Rebalancing | `run_risk_analysis` | **`rebal_compute_risk_metrics`** | `get_concentration_risk_insights` *(MP)* |
| 6 | Client Monitor | `prioritize_client_actions` | **`mon_get_book_priority_board`** | `get_next_best_actions` *(MP)* |

### B. Category B — Ambiguous Scope Names (Recommended Renames)
| # | Module | Old Name | Final Name | Sibling(s) Disambiguated |
|---|---|---|---|---|
| 7 | Market Research | `get_sector_overview` | **`mr_extract_sector_primer`** | `mn_summarize_daily_sector_news` *(MN)* |
| 8 | Morning Notes | `summarize_sector_news` | **`mn_summarize_daily_sector_news`** | `mr_extract_sector_primer` *(MR)*, `cr_get_quarter_market_commentary` *(CR)* |
| 9 | Client Report | `get_market_commentary` | **`cr_get_quarter_market_commentary`** | `mn_summarize_daily_sector_news` *(MN)*, `get_market_and_investment_insights` *(MP)* |
| 10 | Client Report | `get_performance_summary` | **`cr_get_quarter_performance_summary`** | `get_portfolio_performance_insights` *(MP)* |
| 11 | Client Report | `get_allocation_overview` | **`cr_get_report_allocation_charts`** | `rebal_analyze_portfolio_drift` *(Rebal)*, `get_allocation_drift_and_policy_insights` *(MP)* |
| 12 | Client Report | `get_planning_notes` | **`cr_get_retirement_planning_notes`** | `get_liquidity_and_goal_insights` *(MP)*, `mon_check_goal_proximity` *(Monitor)* |
| 13 | Client Impact | `fetch_critical_events` | **`cia_scan_critical_macro_events`** | `mn_fetch_daily_market_movers` *(MN)* |
| 14 | Morning Notes | `fetch_market_movers` | **`mn_fetch_daily_market_movers`** | `cia_scan_critical_macro_events` *(CIA)* |

---

## 4. Complete 53-Tool Implementation Matrix (All 7 Modules)

### Module 0: Meeting Prep (`registry/catalog/meeting_prep.json` — Existing 13 Tools, Metadata-Only Cross-Module Updates)
- Keep all 13 existing names (`get_meeting_brief`, `get_portfolio_snapshot`, `get_risks_and_opportunities`, `get_discussion_angles`, `get_recent_activity`, `get_holding_trends`, `get_portfolio_performance_insights`, `get_allocation_drift_and_policy_insights`, `get_concentration_risk_insights`, `get_liquidity_and_goal_insights`, `get_market_and_investment_insights`, `get_next_best_actions`, `get_fund_news`).
- **Action:** Add 1-line `Do NOT use for:` cross-module exclusions to the 7 overlapping descriptions in `registry/catalog/meeting_prep.json` (e.g., `get_recent_activity` → *"Do NOT use for financial trades/dividends/TLH (use `cr_get_report_transactions`)"*; `get_holding_trends` → *"Do NOT use for formal PDF holdings tables (use `cr_get_report_holdings_table`)"*).

---

### Module 1: Client Report (`wa-gcp-mcp/client_report` → `registry/catalog/client_report.json`)
- **MCP Endpoint:** `/mcp/client_report` | **Env Var:** `MCP_CLIENT_REPORT_URL` (fallback `MCP_BASE_URL + "/mcp/client_report"`)
- **Reference GCP Code:** `wa-gcp-backend/client_report/`

| # | Tool Name | Latency | `subsumes` / `contained_in` | Key `input_schema` | Key `output_schema` (`data.result`) | `Do NOT use for` Boundary |
|---|---|---|---|---|---|---|
| 14 | **`cr_generate_report`** *(Parent)* | `high` | `subsumes`: all 7 `cr_*` sub-tools | `task`, `client_id`, `period`, `benchmark?`, `file_gcs_uri?`, `task_id?` | `pdf_gcs_uri`, `signed_url`, `sections`, `task_id` | Pre-meeting brief (`get_meeting_brief`), research deck (`mr_run_market_research`) |
| 15 | `cr_get_quarter_performance_summary` | `medium` | `contained_in`: `cr_generate_report` | `task`, `client_id`, `period`, `benchmark?` | `twr_pct`, `period_returns`, `alpha`, `beta`, `cfp_bullets[]` | Meeting signals (`get_portfolio_performance_insights`) |
| 16 | `cr_get_report_allocation_charts` | `low` | `contained_in`: `cr_generate_report` | `task`, `client_id`, `period` | `asset_weights`, `sector_weights`, `drift_table`, `chart_b64` | Trade-trigger drift (`rebal_analyze_portfolio_drift`), meeting prose (`get_allocation_drift_and_policy_insights`) |
| 17 | `cr_get_report_holdings_table` | `low` | `contained_in`: `cr_generate_report` | `task`, `client_id`, `period` | `holdings_table_rows[]` (`ticker`, `shares`, `cost_basis`, `value`, `weight`, `qtd_return`) | YTD trend remarks (`get_holding_trends`) |
| 18 | `cr_get_quarter_market_commentary` | `medium` | `contained_in`: `cr_generate_report` | `task`, `client_id`, `period`, `benchmark?` | `market_review`, `portfolio_impact`, `outlook`, `etf_returns` | Daily news (`mn_summarize_daily_sector_news`), sector primer (`mr_extract_sector_primer`) |
| 19 | `cr_get_report_transactions` | `low` | `contained_in`: `cr_generate_report` | `task`, `client_id`, `period` | `trades[]`, `net_contributions`, `dividends`, `fees`, `tlh_events[]`, `realized_gl` | CRM meetings/calls (`get_recent_activity`) |
| 20 | `cr_get_retirement_planning_notes` | `medium` | `contained_in`: `cr_generate_report` | `task`, `client_id`, `period` | `fv_projection`, `goal_gap`, `action_items[]`, `planning_narrative` | Book goal alerts (`mon_check_goal_proximity`), meeting liquidity notes (`get_liquidity_and_goal_insights`) |
| 21 | `cr_render_report_pdf` | `medium` | `contained_in`: `cr_generate_report` | `client_id`, `period`, `sections_json` | `pdf_gcs_uri`, `signed_url`, `file_size_bytes` | Research DOCX/PPTX (`mr_export_research_docs`) |

---

### Module 2: Market Research (`wa-gcp-mcp/market_research` → `registry/catalog/market_research.json`)
- **MCP Endpoint:** `/mcp/market_research` | **Env Var:** `MCP_MARKET_RESEARCH_URL`
- **Reference GCP Code:** `wa-gcp-backend/market_research/`

| # | Tool Name | Latency | `subsumes` / `contained_in` | Key `input_schema` | Key `output_schema` (`data.result`) | `Do NOT use for` Boundary |
|---|---|---|---|---|---|---|
| 22 | **`mr_run_market_research`** *(Parent)* | `high` | `subsumes`: all 4 `mr_*` sub-tools | `task`, `sector`, `investment_angle`, `export_formats?`, `task_id?` | `report_id`, `sector_overview`, `comps`, `ideas[]`, `gcs_exports` | Client-specific report (`cr_generate_report`) |
| 23 | `mr_extract_sector_primer` | `medium` | `contained_in`: `mr_run_market_research` | `task`, `sector`, `investment_angle`, `doc_gcs_uris?` | `market_size`, `growth_drivers[]`, `competitive_landscape[]`, `citations[]` | Daily news (`mn_summarize_daily_sector_news`), crisis scan (`cia_scan_critical_macro_events`) |
| 24 | `mr_get_comps_analysis` | `medium` | `contained_in`: `mr_run_market_research` | `task`, `sector`, `tickers?` | `peer_universe[]` (`ticker`, `ev_ebitda`, `pe`, `rev_growth`, `margin`) | Client holdings or fund swaps (`rebal_screen_fund_universe`) |
| 25 | `mr_generate_investment_ideas` | `medium` | `contained_in`: `mr_run_market_research` | `task`, `sector`, `investment_angle`, `sector_facts_json?`, `comps_json?` | `ranked_ideas[]` (`ticker`, `thesis`, `catalysts[]`, `risks[]`) | Client fund swaps (`rebal_screen_fund_universe`), firm commentary (`get_market_and_investment_insights`) |
| 26 | `mr_export_research_docs` | `low` | `contained_in`: `mr_run_market_research` | `report_id`, `formats: ["docx","pptx"]` | `docx_gcs_uri?`, `pptx_gcs_uri?`, `signed_urls` | Client Report PDF (`cr_render_report_pdf`) |

---

### Module 3: Client Impact Assessment (`wa-gcp-mcp/client_impact` → `registry/catalog/client_impact.json`)
- **MCP Endpoint:** `/mcp/client_impact` | **Env Var:** `MCP_CLIENT_IMPACT_URL`
- **Reference GCP Code:** `wa-gcp-backend/client_impact/`

| # | Tool Name | Latency | `subsumes` / `contained_in` | Key `input_schema` | Key `output_schema` (`data.result`) | `Do NOT use for` Boundary |
|---|---|---|---|---|---|---|
| 27 | **`cia_assess_client_impact`** *(Parent)* | `high` | `subsumes`: `cia_analyze_event_domains`, `cia_screen_impacted_clients`, `cia_evaluate_client_impact`, `cia_draft_client_emails` | `task`, `event_id?`, `event_payload?`, `task_id?` | `cia_report` (`event`, `affected_domains`, `clients[]`, `total_est_loss`) | Routine rebalancing (`rebal_run_rebalancing`), daily briefing (`mn_generate_morning_notes`) |
| 28 | `cia_scan_critical_macro_events` | `medium` | *(Discovery — standalone)* | `days: int = 7`, `region: str = "Global"`, `min_severity: int = 8` | `critical_events[]` (`event_id`, `headline`, `severity_score`) | Daily movers (`mn_fetch_daily_market_movers`), client fund news (`get_fund_news`) |
| 29 | `cia_analyze_event_domains` | `low` | `contained_in`: `cia_assess_client_impact` | `task`, `event_id?`, `event_payload?` | `affected_domains[]` (`domain`, `direction`, `severity`, `confidence`) | Sector primer (`mr_extract_sector_primer`) |
| 30 | `cia_screen_impacted_clients` | `low` | `contained_in`: `cia_assess_client_impact` | `affected_domains_json`, `min_exposure_pct: float = 5.0` | `screened_clients[]` (`client_id`, `overlap_pct`, `matched_domains[]`) | Single-client concentration (`get_concentration_risk_insights`) |
| 31 | `cia_evaluate_client_impact` | `medium` | `contained_in`: `cia_assess_client_impact` | `event_json`, `client_ids[]`, `affected_domains_json` | `impact_cards[]` (`mild/mod/severe_loss`, `p1_p6_flags`, `ips_breach`, `severity`) | Routine drift (`rebal_analyze_portfolio_drift`), quarterly TWR (`cr_get_quarter_performance_summary`) |
| 32 | `cia_draft_client_emails` | `medium` | `contained_in`: `cia_assess_client_impact` | `event_id`, `severity_filter: ["HIGH","CRITICAL"]` | `email_drafts[]` (`client_id`, `subject`, `body_markdown`) | Meeting talking points (`get_discussion_angles`) |

---

### Module 4: Portfolio Rebalancing (`wa-gcp-mcp/portfolio_rebalance` → `registry/catalog/portfolio_rebalance.json`)
- **MCP Endpoint:** `/mcp/portfolio_rebalance` | **Env Var:** `MCP_PORTFOLIO_REBALANCE_URL`
- **Reference GCP Code:** `wa-gcp-backend/portfolio_rebalance/` *(verify Strands removal during porting)*

| # | Tool Name | Latency | `subsumes` / `contained_in` | Key `input_schema` | Key `output_schema` (`data.result`) | `Do NOT use for` Boundary |
|---|---|---|---|---|---|---|
| 33 | **`rebal_run_rebalancing`** *(Parent)* | `high` | `subsumes`: all 7 `rebal_*` sub-tools | `task`, `client_id`, `drift_threshold_pct: float = 2.0`, `confirm_execution: bool = False`, `task_id?` | `drift`, `ips`, `risk`, `trade_proposals[]`, `post_trade_sim` | Meeting brief (`get_meeting_brief`), shock impact (`cia_assess_client_impact`) |
| 34 | `rebal_analyze_portfolio_drift` | `low` | `contained_in`: `rebal_run_rebalancing` | `task`, `client_id`, `drift_threshold_pct: float = 2.0` | `asset_drift_table[]`, `sector_concentration[]`, `breached_sleeves[]` | Report charts (`cr_get_report_allocation_charts`), meeting prose (`get_allocation_drift_and_policy_insights`) |
| 35 | `rebal_check_ips_compliance` | `low` | `contained_in`: `rebal_run_rebalancing` | `task`, `client_id` | `compliant: bool`, `violations[]` (`rule`, `current_pct`, `limit_pct`) | Post-shock IPS (`cia_evaluate_client_impact`), KYC compliance (`mon_check_kyc_gap`) |
| 36 | `rebal_compute_risk_metrics` | `low` | `contained_in`: `rebal_run_rebalancing` | `task`, `client_id`, `lookback_days: int = 252` | `volatility_pct`, `beta`, `sharpe_ratio`, `var_95_pct`, `max_drawdown_pct` | Concentration talking points (`get_concentration_risk_insights`) |
| 37 | `rebal_get_fund_news_sentiment` | `medium` | `contained_in`: `rebal_run_rebalancing` | `task`, `client_id`, `window_days: int = 7` | `fund_sentiments[]` (`ticker`, `sentiment_score`, `label`, `drivers[]`) | Client CRM mood (`mon_flag_client_mood_trend`) |
| 38 | `rebal_screen_fund_universe` | `medium` | `contained_in`: `rebal_run_rebalancing` | `task`, `client_id`, `replace_ticker`, `asset_class` | `swap_candidates[]` (`ticker`, `expense_ratio`, `sharpe`, `corr_delta`) | Equity research ideas (`mr_generate_investment_ideas`) |
| 39 | `rebal_generate_trade_proposals` | `low` | `contained_in`: `rebal_run_rebalancing` | `task`, `client_id`, `drift_json?`, `tax_aware: bool = True` | `trade_proposals[]` (`action`, `ticker`, `shares`, `est_value`, `tax_impact`) | Narrative planning notes (`cr_get_retirement_planning_notes`) |
| 40 | `rebal_simulate_post_trade` | `low` | `contained_in`: `rebal_run_rebalancing` | `task`, `client_id`, `trade_proposals_json` | `post_trade_weights`, `residual_drift_pct`, `post_trade_ips_pass` | Shock loss sim (`cia_evaluate_client_impact`) |

---

### Module 5: Client Monitor (`wa-gcp-mcp/client_monitor` → `registry/catalog/client_monitor.json`)
- **MCP Endpoint:** `/mcp/client_monitor` | **Env Var:** `MCP_CLIENT_MONITOR_URL`
- **Reference GCP Code:** `wa-gcp-backend/client_monitor/`

| # | Tool Name | Latency | `subsumes` / `contained_in` | Key `input_schema` | Key `output_schema` (`data.result`) | `Do NOT use for` Boundary |
|---|---|---|---|---|---|---|
| 41 | **`mon_run_client_monitor`** *(Parent)* | `high` | `subsumes`: all 8 `mon_*` sub-tools | `task`, `scope: "book"\|"client" = "book"`, `client_id?`, `task_id?` | `signals_detected[]`, `priority_board[]`, `high_urgency_count` | Single-client meeting prep (`get_meeting_brief`) |
| 42 | `mon_check_behavioural_risk` | `low` | `contained_in`: `mon_run_client_monitor` | `task`, `scope`, `client_id?` | `flagged_clients[]` (`client_id`, `pattern`, `weight`, `evidence`) | Statistical VaR (`rebal_compute_risk_metrics`) |
| 43 | `mon_check_cash_drag` | `low` | `contained_in`: `mon_run_client_monitor` | `task`, `scope`, `min_idle_cash_pct: float = 10.0` | `flagged_clients[]` (`client_id`, `cash_pct`, `excess_cash_usd`, `weight`) | Meeting liquidity notes (`get_liquidity_and_goal_insights`) |
| 44 | `mon_check_goal_proximity` | `low` | `contained_in`: `mon_run_client_monitor` | `task`, `scope`, `horizon_months: int = 12` | `flagged_clients[]` (`client_id`, `goal_name`, `months_left`, `funded_pct`) | Retirement FV math (`cr_get_retirement_planning_notes`) |
| 45 | `mon_check_interaction_silence` | `low` | `contained_in`: `mon_run_client_monitor` | `task`, `scope`, `silence_days: int = 90` | `flagged_clients[]` (`client_id`, `days_since_contact`, `weight`) | Last 6 CRM notes for 1 client (`get_recent_activity`) |
| 46 | `mon_check_kyc_gap` | `low` | `contained_in`: `mon_run_client_monitor` | `task`, `scope` | `flagged_clients[]` (`client_id`, `missing_fields[]`, `expiry_date`) | IPS allocation check (`rebal_check_ips_compliance`) |
| 47 | `mon_check_credit_score` | `low` | `contained_in`: `mon_run_client_monitor` | `task`, `scope`, `threshold: int = 650` | `flagged_clients[]` (`client_id`, `credit_score`, `delta`, `weight`) | Portfolio risk metrics (`rebal_compute_risk_metrics`) |
| 48 | `mon_flag_client_mood_trend` | `low` | `contained_in`: `mon_run_client_monitor` | `task`, `scope`, `client_id?` | `flagged_clients[]` (`client_id`, `prev_mood`, `curr_mood`, `deteriorating`) | Fund news sentiment (`rebal_get_fund_news_sentiment`) |
| 49 | `mon_get_book_priority_board` | `low` | `contained_in`: `mon_run_client_monitor` | `task`, `top_n: int = 10`, `min_score: int = 1` | `priority_queue[]` (`rank`, `client_id`, `total_weight`, `active_flags[]`) | 1-client meeting NBAs (`get_next_best_actions`) |

---

### Module 6: Morning Notes (`wa-gcp-mcp/morning_notes` → `registry/catalog/morning_notes.json`)
- **MCP Endpoint:** `/mcp/morning_notes` | **Env Var:** `MCP_MORNING_NOTES_URL`
- **Reference GCP Code:** `wa-gcp-backend/morning_notes/`

| # | Tool Name | Latency | `subsumes` / `contained_in` | Key `input_schema` | Key `output_schema` (`data.result`) | `Do NOT use for` Boundary |
|---|---|---|---|---|---|---|
| 50 | **`mn_generate_morning_notes`** *(Parent)* | `medium` | `subsumes`: all 3 `mn_*` sub-tools | `task`, `briefing_date?`, `sectors?`, `task_id?` | `briefing_date`, `movers`, `sector_digest`, `daily_briefing_md` | Client brief (`get_meeting_brief`), deep research (`mr_run_market_research`) |
| 51 | `mn_fetch_daily_market_movers` | `low` | `contained_in`: `mn_generate_morning_notes` | `task`, `briefing_date?`, `indices?` | `index_moves[]`, `top_gainers[]`, `top_losers[]`, `yields` | Crisis event scan (`cia_scan_critical_macro_events`) |
| 52 | `mn_summarize_daily_sector_news` | `medium` | `contained_in`: `mn_generate_morning_notes` | `task`, `briefing_date?`, `sectors?` | `sector_headlines[]` (`sector`, `summary`, `catalysts[]`) | Sector primer (`mr_extract_sector_primer`), quarterly PDF commentary (`cr_get_quarter_market_commentary`), 1-client fund news (`get_fund_news`) |
| 53 | `mn_generate_daily_briefing` | `low` | `contained_in`: `mn_generate_morning_notes` | `task`, `briefing_date?`, `movers_json?`, `sector_news_json?` | `briefing_markdown`, `talking_points[]`, `firestore_doc_id` | Client meeting angles (`get_discussion_angles`) |

---

## 5. Copy-Paste Implementation Templates

### Template A — `wa-gcp-backend/registry/catalog/client_report.json` (Matches `meeting_prep.json` 1:1)
```json
{
  "source": "client_report_mcp",
  "mcp_url_env": "MCP_CLIENT_REPORT_URL",
  "mcp_path": "/mcp/client_report",
  "domain": "wealth_management",
  "tools": [
    {
      "name": "cr_get_report_holdings_table",
      "category": "mcp_tool",
      "label": "Client Report — Formal Holdings Table",
      "description": "[CLIENT_REPORT | 1-Client | Historical Quarter] Build the formal security-level position table (shares, cost basis, market value, weight, QTD return) from Firestore `cr_holdings` for a quarterly Client Report PDF. USE THIS when the user asks for a formal holdings schedule, share count, cost basis, or quarterly report section. Do NOT use for pre-meeting YTD trend remarks (use `get_holding_trends`). Do NOT include if `cr_generate_report` is already in the graph.",
      "capability_tags": ["client-report", "quarterly-pdf", "holdings-table", "cost-basis", "positions"],
      "contained_in": ["cr_generate_report"],
      "subsumes": [],
      "input_schema": {
        "task": { "type": "string", "required": true, "description": "Advisor request e.g. 'Get Q4-2025 holdings table for {client_name}'" },
        "client_id": { "type": "string", "required": false, "description": "Client ID in Firestore cr_clients (e.g. 'C001')" },
        "period": { "type": "string", "required": false, "enum": ["Q1-2025", "Q2-2025", "Q3-2025", "Q4-2025", "YTD"], "description": "Historical reporting quarter" }
      },
      "output_schema": {
        "status": "string — ok | partial | needs_input | error",
        "data": {
          "reply": "string — concise summary",
          "result": {
            "client_id": "string",
            "period": "string",
            "total_market_value": "number",
            "holdings_table_rows": "array — [{ ticker, shares, cost_basis, market_value, weight_pct, qtd_return_pct }]"
          }
        }
      },
      "composable_with": ["cr_render_report_pdf", "compose_email_body", "send_email"],
      "depends_on": [],
      "latency_tier": "low",
      "domain": "wealth_management",
      "requires_oauth": false
    }
  ]
}
```

### Template B — Multi-MCP URL Resolution in `wa-gcp-backend/composer/executor.py`
Currently `composer/executor.py` uses one hardcoded `_MCP_URL = os.getenv("MCP_SERVER_URL", ...)`. Update it (~15 lines) to build a `tool_name -> mcp_url` lookup map directly from `registry/catalog/*.json`:
```python
_MCP_BASE_URL = os.getenv("MCP_BASE_URL", "https://wa-gcp-mcp-xxxx.us-west1.run.app").rstrip("/")

def _build_tool_url_map() -> dict[str, str]:
    url_map = {}
    for json_file in Path("registry/catalog").glob("*.json"):
        data = json.loads(json_file.read_text())
        env_var = data.get("mcp_url_env")
        mcp_path = data.get("mcp_path", "/mcp")
        resolved_url = os.getenv(env_var) if env_var else None
        if not resolved_url:
            resolved_url = f"{_MCP_BASE_URL}{mcp_path}" if data.get("mcp_path") else _MCP_URL
        for tool in data.get("tools", []):
            url_map[tool["name"]] = resolved_url
    return url_map
```
This keeps `meeting-prep-mcp-2` working untouched via `MCP_SERVER_URL` while routing all 6 new modules automatically to `MCP_BASE_URL/mcp/<module>` (with optional per-module env-var overrides!).

---

## 6. Execution Order & Verification Checklist

1. **Step 0 (`wa-gcp-mcp` on `main`):** Implement `common/` (`envelope.py`, `adk_runner.py`, `firestore_cache.py`, `progress.py`, `gcs_storage.py`).
2. **Step 1 (Wave 1 — 1 branch per module):** Build `client_report` (`feat/mcp-client-report`) → `market_research` (`feat/mcp-market-research`) → `client_impact` (`feat/mcp-client-impact`), each with `server.py` + `test_client.py` + matching `registry/catalog/<module>.json`.
3. **Step 2 (Unified Server):** Create `wa-gcp-mcp/app.py` mounting `/mcp/<module>` + `GET /health` + root `Dockerfile` (`wkhtmltopdf`).
4. **Step 3 (Wave 2 — 1 branch per module):** Port `portfolio_rebalance` (removing any remaining Strands references), `client_monitor`, and `morning_notes` from `wa-gcp-backend/main` into `wa-gcp-mcp` + their 3 `registry/catalog/<module>.json` files.
5. **Step 4 (`wa-gcp-backend` Wiring):**
   - Drop all 6 `registry/catalog/<module>.json` files into `wa-gcp-backend/registry/catalog/`.
   - Add the 15-line `_build_tool_url_map()` update in `composer/executor.py`.
   - Add `mcp_client.py` and convert `<module>/router.py` into thin wrappers.
   - Run a **30-query routing & composer evaluation test** covering every Category A, B, and C pair to verify **≥95% exact tool selection accuracy** with zero overlap confusion.
