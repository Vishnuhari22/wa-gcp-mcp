# GCP Stack & Compliance Constraints (CRITICAL)

## Purpose
Ensure all code generated for `wa-gcp-mcp` uses **GCP-native services exclusively** and matches the verified Enterprise GCP project configuration. Never generate AWS SDKs, legacy AI frameworks, or unverified model IDs.

## Verified GCP Environment
- **Project ID:** `agentic-wealthadvisor`
- **Primary Region (Firestore, GCS, Cloud Run):** `us-west1`
- **Vertex AI Location:** `global`
- **Vertex AI Model ID:** `gemini-3.5-flash-lite`
  - **DO NOT** default to `gemini-2.5-flash` (returns `404 NOT_FOUND` in this project).
- **Vertex AI Auth:** `GOOGLE_GENAI_USE_VERTEXAI=TRUE` using Application Default Credentials (ADC) only.
- **Cloud Firestore:** `(default)` database in Native Mode (`us-west1`).
- **Cloud Storage (GCS) Bucket:** `wa-client-reports-agentic-wealthadvisor` (`us-west1`).

## Mandatory Rules
1. **Google ADK Only:** Use `google-adk` (`LlmAgent`, `Runner`, `InMemorySessionService`) via `common/adk_runner.py`.
2. **Thread-Safe & Event-Loop-Safe ADK Calls:** Always create a fresh `InMemorySessionService` per invocation. If synchronous code calls an async ADK runner while an event loop is already running (e.g., FastAPI / FastMCP), dispatch it to a worker thread (`ThreadPoolExecutor` / `asyncio.to_thread`).
3. **Cloud Firestore for Operational State:** Use Cloud Firestore for operational reads/writes, step-level caching (`common/firestore_cache.py`), and live progress tracking (`{module}_progress/{task_id}`).
   - **DO NOT** use BigQuery for operational data, caching, or progress tracking.
4. **GCS for Binary Artifacts:** Store all uploaded files and generated PDF/DOCX/PPTX reports in GCS via `common/gcs_storage.py`. Never assume local disk persists across Cloud Run requests.
5. **Deterministic Math in Python:** Always compute financial calculations (TWR, drift, concentration, loss scenarios, severity thresholds) in pure Python. Never ask the LLM to compute numbers.

## Forbidden Imports & Patterns (Zero Tolerance)
- **NEVER** import or use: `boto3`, `botocore`, `dynamodb`, `s3`, `ses`, `strands`, `langchain`, `langchain_google_vertexai`, `google.generativeai`.
- **NEVER** require `GEMINI_API_KEY` (use Vertex AI ADC).
- **NEVER** commit `.env` or `*credentials*.json` / `*service-account*.json`. (Module `skills/*.json` and `data/*.json` ARE intentionally tracked.)
- **Dependency Pin Safety:** Keep `fastapi>=0.133.0,<1.0.0`, `google-api-python-client>=2.157.0`, and `cryptography<48,>=46.0.0` to avoid `google-adk` and `pyopenssl` conflicts.
