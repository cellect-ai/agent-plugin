# Cellect Agent Plugin

Official agent plugin for **Cellect AI** — bringing free, read-only, zero-PII US real estate development public records (`Cellect Data`) to Claude, Claude Code, Gemini CLI, and MCP-compatible agents, with future expansion for interactive `Cellect Fi` developer workflows.

## What's included

- **Remote MCP Server (`cellect-data`):** Streamable HTTP MCP at `https://www.cellect.ai/api/data/mcp` (no API key, no sign-in, strictly zero PII).
  - `list_markets` — Live US state markets and dataset coverage (starting with all 564 New Jersey municipalities).
  - `muni_benchmark` — 2020+ multifamily permits, permit-to-CO days, equalized effective tax rates, 2024 US Census ACS rent/income/vacancy benchmarks, rent control flags, and environmental notice counts.
  - `zoning_envelopes` — Extracted municipal multifamily zoning bulk envelopes (by-right status, max height, stories, FAR, density, parking) across 15 covered NJ markets (235 districts).
  - `env_site_screen` — Non-PII lot-level environmental deed notice screening by municipality, block, and lot.
  - `mf_pipeline_compare` — Side-by-side comparison across 2–10 municipalities.
  - `nj_round4_obligations` — NJ Round 4 (2025–2035) statutory affordable housing Present Need, Prospective Need, and delivery gaps.
- **Agent Skills (`skills/`):**
  - `nj-site-screen` — Structured New Jersey site and zoning feasibility screen.
  - `nj-market-compare` — Side-by-side New Jersey multifamily market comparison and Round 4 gap ranking.

## Install

### Claude Code / Claude Plugins
Install directly in Claude Code or via the Claude Plugin Directory:

```text
/plugin install cellect --marketplace cellect-ai/agent-plugin
```

### Gemini CLI Extension
```bash
gemini extensions install https://github.com/cellect-ai/agent-plugin
```

### Direct Streamable HTTP MCP (Claude, ChatGPT, Grok, Cursor, VS Code)
Connect directly to:

```text
https://www.cellect.ai/api/data/mcp
```

- **Auth:** None (public read-only)
- **Official MCP Registry:** `ai.cellect/data`
- **Public web reference tables & GET JSON:** `https://www.cellect.ai/data/nj`

## Privacy & Data Scope

- Strictly **zero PII**: contains no property owner names, mailing addresses, phone numbers, email addresses, or private tenant records.
- Compiled from public municipal, state, and federal real estate records (CC-BY-4.0).
- Support: [www.cellect.ai/contact](https://www.cellect.ai/contact) · Privacy: [www.cellect.ai/privacy](https://www.cellect.ai/privacy) · Terms: [www.cellect.ai/terms](https://www.cellect.ai/terms)
