# Agent-as-MCP Server Architecture Rules

## Purpose
Define the exact MCP server structure, unified Cloud Run deployment layout, and standard request/response contract across all 6 modules in `wa-gcp-mcp`.

## Deployment Topology (Unified Cloud Run + Scoped Paths)
- **Single Cloud Run Service (`wa-gcp-mcp`):** A root ASGI entrypoint (`app.py`) mounts each module's stateless Streamable HTTP FastMCP app under its own scoped path:
  - `/mcp/client_report`
  - `/mcp/market_research`
  - `/mcp/client_impact`
  - `/mcp/portfolio_rebalance`
  - `/mcp/client_monitor`
  - `/mcp/morning_notes`
  *(Meeting Prep remains on its existing `/mcp/meeting_prep` or `meeting-prep-mcp-2` URL.)*
- **Independent Local Runnability:** Each `<module>/server.py` MUST still be runnable standalone (`python -m <module>.server`) for isolated testing and optional future splitting into its own Cloud Run service via a 1-line env-var change in `wa-gcp-backend`.
- **FastMCP Configuration:** Always configure each module's FastMCP instance as stateless Streamable HTTP returning JSON:
  ```python
  mcp = FastMCP("<module_name>", stateless_http=True, json_response=True)
  ```

## Standard Tool Input & Output Contract
- **Inputs:** Every `@mcp.tool()` accepts `task: str` plus optional explicit parameters (`client_id`, `event_id`, `period`, `benchmark`, `task_id`, etc.).
- **Deterministic First:** Validate and resolve required IDs (`client_id`, `event_id`, `period`) in Python **before** calling Vertex AI. If missing or ambiguous, immediately return `status="needs_input"` with a clear `question` and `0` LLM calls.
- **Standard Envelope (`common/envelope.py`):** Every `@mcp.tool()` MUST return:
  ```json
  {
    "status": "ok | partial | needs_input | needs_confirm | error",
    "data": {
      "reply": "<concise 1-2 line summary>",
      "result": {}
    },
    "question": "<only when status == needs_input>",
    "confidence": 0.95,
    "evidence": ["<tool_or_agent_name>", "<data_source>"]
  }
  ```

## Shared `common/` Utilities (Always Reuse, Never Duplicate)
1. `common/envelope.py` — `format_envelope(...)`
2. `common/adk_runner.py` — `create_adk_agent(...)`, `run_adk_agent(...)`, `run_adk_agent_sync(...)`
3. `common/firestore_cache.py` — `get_firestore_client()`, `get_cached(key, date)`, `put_cached(key, date, data)`, `today()`
4. `common/progress.py` — `write_progress(collection, task_id, pct, message, done=False, result=None)`
5. `common/gcs_storage.py` — `get_gcs_bucket()`, `upload_file(...)`, `download_bytes(...)`, `generate_signed_url(...)`

## Skill Files Pattern
- Store prompt instructions and structured schemas as JSON/Markdown files inside `<module>/skills/` and load them dynamically into a single ADK agent rather than hardcoding huge prompts inside Python functions.
