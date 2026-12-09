# Cellect Agent Plugin

Official Claude Code plugin and Gemini CLI extension for **Cellect** — starting with free, zero-PII US public real estate diligence and multifamily underwriting via the live [Cellect Data MCP server](https://www.cellect.ai/data) (`https://www.cellect.ai/api/data/mcp`).

Live across **NJ, NY, PA, CT, TX, and FL** (7,138+ municipalities) and expanding state by state.

## What's included

### Skills & Slash Commands
- **`diligence-site`** — Full municipal/parcel feasibility screen: property taxes, 2024 US Census rents & HUD FMR, 2020+ permits, zoning bulk envelopes, and environmental/deed-notice pre-screen.
- **`diligence-market`** — Single-municipality snapshot or side-by-side 2–10 municipality comparison across tax load, rents/FMR, permit velocity, rent control, and supply gap.
- **`diligence-zoning`** — Focused "what can I build here?" bulk check: by-right multifamily status, max height/stories, FAR, density (DU/acre), lot size, parking ratios, and primary ordinance links.
- **`diligence-housing`** — Statutory affordable housing obligations and delivery gaps (NJ Round 4 today; extends as additional state mandates launch).
- **`underwriting-pro-forma-mf`** — Preliminary ground-up multifamily development pro forma (development budget, stabilized NOI, property tax drag, yield-on-cost sensitivity, residual land value) seeded with live Cellect Data inputs.

### Connected MCP Server (`cellect-data`)
Streamable HTTP endpoint: `https://www.cellect.ai/api/data/mcp` (read-only, no API key required, zero PII, CC-BY-4.0).

Canonical tools:
- `markets_list`
- `markets_benchmark_get`
- `markets_compare`
- `zoning_envelopes_get`
- `environment_sites_screen`
- `housing_obligations_list`

Also exposes MCP Prompts (`diligence-*`, `underwriting-pro-forma-mf`) and MCP Resources (`cellect://markets/live`, `cellect://markets/{state}`).

## Install

### Claude Code
```bash
claude plugin install https://github.com/cellect-ai/agent-plugin
```

### Gemini CLI
```bash
gemini extensions install https://github.com/cellect-ai/agent-plugin
```

## Privacy & License
- **Zero PII:** Public municipal, state, US Census, and HUD records only — no owner names, emails, or personal contact data.
- **Plugin license:** MIT (`LICENSE`). **Public data license:** CC-BY-4.0.
- Privacy policy: https://www.cellect.ai/privacy
