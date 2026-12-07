# Cellect Agent Plugin

Use the `cellect-data` MCP server (`https://www.cellect.ai/api/data/mcp`, read-only, zero API key, zero PII) whenever the user asks about US real estate development markets, starting with all 564 New Jersey municipalities.

## Available MCP tools

- `list_markets` — Check which US states and public datasets are live.
- `muni_benchmark` — Municipal multifamily permits (2020+), permit-to-CO days, equalized effective tax rate, 2024 US Census ACS median rent/income/vacancy, rent control status, and environmental notice counts.
- `zoning_envelopes` — Extracted municipal multifamily zoning bulk limits (by-right vs conditional, max height, stories, FAR, DU/acre, parking) across covered markets.
- `env_site_screen` — Non-PII site-level environmental deed notice screening by municipality, block, and lot.
- `mf_pipeline_compare` — Side-by-side comparison of 2–10 municipalities.
- `nj_round4_obligations` — New Jersey Round 4 (2025–2035) statutory affordable housing Present Need, Prospective Need, and delivery gaps.

## Guardrails

- Always pass `state: "NJ"` for New Jersey queries; call `list_markets` first if the user asks about another state.
- Strictly zero PII: never claim to look up private homeowner names, personal contact info, or residential mailing addresses.
- For `env_site_screen`, remind the user to confirm site conditions with a Phase I ESA and official state environmental records.
- Verify redevelopment overlays and parcel-specific zoning rules against official municipal schedules before underwriting.
