---
name: nj-market-compare
description: Compare 2 to 10 New Jersey municipalities or rank counties for multifamily development using Cellect Data MCP (2020+ permits, permit-to-CO turnaround, equalized effective tax rates, 2024 US Census ACS rent/income, and Round 4 affordable housing obligations). Use when a user asks where to build in NJ or wants side-by-side municipal benchmarks.
---

# New Jersey Multifamily Market Comparison

Use the read-only `cellect-data` MCP tools to compare New Jersey municipalities or rank submarkets by statutory housing demand and permit velocity.

## Procedure

1. **Check live coverage** with `list_markets` if the user asks about states outside New Jersey.
2. **Side-by-side town comparison** (when 2–10 NJ towns are named):
   - Call `mf_pipeline_compare` (`state: "NJ"`, `municipalities: [...]`).
   - If the user also asks for 2024 US Census ACS rent, household income, or vacancy rates, supplement with `muni_benchmark` for each requested town.
3. **County or statewide Round 4 ranking** (when the user asks for rezoning/inclusionary opportunities or high-need towns):
   - Call `nj_round4_obligations` (`state: "NJ"`, optional `county`, `min_prospective_need`, `sort_by`: `"prospective_need"` | `"delivery_gap"` | `"mf_units_2020"`, `limit`).
   - Highlight towns where statutory Round 4 (2025–2035) Prospective Need significantly exceeds 2020+ multifamily permit delivery (`round4_delivery_gap > 0`).

## Output format

1. **Comparison table** with right-aligned numeric columns: Municipality, County, 2020+ Units Permitted, Median Permit-to-CO Days, Equalized Effective Tax Rate, 2024 Median Rent (when pulled), Round 4 Prospective Need, Delivery Gap, and Rent Control status.
2. **Key takeaways:** 3 concise bullet points contrasting tax load, approval speed, and Round 4 supply gap.
3. **Data provenance note:** cite public municipal, state, and 2024 US Census ACS records (`_meta.data_as_of`, zero PII, CC-BY-4.0).
