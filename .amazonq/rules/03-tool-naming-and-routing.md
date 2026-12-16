# Tool Naming, Overlap Prevention & Two-Stage Routing Rules

## Purpose
Prevent LLM tool-selection hallucination across all ~53 tools exposed by the 7 Wealth Advisory modules.

## 1. Mandatory Module Prefix Convention
Every `@mcp.tool()` name MUST start with its module prefix:
- `mp_*` — Meeting Prep (existing reference module)
- `cr_*` — Client Report (`client_report`)
- `mr_*` — Market Research (`market_research`)
- `cia_*` — Client Impact Assessment (`client_impact`)
- `rebal_*` — Portfolio Rebalance (`portfolio_rebalance`)
- `mon_*` — Client Monitor (`client_monitor`)
- `mn_*` — Morning Notes (`morning_notes`)

## 2. Mandatory Tool Docstring Structure
Every `@mcp.tool()` docstring MUST explicitly include:
1. **One-line purpose** (exact output type & data source).
2. **`Use for:`** bullet(s) describing exact advisor intent.
3. **`Do NOT use for:`** bullet(s) pointing to the closest sibling tool in other modules.

### Example (DO)
```python
@mcp.tool()
async def cr_get_holdings_detail(task: str, client_id: str = "", period: str = "") -> dict:
    """
    Build the formal security-level holdings table (shares, cost basis, market value, weight, QTD return)
    from Firestore `cr_holdings` for a Client Report.

    Use for: Full position breakdown tables, cost basis, or security-level report sections.
    Do NOT use for: Pre-meeting trend analysis or directional momentum (use `mp_get_holding_trends`).
    """
```

## 3. Known Overlap Boundaries to Respect
- **Holdings:** `cr_get_holdings_detail` = formal position table (`cr_holdings`); `mp_get_holding_trends` = pre-meeting directional trends.
- **Activity:** `cr_get_activity_summary` = financial transactions (`cr_transactions`: trades, dividends, TLH, fees); `mp_get_recent_activity` = CRM calls, emails, and meetings.
- **Drift / Allocation:** `cr_get_allocation_overview` = report breakdown + charts; `rebal_analyze_portfolio_drift` = drift calculation for generating trades; `mp_get_allocation_drift_insights` = meeting talking points.
- **Market News / Commentary:** `cr_get_market_commentary` = 3-paragraph quarterly report narrative; `cia_fetch_critical_events` = high-severity shock events (Perplexity); `mr_get_sector_overview` = deep research primer; `mn_summarize_sector_news` = daily morning briefing.
- **Document Export:** `cr_render_report_pdf` = Client Report PDF (`wkhtmltopdf`); `mr_export_research_docs` = Market Research `.docx`/`.pptx`.

## 4. Two-Stage Routing Contract (`wa-gcp-backend/assist/router.py`)
- **Direct Module UI Routes (`<module>/router.py`):** Call the specific MCP tool directly over `/mcp/<module>` without LLM routing.
- **Global Chat (`POST /assist/chat`):**
  - **Stage 1:** `_classify_intent()` classifies user message into 1–2 modules (`meeting_prep`, `client_report`, `market_research`, `client_impact`, `portfolio_rebalance`, `client_monitor`, `morning_notes`, `unknown`).
  - **Stage 2:** Connects ONLY to the selected module's `/mcp/<module>` endpoint (loading ~5–13 tools, never all 53) and invokes either a granular sub-tool or the parent tool.
