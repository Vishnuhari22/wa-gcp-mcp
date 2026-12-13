# Wealth Advisory — Agent-as-MCP Platform (`wa-gcp-mcp`)

GCP-native **Agent-as-MCP** server monorepo for the Wealth Advisory platform.  
Each module exposes **stateless Streamable HTTP MCP tools** (`/mcp`) powered by **Google ADK + Vertex AI**, **Cloud Firestore**, and **Google Cloud Storage**, following the `meeting-prep-mcp-2` reference architecture.

---

## How `wa-gcp-backend` Connects (Zero Coupling)

`wa-gcp-backend` connects to `wa-gcp-mcp` purely over **Streamable HTTP JSON-RPC 2.0** (`POST /mcp`) using a single environment variable:

```bash
MCP_SERVER_URL=https://<wa-gcp-mcp-cloud-run-url>/mcp
```

No git submodules, no shared Python package installs, and no code coupling between repos. You can deploy `wa-gcp-mcp` either as **one unified Cloud Run service** (`gateway_server.py`) or **independent per-module Cloud Run services**.

---

## Repository Structure

```text
wa-gcp-mcp/
├── README.md
├── AGENT.md                     # Agent-as-MCP engineering rules for all 6 modules
├── .env.example
├── requirements.txt
├── common/                      # Shared ADK runner, standard envelope, Firestore cache & progress, GCS
├── client_report/               # Phase 1 — Port 8006 (generate_report + 7 sub-tools)
├── market_research/             # Phase 2 — Port 8007 (run_market_research + 4 sub-tools)
├── client_impact/               # Phase 3 — Port 8008 (assess_client_impact + 6 sub-tools)
├── portfolio_rebalance/         # Phase 4 — Port 8009 (run_rebalancing + 7 sub-tools)
├── client_monitor/              # Phase 5 — Port 8010 (run_client_monitor + 8 sub-tools)
└── morning_notes/               # Phase 6 — Port 8011 (generate_morning_notes + 3 sub-tools)
```

---

## Standard Tool Contract (Every Module)

Every MCP tool accepts a natural-language `task: str` (plus optional explicit IDs like `client_id`, `event_id`, `task_id`) and returns the standard **Agent Design Guide** envelope:

```json
{
  "status": "ok | partial | needs_input | needs_confirm | error",
  "data": { "reply": "<concise summary>", "result": {} },
  "question": "<present when status == needs_input>",
  "confidence": 0.95,
  "evidence": ["<agent>", "<data-source>"]
}
```

---

## Branching Workflow

- `main`: Shared `common/` layer + completed/verified modules
- One feature branch per module:
  - `feat/mcp-client-report`
  - `feat/mcp-market-research`
  - `feat/mcp-client-impact`
  - `feat/mcp-portfolio-rebalance`
  - `feat/mcp-client-monitor`
  - `feat/mcp-morning-notes`
