# AGENT.md — Wealth Advisory Agent-as-MCP Engineering Rules & Build Plan

This file gives any AI coding agent (on any device) the complete context, rules, and execution order to build `wa-gcp-mcp` without needing prior chat history.

---

## 1. Mission & Context

All 1:1 GCP migrations of Wave 1 (`client_report`, `market_research`, `client_impact`) are **already complete** in `wa-gcp-backend` (using Google ADK + Vertex AI + Cloud Firestore + GCS).  
The current phase is **architectural redesign**: converting all 6 remaining Wealth Advisory modules into **Agent-as-MCP servers** inside `wa-gcp-mcp`, following the exact reference pattern of `meeting-prep-mcp-2` (already completed as Module 0).

- **Wave 1 (Build First):** `client_report` (8 tools) → `market_research` (5 tools) → `client_impact` (6 tools)
- **Wave 2 (Build Next):** `portfolio_rebalance` → `client_monitor` → `morning_notes`

Full tool specs (names, inputs, behaviors, data sources) are documented in `README.md` Section 5 & 6.

---

## 2. Non-Negotiable Architecture Rules

1. **Stateless Streamable HTTP FastMCP Server (1 per module):**
   - `FastMCP("<module>", stateless_http=True, json_response=True, host="0.0.0.0", port=...)` exposing `/mcp`.
   - Deploy **1 Cloud Run service per module** (each with its own `Dockerfile` and minimal `requirements.txt`) to prevent container bloat, dependency clashes (e.g., `wkhtmltopdf` only in `client_report`, `cryptography`/`pyopenssl` isolation), timeout contention, and IAM over-privilege.
2. **Hierarchical Routing (Never Expose 50+ Tools to One LLM):**
   - `wa-gcp-backend/assist/router.py` routes user intent to **1 module** and calls that module's **1 parent tool** (`generate_report`, `run_market_research`, `assess_client_impact`, `run_rebalancing`, `run_client_monitor`, `generate_morning_notes`).
   - Granular sub-tools are called deterministically by module routers or scoped module workflows.
3. **Standard Agent Design Guide Envelope (`common/envelope.py`):**
   - Every `@mcp.tool()` MUST return:
     `{"status": "ok|partial|needs_input|needs_confirm|error", "data": {"reply": "...", "result": {...}}, "question": "...", "confidence": float, "evidence": [...]}`
4. **Deterministic First, LLM Second:**
   - Resolve client/event/period deterministically in Python before calling Vertex AI. Return `status="needs_input"` with a `question` immediately when inputs are missing/ambiguous.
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
   - Zero `boto3`, `botocore`, `dynamodb`, `s3`, `strands`, `langchain`, or `GEMINI_API_KEY`.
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

### Step 1 — Phase 1: `client_report` (`feat/mcp-client-report`)
- Port verified GCP logic from `wa-gcp-backend` (`feat/gcp-migrate-client-report`) into `wa-gcp-mcp/client_report/`.
- Expose the **8 MCP tools** in `client_report/server.py` (Port `8006`): `generate_report` (parent) + `get_performance_summary`, `get_allocation_overview`, `get_holdings_detail`, `get_market_commentary`, `get_activity_summary`, `get_planning_notes`, `render_report_pdf`.
- Add `client_report/Dockerfile` (installing `wkhtmltopdf`), `client_report/requirements.txt`, and `client_report/test_client.py`.

### Step 2 — Phase 2: `market_research` (`feat/mcp-market-research`)
- Port verified GCP logic into `wa-gcp-mcp/market_research/`.
- Expose the **5 MCP tools** in `market_research/server.py` (Port `8007`): `run_market_research` (parent) + `get_sector_overview`, `get_comps_analysis`, `generate_investment_ideas`, `export_research_docs`.
- Add `market_research/Dockerfile`, `market_research/requirements.txt`, and `market_research/test_client.py`.

### Step 3 — Phase 3: `client_impact` (`feat/mcp-client-impact`)
- Port verified GCP logic from `wa-gcp-backend` (`feat/gcp-migrate-client-impact`) into `wa-gcp-mcp/client_impact/`.
- Expose the **6 MCP tools** in `client_impact/server.py` (Port `8008`): `assess_client_impact` (parent) + `fetch_critical_events`, `analyze_event_domains`, `screen_impacted_clients`, `evaluate_client_impact`, `draft_client_emails`.
- Add `client_impact/Dockerfile`, `client_impact/requirements.txt`, and `client_impact/test_client.py`.

### Step 4 — Thin Control Plane Update in `wa-gcp-backend`
- Extract shared `_call_mcp_tool(url, tool_name, arguments)` helper into `wa-gcp-backend/mcp_client.py`.
- Configure per-module URLs (`MCP_CLIENT_REPORT_URL`, `MCP_MARKET_RESEARCH_URL`, `MCP_CLIENT_IMPACT_URL`, fallback `MCP_SERVER_URL`).
- Convert `client_report/router.py`, `market_research/router.py`, and `client_impact/router.py` into thin MCP wrappers keeping 100% of frontend REST/SSE/WebSocket contracts intact.

---

## 4. Verification Protocol (Per Module)

Before merging any `feat/mcp-*` branch:
1. **Static Audit:** 0 references to `boto3`, `dynamodb`, `strands`, `langchain`, or `GEMINI_API_KEY`.
2. **Boot & Discovery:** `python -m <module>.server` starts cleanly and `tools/list` at `POST /mcp` returns every expected tool with accurate descriptions.
3. **Contract & Error Tests (`test_client.py`):**
   - Missing client/event returns `status="needs_input"` with `question` (0 LLM calls).
   - Each granular sub-tool returns `status="ok"|"partial"` with standard envelope.
   - Parent tool writes Firestore progress (`{module}_progress/{task_id}`) and caches steps.
4. **End-to-End Check:** Calling via `wa-gcp-backend` (`assist/router.py` + `<module>/router.py`) returns the exact frontend response contract.
