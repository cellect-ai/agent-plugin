---
name: diligence-site
description: Run a multi-state US real estate site feasibility screen using Cellect Data MCP (property tax rate, 2024 US Census rent & HUD FMR, household income, 2020+ multifamily permits, permit-to-CO velocity, zoning bulk envelopes, and environmental/brownfield remediation screening). Use when a user asks to evaluate a development site, parcel, block/lot, address, or municipality in any live Cellect Data state.
---

# Site Feasibility Diligence

Use the read-only `cellect-data` MCP tools to produce a structured, zero-PII site diligence screen for any live US municipality (call `markets_list` first if unsure whether the user's state is live).

## Procedure

1. **Confirm state coverage** if needed with `markets_list`.
2. **Pull municipal market benchmark** with `markets_benchmark_get` (`state`, `municipality`, optional `county` when a town name repeats within a state).
3. **Pull zoning bulk envelopes** with `zoning_envelopes_get` (`state`, `municipality`, optional `zone_code` or `multifamily_only: true`).
   - Report multifamily by-right vs conditional status, `max_height_ft`, `max_stories`, `max_far`, `max_du_per_acre`, `min_lot_sqft`, lot coverage, and parking ratio.
   - If `envelope_count` is `0`, state plainly that structured envelopes are not yet extracted for that town and include any official municipal zoning URL returned.
4. **Run environmental pre-screen** with `environment_sites_screen` (`state`, `municipality`, optional `block` + `lot` for NJ or `address` filter for other live states).
   - Report exact parcel/address hits alongside total municipal remediation/deed-notice counts.
   - Remind the user that public deed-notice and remediation records do not replace a Phase I ESA or adjacent-parcel check.

## Output format

Return a crisp 4-part brief:
1. **Market snapshot:** effective property tax rate, 2024 median rent & HUD FMR, household income, vacancy, 2020+ multifamily permits, permit-to-CO median days, and rent-control / Opportunity Zone flags.
2. **Zoning envelope table:** matching districts with by-right status, height, stories, FAR, density, and parking.
3. **Environmental pre-screen:** exact lot/address hits and municipal context.
4. **Next steps & caveats:** verify redevelopment overlays against official municipal schedules; offer to compare nearby towns (`markets_compare`) or build a preliminary multifamily pro forma (`underwriting-pro-forma-mf`) using these live tax, rent, and zoning inputs. Cite Cellect Data public records subtly (`_meta.data_as_of`, CC-BY-4.0).
