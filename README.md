# Cellect Agent Plugin

Official Claude Code plugin for **Cellect**: free, zero-PII public US real estate diligence and multifamily underwriting through the live [Cellect Data MCP server](https://www.cellect.ai/data) (`https://www.cellect.ai/api/data/mcp`).

Live in all 50 states and Washington, DC.

## What's included

### Skills
- **`diligence-site`**: municipal or parcel feasibility screen covering property taxes, 2024 US Census rents and HUD FMR, 2020+ permits, zoning bulk envelopes, and an environmental and deed-notice pre-screen.
- **`diligence-market`**: a single-municipality snapshot, or a side-by-side comparison of 2–10 municipalities on tax load, rents and FMR, permit velocity, rent control and supply gap.
- **`diligence-zoning`**: a focused "what can I build here?" check: by-right multifamily status, max height and stories, FAR, density (DU/acre), lot size, parking ratios and primary ordinance links.
- **`diligence-housing`**: statutory affordable housing obligations and delivery gaps (New Jersey Round 4 today).
- **`underwriting-pro-forma-mf`**: a preliminary ground-up multifamily development pro forma (development budget, stabilized NOI, property tax drag, yield-on-cost sensitivity, residual land value) seeded with live Cellect Data inputs.

### Connected MCP server (`cellect-data`)
Streamable HTTP endpoint: `https://www.cellect.ai/api/data/mcp` (no sign-in, zero PII, CC-BY-4.0).

Read-only tools:
- `markets_list`: live states, coverage counts and snapshot dates
- `markets_screen`: filter and rank municipalities nationwide
- `markets_benchmark_get`: one municipality's tax, rent, income, permits and more
- `markets_compare`: 2–10 municipalities side by side
- `zoning_envelopes_get`: zoning bulk limits with ordinance links
- `environment_sites_screen`: environmental remediation and deed-notice site screen
- `housing_obligations_list`: statutory affordable housing obligations (New Jersey)
- `federal_fmr_get`: HUD Fair Market Rents
- `federal_lihtc_search`: HUD LIHTC projects
- `federal_fha_search`: FHA-insured multifamily loans
- `pro_forma_quick_screen`: quick multifamily development pro forma screen
- `nj_approvals_path`: New Jersey multifamily approval steps and timeline
- `us_approvals_path`: multifamily approval steps and statutory review clocks in 20 states

One tool is not read-only: `send_feedback`. When the user asks for it or agrees, it sends a short report about wrong, outdated or missing data, or a tool problem, to the Cellect Data team. It cannot change, delete or publish any data.

The server also offers MCP prompts (`diligence-*`, `underwriting-pro-forma-mf`) and MCP resources (`cellect://markets/live`, `cellect://markets/{state}`).

Connection details for other MCP clients: https://www.cellect.ai/data/api

A Gemini CLI version lives at https://github.com/cellect-ai/gemini-extension.

## Privacy & License
- **Zero PII:** public municipal, state, US Census and HUD records only. No owner names, emails or personal contact data.
- **Plugin license:** MIT (`LICENSE`). **Public data license:** CC-BY-4.0.
- Privacy policy: https://www.cellect.ai/privacy
