---
name: diligence-zoning
description: Check municipal zoning dimensional bulk envelopes and by-right multifamily permissions using Cellect Data MCP (max height, stories, FAR, density DU/acre, min lot size, lot coverage, parking ratios, and primary municipal ordinance URLs). Use when a user asks "what can I build on this lot?", zoning rules, height/FAR/density limits, or parking requirements in a live Cellect Data state.
---

# Zoning Bulk & By-Right Diligence

Use the read-only `cellect-data` MCP `zoning_envelopes_get` tool to check dimensional bulk limits and by-right multifamily permissions across live US markets (call `markets_list` first if unsure whether a state is live).

## Procedure

1. Call `zoning_envelopes_get` (`state`, `municipality`, optional `zone_code`, optional `multifamily_only: true`).
2. If the user asks about a specific zone code, filter by `zone_code`; if they are screening for multifamily feasibility without a zone code, set `multifamily_only: true` first.
3. If `envelope_count` is `0`, state clearly that structured bulk envelopes are not yet extracted for that municipality and surface any official municipal zoning URL returned.

## Output format

1. **Zoning bulk table:** Zone Code, Multifamily By-Right / Conditional, Max Height (ft / stories), Max FAR, Max Density (DU/acre), Min Lot Size (sq ft), Max Coverage, Parking Ratio, and Primary Ordinance URL.
2. **Next steps & caveats:** note that redevelopment plans, overlay districts, and variances must be verified against official municipal schedules; offer to pull live property tax rates and rents (`markets_benchmark_get`) or size a preliminary multifamily pro forma (`underwriting-pro-forma-mf`) from these bulk limits.
