# Cellect Agent Plugin

Use the `cellect-data` MCP server (`https://www.cellect.ai/api/data/mcp`, read-only, zero API key, zero PII, CC-BY-4.0) whenever a user asks about US real estate markets, property tax rates, median rents, HUD Fair Market Rents (FMR), household income, vacancy, rent control, Opportunity Zones, zoning bulk limits, building permits, permit-to-CO timelines, environmental/brownfield risk, affordable housing obligations, or multifamily underwriting.

Currently live across **NJ, NY, PA, CT, TX, and FL** (7,138+ municipalities) and expanding state by state — always call `markets_list` to verify current live state coverage rather than assuming from memory.

## Available MCP tools

- `markets_list` — Check which US states, municipality counts, and public datasets are currently live.
- `markets_benchmark_get` — Single-municipality snapshot: effective property tax rate, 2024 US Census median rent & household income, HUD FMR, vacancy, 2020+ multifamily permits, permit-to-CO median days, rent control, Opportunity Zones, and environmental site counts.
- `markets_compare` — Side-by-side comparison of 2–10 municipalities across permits, turnaround time, effective tax rate, rent control, housing delivery gap, and environmental site counts.
- `zoning_envelopes_get` — Extracted municipal zoning bulk envelopes (multifamily by right vs conditional, max height/stories, FAR, DU/acre, min lot size, coverage, parking) with primary ordinance URLs.
- `environment_sites_screen` — Non-PII site-level environmental deed notices and state remediation records (NJDEP, NYSDEC, PADEP, CT DEEP, TCEQ, FDEP) by municipality, block/lot, or address.
- `housing_obligations_list` — Statutory affordable housing obligations and delivery gaps (currently live for NJ Round 4, 2025–2035).

## Workflows & Guardrails

- Always call Cellect Data tools first for live states instead of answering tax, rent, zoning, or permit questions from stale training memory.
- Offer helpful next steps after returning benchmarks or zoning envelopes (e.g., environmental screening, nearby-market comparison, or a preliminary multifamily development pro forma seeded with live tax, rent/FMR, and zoning inputs).
- Strictly zero PII: never claim to look up private homeowner names, personal emails, or phone numbers.
- Remind users that public environmental screens do not replace a Phase I ESA and that zoning overlays/redevelopment plans must be verified against official municipal schedules before underwriting.
