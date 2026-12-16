# AGENT.md — Wealth Advisory Agent-as-MCP Engineering Rules & Build Plan

This file gives any AI coding agent (Antigravity, Amazon Q Developer, etc.) the complete context, rules, and execution order to build `wa-gcp-mcp` without needing prior chat history.

> **Amazon Q Developer Users (VS Code):** Modular project rules are also mirrored in `.amazonq/rules/` so Amazon Q automatically loads them on every chat and `/dev` session.

---

## 1. Mission & Context

All 1:1 GCP migrations of Wave 1 (`client_report`, `market_research`, `client_impact`) are **already complete** in `wa-gcp-backend` (using Google ADK + Vertex AI + Cloud Firestore + GCS).  
The current phase is **architectural redesign**: converting all 6 remaining Wealth Advisory modules into **Agent-as-MCP servers** inside `wa-gcp-mcp`, following the reference pattern of `meeting-prep-mcp-2` (Module 0) while adopting the approved **Unified Cloud Run + Scoped `/mcp/<module>` + 4-Pillar Overlap Prevention** design.

- **Wave 1 (Build First):** `client_report` (8 tools) → `market_research` (5 tools) → `client_impact` (6 tools)
- **Wave 2 (Build Next):** `portfolio_rebalance` (8 tools) → `client_monitor` (9 tools) → `morning_notes` (4 tools)

Full tool specs (names, inputs, behaviors, data sources) are documented in `README.md` Section 5 & 6.

---

## 2. Non-Negotiable Architecture Rules

1. **Unified Cloud Run Service + Scoped Streamable HTTP Endpoints:**
   - Each module defines a stateless Streamable HTTP FastMCP server:
     `FastMCP("<module>", stateless_http=True, json_response=True)`
   - Root `app.py` mounts all modules on **1 Cloud Run service (`wa-gcp-mcp`)** under scoped paths (`/mcp/client_report`, `/mcp/market_research`, `/mcp/client_impact`, `/mcp/portfolio_rebalance`, `/mcp/client_monitor`, `/mcp/morning_notes`) to keep deployment cost and ops overhead at 1×.
   - Each `<module>/server.py` MUST still run standalone (`python -m <module>.server`) so any heavy module can be split to its own Cloud Run service later with a 1-line env-var change in `wa-gcp-backend`.
2. **4-Pillar Overlap Prevention (Never Dump All 53 Tools Into One Flat Prompt):**
   - **Pillar 1 — Module Prefix Naming:** Every tool MUST use its module prefix (`cr_`, `mr_`, `cia_`, `rebal_`, `mon_`, `mn_`; `mp_` for Meeting Prep).
   - **Pillar 2 — Tightened Docstrings:** Every `@mcp.tool()` docstring MUST state `Use for:` and `Do NOT use for:` (explicitly contrasting sibling tools).
   - **Pillar 3 — Scoped `/mcp/<module>` Endpoints:** `tools/list` on `/mcp/<module>` only returns that module's ~4–13 tools.
   - **Pillar 4 — Two-Stage Routing in `wa-gcp-backend/assist/router.py`:**
     - **Stage 1:** `_classify_intent()` classifies global chat into 1–2 modules (all 7 modules supported).
     - **Stage 2:** Loads only the selected module(s)' scoped `/mcp/<module>` tool list and calls either a granular sub-tool or the parent tool.
     - Direct module REST routes (`<module>/router.py`) bypass LLM routing and call the exact MCP tool deterministically.
3. **Standard Agent Design Guide Envelope (`common/envelope.py`):**
   - Every `@mcp.tool()` MUST return:
     `{"status": "ok|partial|needs_input|needs_confirm|error", "data": {"reply": "...", "result": {...}}, "question": "...", "confidence": float, "evidence": [...]}`
4. **Deterministic First, LLM Second:**
   - Resolve client/event/period deterministically in Python before calling Vertex AI. Return `status="needs_input"` with a `question` immediately when inputs are missing/ambiguous (0 LLM calls).
   - Compute all financial math (`TWR`, drift, loss scenarios, severity thresholds) in pure Python — never ask the LLM to compute numbers.
5. **Single ADK Agent + Dynamic Skill Loading (`common/adk_runner.py`):**
   - Use **Google ADK (`google-adk`)** on **Vertex AI** with verified project settings:
     - `GCP_PROJECT_ID=agentic-wealthadvisor`
     - `GCP_LOCATION=us-west1`
     - `VERTEX_LOCATION=global`
     - `VERTEX_MODEL_ID=gemini-3.5-flash-lite` (do NOT default to `gemini-2.5-flash` — returns `404`)
     - `GOOGLE_GENAI_USE_VERTEXAI=TRUE` (GCP Enterprise ADC only; zero `GEMINI_API_KEY`)
   - Use a thread-safe & event-loop-safe runner (fresh `InMemorySessionService` per invocation; dispatch to worker thread if called inside an active event loop).
