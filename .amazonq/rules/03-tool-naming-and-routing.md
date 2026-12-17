# Tool Naming, Metadata Tuning & Registry Contract Rules

## Purpose
Prevent LLM tool-selection and Intent Composer overlap confusion across all **53 exposed tools** (0 tool merges) across the 7 Wealth Advisory modules.

## 1. Locked Tool Naming Rules (Zero Merges)
- **Meeting Prep (Module 0 — already deployed):** Keep all 13 existing names unchanged (`get_meeting_brief`, `get_holding_trends`, `get_recent_activity`, etc.) to prevent breaking `meeting-prep-mcp-2`. Only tune its cross-module `Do NOT use for` descriptions in `registry/catalog/meeting_prep.json`.
- **All 6 New Modules in `wa-gcp-mcp`:** Every `@mcp.tool()` MUST use its module prefix:
  - `cr_*` — Client Report (`cr_generate_report`, `cr_get_quarter_performance_summary`, `cr_get_report_allocation_charts`, `cr_get_report_holdings_table`, `cr_get_quarter_market_commentary`, `cr_get_report_transactions`, `cr_get_retirement_planning_notes`, `cr_render_report_pdf`)
  - `mr_*` — Market Research (`mr_run_market_research`, `mr_extract_sector_primer`, `mr_get_comps_analysis`, `mr_generate_investment_ideas`, `mr_export_research_docs`)
  - `cia_*` — Client Impact (`cia_assess_client_impact`, `cia_scan_critical_macro_events`, `cia_analyze_event_domains`, `cia_screen_impacted_clients`, `cia_evaluate_client_impact`, `cia_draft_client_emails`)
  - `rebal_*` — Portfolio Rebalancing (`rebal_run_rebalancing`, `rebal_analyze_portfolio_drift`, `rebal_check_ips_compliance`, `rebal_compute_risk_metrics`, `rebal_get_fund_news_sentiment`, `rebal_screen_fund_universe`, `rebal_generate_trade_proposals`, `rebal_simulate_post_trade`)
  - `mon_*` — Client Monitor (`mon_run_client_monitor`, `mon_check_behavioural_risk`, `mon_check_cash_drag`, `mon_check_goal_proximity`, `mon_check_interaction_silence`, `mon_check_kyc_gap`, `mon_check_credit_score`, `mon_flag_client_mood_trend`, `mon_get_book_priority_board`)
  - `mn_*` — Morning Notes (`mn_generate_morning_notes`, `mn_fetch_daily_market_movers`, `mn_summarize_daily_sector_news`, `mn_generate_daily_briefing`)

## 2. Mandatory 4-Part Tool Description & Schema Tuning
Every `@mcp.tool()` MUST define:
1. **Structured `description`:**
   - `[MODULE | SCOPE | HORIZON]` header + 1-sentence exact purpose
   - Exact data source (Firestore collection, `yfinance`, Perplexity, GCS)
   - `USE THIS when:` exact advisor scenario
   - `Do NOT use for:` explicit pointer to closest sibling tool(s) in other modules AND parent tool exclusion
2. **Differentiating `input_schema`:** Use Pydantic `Field(description=...)` and `Literal[...]` enums for scenario-specific params (`period`, `event_id`, `scope: Literal["book","client"]`, `drift_threshold_pct`, `sector`, `investment_angle`).
3. **Explicit `output_schema`:** Document exact `data.result` keys so `composer/executor.py` can resolve `__from:nX.data.result.<field>__` reliably.
4. **FastMCP `ToolAnnotations`:** Set `readOnlyHint`, `idempotentHint`, and `openWorldHint` accurately on every tool.

## 3. Companion Backend Registry Catalog (`registry/catalog/<module>.json`)
For every module implemented in `wa-gcp-mcp`, generate its matching `registry/catalog/<module>.json` matching `wa-gcp-backend/registry/schemas.py` (`ToolEntry`):
- Required top-level keys: `source`, `mcp_url_env`, `mcp_path` (`/mcp/<module>`), `domain` (`"wealth_management"`), `tools[]`.
- Required per-tool keys: `name`, `category` (`"mcp_tool"`), `label`, `description`, `capability_tags`, `input_schema`, `output_schema`, `composable_with`, `depends_on`, `latency_tier` (`low|medium|high`), `subsumes`, `contained_in`, `domain`, `requires_oauth`.
- **Parent tools** MUST list all granular sub-tools in `subsumes`. **Granular tools** MUST list their parent tool in `contained_in`.
