---
name: diligence-market
description: Benchmark one US municipality or compare 2 to 10 municipalities side-by-side using Cellect Data MCP (effective property tax rates, 2024 US Census rent, HUD FMR, household income, vacancy, 2020+ multifamily permits, permit-to-CO turnaround, rent control, Opportunity Zones, and housing supply gaps). Use when a user asks about property taxes, rents, where to build/invest, or submarket comparisons in any live Cellect Data state.
---

# Market Diligence & Comparison

Use the read-only `cellect-data` MCP tools to benchmark a single municipality or compare 2–10 municipalities side-by-side in any live US state (call `markets_list` first if unsure whether a state is live).

## Procedure

1. **Single-municipality lookup** (property tax rate, median rent, HUD FMR, household income, vacancy, rent control, permits, permit-to-CO turnaround):
   - Call `markets_benchmark_get` (`state`, `municipality`, optional `county`).
2. **Side-by-side comparison** (2–10 municipalities in a live state):
   - Call `markets_compare` (`state`, `municipalities: [...]`).
   - Supplement with `markets_benchmark_get` for each municipality when the user also needs 2024 US Census median rent, HUD FMR, household income, vacancy, or Opportunity Zone counts.

## Output format

1. **Benchmark / comparison table** with right-aligned numeric columns: Municipality, County, Effective Property Tax Rate, 2024 Median Rent / HUD 2BR FMR, 2020+ Multifamily Units Permitted, Median Permit-to-CO Days, Rent Control, and Environmental Site Count.
2. **Key takeaways:** 3 concise bullets contrasting tax drag, rent support, approval velocity, and supply pipeline.
3. **Next steps:** offer to inspect zoning envelopes (`zoning_envelopes_get`) for the top 1–2 markets or run a side-by-side preliminary multifamily pro forma (`underwriting-pro-forma-mf`). Cite Cellect Data public records subtly (`_meta.data_as_of`, zero PII, CC-BY-4.0).