6. **GCP-Native Services Only (Zero AWS / Zero Legacy AI SDKs):**
   - **Cloud Firestore (Native Mode, `(default)` in `us-west1`)** for operational data, step-level caching (`common/firestore_cache.py`), and progress tracking (`{module}_progress/{task_id}`). **Do NOT use BigQuery** for operational data.
   - **GCS (`wa-client-reports-agentic-wealthadvisor`)** for uploads and PDF/DOCX/PPTX artifacts.
   - Zero `boto3`, `botocore`, `dynamodb`, `s3`, `ses`, `strands`, `langchain`, or `GEMINI_API_KEY`.
   - Keep `fastapi>=0.133.0,<1.0.0`, `google-api-python-client>=2.157.0`, `cryptography<48,>=46.0.0`.
7. **Branch Isolation:**
   - Build `common/` on `main` first, then build one module per branch (`feat/mcp-client-report`, `feat/mcp-market-research`, `feat/mcp-client-impact`, etc.).

---

## 3. Step-by-Step Build Execution Order

### Step 0 — Build `common/` on `main`
Implement these 5 shared modules:
1. `common/envelope.py` — `format_envelope(status, reply, result_data, question, confidence, evidence, extra)`
2. `common/adk_runner.py` — `create_adk_agent(...)`, `run_adk_agent(...)` (async), `run_adk_agent_sync(...)` (loop/thread-safe)
3. `common/firestore_cache.py` — `get_firestore_client()`, `get_cached(key, date)`, `put_cached(key, date, data)`, `today()`
4. `common/progress.py` — `write_progress(collection, task_id, pct, message, done=False, result=None)`
5. `common/gcs_storage.py` — `get_gcs_bucket()`, `upload_file(...)`, `download_bytes(...)`, `generate_signed_url(...)`

### Step 1 — Wave 1: `client_report` (`feat/mcp-client-report`)
- Port verified GCP logic from `wa-gcp-backend` (`feat/gcp-migrate-client-report`) into `wa-gcp-mcp/client_report/`.
- Expose the **8 prefixed MCP tools** in `client_report/server.py`: `cr_generate_report` (parent) + `cr_get_performance_summary`, `cr_get_allocation_overview`, `cr_get_holdings_detail`, `cr_get_market_commentary`, `cr_get_activity_summary`, `cr_get_planning_notes`, `cr_render_report_pdf`.
- Add `client_report/test_client.py`.

### Step 2 — Wave 1: `market_research` (`feat/mcp-market-research`)
- Port verified GCP logic into `wa-gcp-mcp/market_research/`.
- Expose the **5 prefixed MCP tools** in `market_research/server.py`: `mr_run_market_research` (parent) + `mr_get_sector_overview`, `mr_get_comps_analysis`, `mr_generate_investment_ideas`, `mr_export_research_docs`.
- Add `market_research/test_client.py`.

### Step 3 — Wave 1: `client_impact` (`feat/mcp-client-impact`)
- Port verified GCP logic from `wa-gcp-backend` (`feat/gcp-migrate-client-impact`) into `wa-gcp-mcp/client_impact/`.
- Expose the **6 prefixed MCP tools** in `client_impact/server.py`: `cia_assess_client_impact` (parent) + `cia_fetch_critical_events`, `cia_analyze_event_domains`, `cia_screen_impacted_clients`, `cia_evaluate_client_impact`, `cia_draft_client_emails`.
- Add `client_impact/test_client.py`.

### Step 4 — Unified ASGI Mount (`app.py`) & Root `Dockerfile`
- Create `app.py` mounting each module's FastMCP Streamable HTTP app at `/mcp/<module>` plus `GET /health`.
- Create root `Dockerfile` (with `wkhtmltopdf` installed) for single-service Cloud Run deployment.

### Step 5 — Thin Control Plane Update in `wa-gcp-backend`
- Extract shared `call_mcp_tool(url, tool_name, arguments)` helper into `wa-gcp-backend/mcp_client.py`.
- Configure `MCP_BASE_URL` (defaulting to the unified `wa-gcp-mcp` Cloud Run URL) with optional per-module overrides (`MCP_CLIENT_REPORT_URL`, `MCP_MARKET_RESEARCH_URL`, `MCP_CLIENT_IMPACT_URL`).
- Convert `client_report/router.py`, `market_research/router.py`, and `client_impact/router.py` into thin MCP wrappers keeping 100% of frontend REST/SSE/WebSocket contracts intact.
- Upgrade `assist/router.py` `_classify_intent()` to classify all 7 modules + Stage 2 scoped tool calling.

---

## 4. Verification Protocol (Per Module)

Before merging any `feat/mcp-*` branch:
1. **Static Audit:** 0 references to `boto3`, `dynamodb`, `strands`, `langchain`, or `GEMINI_API_KEY`.
2. **Syntax Check:** `python -m compileall <module>/ common/`.
3. **Boot & Discovery:** `python -m <module>.server` (and `app.py` at `/mcp/<module>`) starts cleanly and `tools/list` returns every expected `prefix_*` tool with `Use for / Do NOT use for` descriptions.
4. **Contract & Error Tests (`test_client.py`):**
   - Missing client/event returns `status="needs_input"` with `question` (0 LLM calls).
   - Each granular sub-tool returns `status="ok"|"partial"` with standard envelope.
   - Parent tool writes Firestore progress (`{module}_progress/{task_id}`) and caches steps.
5. **End-to-End Check:** Calling via `wa-gcp-backend` (`assist/router.py` + `<module>/router.py`) returns the exact frontend response contract.
