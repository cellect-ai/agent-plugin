---
name: nj-site-screen
description: Screen a New Jersey development site or municipality for zoning bulk limits, equalized property taxes, 2024 Census rent benchmarks, multifamily permit velocity, and environmental deed notices using Cellect Data MCP. Use when a user asks to evaluate a NJ parcel, block/lot, zoning district, or infill site.
---

# New Jersey Site Feasibility Screen

Use the read-only `cellect-data` MCP tools to produce a structured, zero-PII feasibility screen for a New Jersey municipality or specific Block/Lot.

## Procedure

1. **Pull municipal context** with `muni_benchmark` (`state: "NJ"`, `municipality`, optional `county` if the town name is shared across NJ counties such as Union Township, Ocean Township, or Washington Township).
2. **Pull zoning bulk limits** with `zoning_envelopes` (`state: "NJ"`, `municipality`, optional `zone_code` or `multifamily_only: true`).
   - Report whether multifamily is **by right** or **conditional**, plus `max_height_ft`, `max_stories`, `max_far`, `max_du_per_acre`, `min_lot_sqft`, and `parking_per_unit`.
   - If the municipality has `envelope_count: 0`, state plainly that structured bulk envelopes are not yet extracted for that town and point to any official municipal zoning URL returned by the tool.
3. **Run site environmental screen** (when Block and Lot are provided) with `env_site_screen` (`state: "NJ"`, `municipality`, `block`, `lot`).
   - Report exact lot-level deed notice hits (`has_njdep_deed_notice`, `site_deed_notices`) alongside the municipality's total deed notice count.
   - Always note that this is a non-PII public deed notice screen only and does not replace a Phase I ESA or adjacent-parcel check.

## Output format

Return a concise, scannable brief with four parts:
1. **Market snapshot:** 2020+ multifamily units permitted, median permit-to-CO days, equalized effective tax rate (and equalization ratio), 2024 median gross rent, median household income, and rent-control / new-construction exemption flag.
2. **Zoning envelope table:** matching districts with by-right status, height, stories, FAR, density, and parking.
3. **Site environmental screen:** exact Block/Lot result (or prompt the user for Block & Lot if omitted).
4. **Underwriting caveats:** verify redevelopment overlays against official municipal schedules and confirm environmental status via Phase I ESA.
