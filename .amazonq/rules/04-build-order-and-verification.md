# Implementation Order & Verification Checklist

## Purpose
Guide step-by-step coding of `wa-gcp-mcp` so each module is built, tested, and verified cleanly on its own branch without breaking existing code.

## Exact Build Sequence

### Step 0 — Shared Foundation (`common/` on `main`)
Implement these 5 files first:
1. `common/envelope.py` — `format_envelope(status, reply, result_data=None, question=None, confidence=0.95, evidence=None, extra=None)`
2. `common/adk_runner.py` — Vertex AI ADK agent factory + `run_adk_agent` (async) + `run_adk_agent_sync` (event-loop-safe worker thread fallback)
3. `common/firestore_cache.py` — `get_firestore_client()`, `get_cached(key, date)`, `put_cached(key, date, data)`, `today()`
4. `common/progress.py` — `write_progress(collection, task_id, pct, message, done=False, result=None)`
5. `common/gcs_storage.py` — `get_gcs_bucket()`, `upload_file(...)`, `download_bytes(...)`, `generate_signed_url(...)`

### Step 1 — Wave 1 Modules (One Feature Branch Per Module)
1. **`client_report` (`feat/mcp-client-report`):**
   - Port verified GCP logic from `wa-gcp-backend` (`feat/gcp-migrate-client-report`).
   - Implement `client_report/server.py` (8 prefixed tools: `cr_generate_report`, `cr_get_performance_summary`, `cr_get_allocation_overview`, `cr_get_holdings_detail`, `cr_get_market_commentary`, `cr_get_activity_summary`, `cr_get_planning_notes`, `cr_render_report_pdf`) + `client_report/test_client.py`.
2. **`market_research` (`feat/mcp-market-research`):**
   - Port verified GCP logic.
   - Implement `market_research/server.py` (5 prefixed tools: `mr_run_market_research`, `mr_get_sector_overview`, `mr_get_comps_analysis`, `mr_generate_investment_ideas`, `mr_export_research_docs`) + `market_research/test_client.py`.
3. **`client_impact` (`feat/mcp-client-impact`):**
   - Port verified GCP logic from `wa-gcp-backend` (`feat/gcp-migrate-client-impact`).
   - Implement `client_impact/server.py` (6 prefixed tools: `cia_assess_client_impact`, `cia_fetch_critical_events`, `cia_analyze_event_domains`, `cia_screen_impacted_clients`, `cia_evaluate_client_impact`, `cia_draft_client_emails`) + `client_impact/test_client.py`.

### Step 2 — Unified ASGI Server (`app.py` + `Dockerfile`)
- Mount each module's FastMCP Streamable HTTP app at `/mcp/<module>` inside root `app.py` with a `/health` endpoint.
- Build a single root `Dockerfile` (including `wkhtmltopdf` for `client_report`) for deployment as one Cloud Run service (`wa-gcp-mcp`).

### Step 3 — Wave 2 Modules (One Branch Per Module)
- `portfolio_rebalance` (`feat/mcp-portfolio-rebalance` — 8 `rebal_*` tools)
- `client_monitor` (`feat/mcp-client-monitor` — 9 `mon_*` tools)
- `morning_notes` (`feat/mcp-morning-notes` — 4 `mn_*` tools)

### Step 4 — Thin Control Plane Integration (`wa-gcp-backend`)
- Add shared `mcp_client.py` (`call_mcp_tool(url, tool_name, arguments)`).
- Point each module router to `MCP_BASE_URL/mcp/<module>` (with per-module env-var override support).
- Upgrade `assist/router.py` `_classify_intent()` to all 7 modules + Stage 2 scoped tool calling.

## Mandatory Per-Module Verification Before Merging
1. **Static Audit:** 0 matches for `boto3`, `dynamodb`, `strands`, `langchain`, `GEMINI_API_KEY`.
2. **Syntax Check:** `python -m compileall <module>/ common/`.
3. **MCP Discovery Test:** Boot server and verify `tools/list` returns all expected `prefix_*` tools with `Use for / Do NOT use for` docstrings.
4. **Contract Tests (`test_client.py`):**
   - Missing `client_id` / `event_id` returns `status="needs_input"` with `question` (0 LLM calls).
   - Every granular sub-tool returns valid standard envelope (`status`, `data.reply`, `data.result`, `confidence`, `evidence`).
   - Parent tool writes Firestore progress (`{module}_progress/{task_id}`) and caches intermediate steps.
