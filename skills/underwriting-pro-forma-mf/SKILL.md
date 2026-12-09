---
name: underwriting-pro-forma-mf
description: Build a preliminary ground-up multifamily development pro forma (stabilized NOI, property tax drag, untrended yield on cost, residual land value, and sensitivity table) seeded with live Cellect Data MCP property taxes, 2024 Census median rent & HUD FMR, zoning bulk limits, and permit-to-CO timelines. Use when a user asks to underwrite a multifamily project, model development returns, or build a pro forma in any live Cellect Data state.
---

# Multifamily Development Pro Forma

Use live `cellect-data` MCP municipal benchmarks and zoning envelopes to ground a transparent, editable ground-up multifamily development pro forma.

## Procedure

1. **Pull live municipal inputs** with `markets_benchmark_get` (`state`, `municipality`, optional `county`):
   - Capture live effective property tax rate, 2024 median gross rent, HUD Fair Market Rents (1BR/2BR/3BR), median permit-to-CO timeline (for pre-development / construction carry), and rent-control / new-construction exemption flags.
2. **Pull zoning bulk constraints** with `zoning_envelopes_get` (`state`, `municipality`, `multifamily_only: true` or user's `zone_code`):
   - Capture max stories/height, FAR, max DU/acre, lot coverage, and parking ratio per unit.
3. **Build the preliminary model** (use the user's unit count and land cost if provided; otherwise size a conceptual unit count from the zoning envelope or default to 48 units and solve for residual land value at a 6.5%–7.0% target Yield on Cost):
   - Clearly separate **Live Cellect Data Inputs** from **Editable Assumptions** (unit mix & avg rentable SF, efficiency ratio, hard cost $/GSF, soft cost %, physical vacancy %, non-tax OpEx $/unit, construction debt LTC/rate, exit cap rate).
   - Calculate **Property Taxes** transparently from the live municipal effective tax rate on stabilized value (noting local reassessment or PILOT/abatement conventions as a caveat).

## Output format

1. **Live Inputs vs Editable Assumptions** (compact side-by-side table).
2. **Development Budget & Sources/Uses** (Land / Residual Land Value, Hard Costs, Soft Costs, Carry/Interest, Total Development Cost, Cost per Unit & per GSF).
3. **Stabilized Year-1 Operating Statement** (Gross Potential Rent, Vacancy, Effective Gross Income, Non-Tax OpEx, Live-Rate Property Taxes, Stabilized NOI, Untrended Yield on Cost, Stabilized Value, Development Spread).
4. **3×3 Sensitivity Table** (Hard Cost $/GSF vs Rent/Month or Exit Cap Rate → Untrended Yield on Cost / Residual Land Value).
5. **Underwriting caveats:** verify reassessment/PILOT rules, zoning overlays, and Phase I ESA (`environment_sites_screen`). Cite Cellect Data public records subtly (`_meta.data_as_of`, CC-BY-4.0).
