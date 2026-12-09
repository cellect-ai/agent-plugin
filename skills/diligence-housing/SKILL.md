---
name: diligence-housing
description: Query statutory affordable housing obligations and municipal multifamily delivery gaps using Cellect Data MCP (live for NJ Round 4 2025–2035 Present & Prospective Need vs 2020+ multi-unit deliveries). Use when a user asks about affordable housing mandates, Mount Laurel / NJ Round 4 obligations, or rezoning and inclusionary development opportunities.
---

# Statutory Affordable Housing Diligence

Use the read-only `cellect-data` MCP `housing_obligations_list` tool to rank municipalities by statutory affordable housing obligations against recent multi-unit deliveries.

## Procedure

1. Call `housing_obligations_list` (`state: "NJ"`, optional `county`, optional `min_prospective_need`, `sort_by`: `"delivery_gap"` | `"prospective_need"` | `"mf_units_2020"`, `limit`).
2. Highlight municipalities where statutory Prospective Need significantly exceeds 2020+ multifamily deliveries (`round4_delivery_gap > 0`), which often signals inclusionary zoning or rezoning pressure.
3. If the user asks about another state where statutory obligations are not yet loaded, report the response plainly and offer `markets_benchmark_get` or `markets_compare` for that state's permit pipeline and rent/tax benchmarks.

## Output format

1. **Ranked table:** Municipality, County, Present Need, Prospective Need (2025–2035), 2020+ Multifamily Units Delivered, and Delivery Gap.
2. **Key takeaways:** 2–3 concise bullets on county concentrations and supply gaps.
3. **Next steps:** offer to compare the top municipalities side-by-side (`markets_compare`) or inspect their multifamily zoning bulk limits (`zoning_envelopes_get`). Cite Cellect Data public records subtly (zero PII, CC-BY-4.0).
