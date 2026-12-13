# AGENT.md — Wealth Advisory Agent-as-MCP Engineering Rules

This repository (`wa-gcp-mcp`) houses the GCP-native **Agent-as-MCP** servers for the 6 Wealth Advisory modules (`client_report`, `market_research`, `client_impact`, `portfolio_rebalance`, `client_monitor`, `morning_notes`), following the `meeting-prep-mcp-2` architecture.

---

## Non-Negotiable Architecture Rules

1. **Stateless Streamable HTTP FastMCP:**
   - Every module exposes `FastMCP("<module>", stateless_http=True, json_response=True)` at `/mcp`.
2. **Uniform Envelope (`common/envelope.py`):**
   - Every MCP tool MUST return `{status, data, question?, confidence, evidence}` with `status` in `("ok", "partial", "needs_input", "needs_confirm", "error")`.
3. **Deterministic First, LLM Second:**
   - Resolve client/event IDs and compute all financial/numerical metrics deterministically in Python *before* calling an LLM. Return `status="needs_input"` immediately if required inputs are missing.
4. **Single ADK Agent + Dynamic Skill Loading:**
   - Use **Google ADK (`google-adk`)** on **Vertex AI** (`GCP_PROJECT_ID=agentic-wealthadvisor`, `VERTEX_LOCATION=global`, `VERTEX_MODEL_ID=gemini-3.5-flash-lite`) via GCP Enterprise ADC (`GOOGLE_GENAI_USE_VERTEXAI=TRUE`).
   - Load `master_<module>.md` + only the active step's sub-skill per call. Pass previous step outputs explicitly; do NOT carry raw chat history between steps.
5. **GCP-Native Services Only (Zero AWS):**
   - **Cloud Firestore (Native Mode, `us-west1`)** for operational data, step-level caching (`common/firestore_cache.py`), and real-time progress (`{module}_progress/{task_id}`). Do NOT use BigQuery for operational reads/writes.
   - **Google Cloud Storage (GCS)** (`wa-client-reports-agentic-wealthadvisor`) for uploaded files and generated PDF/DOCX/PPTX artifacts.
   - Zero `boto3`, `botocore`, `dynamodb`, `s3`, `strands`, `langchain`, or personal `GEMINI_API_KEY`.
6. **Branch Isolation:**
   - Implement one module per branch (`feat/mcp-<module>`) and keep `common/` changes backward-compatible across all modules.
7. **Verification Before Merge:**
   - Every module must include a `test_client.py` verifying `tools/list`, every granular sub-tool, the parent tool, `needs_input` handling, step caching, and Firestore progress writes.
