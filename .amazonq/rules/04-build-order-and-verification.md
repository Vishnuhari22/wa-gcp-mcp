# Implementation Order & Verification Checklist

## Purpose
Guide step-by-step coding of `wa-gcp-mcp` and its matching `wa-gcp-backend` registry/composer wiring. All 7 modules are already migrated to GCP on `wa-gcp-backend/main` and serve as the exact reference codebase.

> **Detailed Reference Spec:** Always refer to `docs/53_TOOL_IMPLEMENTATION_PLAN.md` for the full 53-tool contract matrix (`input_schema`, `output_schema`, `subsumes`, `contained_in`, `latency_tier`, `Do NOT use for`), copy-paste `registry/catalog/<module>.json` template, and `composer/executor.py` multi-MCP URL resolver.

## Exact Build Sequence

### Step 0 — Shared Foundation (`common/` on `main`)
Implement these 5 files first:
1. `common/envelope.py` — `format_envelope(status, reply, result_data=None, question=None, confidence=0.95, evidence=None, extra=None)`
2. `common/adk_runner.py` — Vertex AI ADK agent factory + `run_adk_agent` (async) + `run_adk_agent_sync` (event-loop-safe worker thread fallback)
3. `common/firestore_cache.py` — `get_firestore_client()`, `get_cached(key, date)`, `put_cached(key, date, data)`, `today()`
4. `common/progress.py` — `write_progress(collection, task_id, pct, message, done=False, result=None)`
5. `common/gcs_storage.py` — `get_gcs_bucket()`, `upload_file(...)`, `download_bytes(...)`, `generate_signed_url(...)`

### Step 1 — Wave 1 Modules (One Feature Branch Per Module)
For each module, port verified GCP logic from `wa-gcp-backend/main`, build `<module>/server.py` + `<module>/test_client.py`, AND generate its matching `registry_catalog/<module>.json` (matching `wa-gcp-backend/registry/schemas.py` `ToolEntry`):
1. **`client_report` (`feat/mcp-client-report`):** 8 `cr_*` tools (`/mcp/client_report`).
2. **`market_research` (`feat/mcp-market-research`):** 5 `mr_*` tools (`/mcp/market_research`).
3. **`client_impact` (`feat/mcp-client-impact`):** 6 `cia_*` tools (`/mcp/client_impact`).

### Step 2 — Unified ASGI Server (`app.py` + `Dockerfile`)
- Mount each module's FastMCP Streamable HTTP app at `/mcp/<module>` inside root `app.py` with `GET /health`.
- Create a single root `Dockerfile` (including `wkhtmltopdf`) for 1 unified Cloud Run service (`wa-gcp-mcp`).

### Step 3 — Wave 2 Modules (One Branch Per Module)
Port from `wa-gcp-backend/main` (removing any remaining `strands` imports in `portfolio_rebalance` if present):
1. **`portfolio_rebalance` (`feat/mcp-portfolio-rebalance`):** 8 `rebal_*` tools (`/mcp/portfolio_rebalance`).
2. **`client_monitor` (`feat/mcp-client-monitor`):** 9 `mon_*` tools (`/mcp/client_monitor`).
3. **`morning_notes` (`feat/mcp-morning-notes`):** 4 `mn_*` tools (`/mcp/morning_notes`).

### Step 4 — Thin Control Plane & Registry Wiring (`wa-gcp-backend`)
1. Copy the 6 `<module>.json` catalog files into `wa-gcp-backend/registry/catalog/`.
2. Update `wa-gcp-backend/composer/executor.py` to resolve each `mcp_tool`'s URL from its catalog entry's `mcp_url_env` / `mcp_path` (fallback `MCP_BASE_URL/mcp/<module>`).
3. Add shared `mcp_client.py` and convert `<module>/router.py` into thin MCP wrappers keeping 100% of frontend REST/SSE/WS contracts intact.

## Mandatory Per-Module Verification Before Merging
1. **Static Audit:** 0 matches for `boto3`, `dynamodb`, `strands`, `langchain`, `GEMINI_API_KEY`.
2. **Syntax Check:** `python -m compileall <module>/ common/`.
3. **MCP Discovery Test:** Boot server and verify `tools/list` returns all expected `prefix_*` tools with `USE THIS when / Do NOT use for` docstrings and typed input schemas.
4. **Registry Validation:** Verify `<module>.json` parses cleanly against `ToolEntry` (`wa-gcp-backend/registry/schemas.py`) with accurate `subsumes` and `contained_in`.
5. **Contract Tests (`test_client.py`):**
   - Missing required IDs return `status="needs_input"` with `question` (0 LLM calls).
   - Every granular sub-tool returns valid standard envelope (`status`, `data.reply`, `data.result`, `confidence`, `evidence`).
   - Parent tool writes Firestore progress (`{module}_progress/{task_id}`) and caches steps.
