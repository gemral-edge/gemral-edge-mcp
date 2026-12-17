# Gemral Edge MCP server

Remote MCP server for Gemral Edge: point-in-time institutional datasets across Feed 1 (U.S. federal contracts, congressional and insider trades, lobbying, regulatory publications) and Feed 2 (AI-infrastructure physical footprint, including daily U.S. balancing-authority electricity generation/demand balances and bilateral transmission interchange across 349 directed corridors, 60+ active balancing authorities, and 13 grid regions, plus daily U.S. nuclear plant capacity and outage status across 61 plants from U.S. federal energy and electricity statistics, 2018-01 to 2026-12, and monthly Western U.S. hydroelectric and cooling-water reservoir storage across 335 stations in 12 Western states and 9 HUC2 river basins from U.S. federal water-resources and reservoir statistics, 2018-01 to 2026-11), for funds and AI assistants.

The server is hosted. This repository holds its public metadata (`server.json` for the official MCP Registry), connection instructions, and a small zero-dependency stdio proxy (`proxy.mjs`) for clients that only run local servers. The proxy forwards every request to the hosted server; it contains no data and no server code.

- Every record is tied to the company and ticker that were valid on the day it became public.
- Publication lags are applied, so the data can be joined without look-ahead.
- Each record type ships only after a sampled accuracy check against the original public documents (95% minimum).
- Delisted and acquired companies stay in the history under the ticker they had at the time.
- Data comes only from public sources and contains no material non-public information.
- Delivered as Parquet files, a REST API and an MCP server for AI assistants.
- For AI-infrastructure companies we also track data-center sites, air permits, permitted backup-generator MW, substations, grid demand, equipment imports, capex and satellite measurements.

Known limits worth reading before you rely on the data:

- Roughly half of events on delisted tickers have historical prices; results on delisted names can be biased upward by survivorship.
- Permitted backup-generator MW is an upper bound on on-site backup capacity, not IT load; we do not convert it.
- Imports are industry context by product code and origin country, not company-level shipments.
- Daily balancing-authority generation and interchange rows are regional grid-operator aggregates rather than company-level plant output and are not directly linked to listed equities; utility-scale battery storage, pumped-storage hydro split, geothermal, other storage, and integrated-battery solar/wind splits begin 1 July 2024 (53,685 rows from July 2024 onward vs 138,826 rows from July 2018 through June 2024 under the earlier combined-hydro/wind/solar schema, where mwh_pumped_storage, mwh_battery_storage, mwh_other_storage, and mwh_geothermal are null before 1 July 2024); 191,999 historical backfill rows (is_backfill = true) carry conservative point-in-time timestamps derived as the maximum observed UTC hour-ending timestamp plus each authority's empirically measured reporting lag (36 to 264 hours) rather than live observation timestamps.
- Monthly reservoir storage rows cover 335 telemetry stations across 12 Western U.S. states (concentrated in the Pacific Northwest, Missouri, Upper/Lower Colorado, Great Basin, and California HUC2 basins) and carry geographic basin/state keys rather than direct company ticker or physical site joins; historical rows (is_backfill = true, covering 2018-01 through 2026-10) carry a conservative month-end-plus-15-days (12:00 America/New_York) publication timestamp rather than the exact intraday telemetry release hour, while forward monthly runs (2026-11 onward) record first-seen ingestion timestamps.

## Quickstart (<= 90 seconds)

Evaluate institutional **Feed 1** (U.S. federal contracts, congressional & insider disclosures, lobbying) and **Feed 2** (AI-infrastructure physical footprint) directly:

1. **Preview real sample rows:** https://www.gemral.com/edge/data-preview?utm_source=edge_mcp&utm_medium=directory&utm_campaign=s8_1214_mcp_v130
2. **Sign up & connect in 1 click:** https://www.gemral.com/signup?utm_source=edge_mcp&utm_medium=directory&utm_campaign=s8_1214_mcp_v130
3. **Interactive connector & setup guide:** https://www.gemral.com/edge/connect?utm_source=edge_mcp&utm_medium=directory&utm_campaign=s8_1214_mcp_v130
4. **Connect your AI client** to `https://mcp.gemral.com/mcp` (via OAuth or `Authorization: Bearer <key>`).

> Institutional fund licenses (full history Parquet + API) are quoted on request after trial — see https://www.gemral.com/edge/api?utm_source=mcp_directory&utm_medium=r5_fund_first for technical docs.

## Connect

- **One-click connect & setup:** https://www.gemral.com/edge/connect?utm_source=edge_mcp&utm_medium=directory&utm_campaign=s8_1214_mcp_v130
- **Server URL (streamable HTTP):** `https://mcp.gemral.com/mcp`
- **Auth:** OAuth (clients that support MCP authorization discover it automatically) or an API key sent as `Authorization: Bearer <key>`.
- **Data preview:** https://www.gemral.com/edge/data-preview?utm_source=edge_mcp&utm_medium=directory&utm_campaign=s8_1214_mcp_v130
- **Get started / sign up:** https://www.gemral.com/signup?utm_source=edge_mcp&utm_medium=directory&utm_campaign=s8_1214_mcp_v130
- **Plans & questions:** https://www.gemral.com/edge/pricing · support@gemral.com

Claude (custom connector) or ChatGPT (connector): add the server URL above and sign in when prompted.

Cursor, Windsurf and other clients that take a JSON config:

```json
{
  "mcpServers": {
    "gemral-edge": {
      "url": "https://mcp.gemral.com/mcp",
      "headers": { "Authorization": "Bearer YOUR_GEMRAL_EDGE_KEY" }
    }
  }
}
```

### Local stdio proxy (npx or Docker)

For clients that only launch local commands. Requires Node 18+.

```json
{
  "mcpServers": {
    "gemral-edge": {
      "command": "npx",
      "args": ["-y", "github:gemral-edge/gemral-edge-mcp"],
      "env": { "GEMRAL_EDGE_API_KEY": "YOUR_GEMRAL_EDGE_KEY" }
    }
  }
}
```

Docker: `docker build -t gemral-edge-mcp . && docker run -i --rm -e GEMRAL_EDGE_API_KEY=YOUR_GEMRAL_EDGE_KEY gemral-edge-mcp`

Without `GEMRAL_EDGE_API_KEY` the proxy still answers `tools/list` from the bundled `tools.json` (generated from the hosted server's `tools/list`), and tool calls return a message explaining how to get access. No key? Connect your client to the server URL above instead and sign in with OAuth (free tier).

## Tools

43 tools, as returned by the server's `tools/list`:

- `get_company_exposure`
- `get_event_expected_impact`
- `get_contract_beneficiaries`
- `get_policy_affected_companies`
- `get_signal_historical_outcomes`
- `screen_convergence`
- `explain_score`
- `get_top_signals`
- `get_leaderboard`
- `get_track_record`
- `get_forecast`
- `get_ticker_intelligence`
- `get_actor_profile`
- `get_crypto_funding_extremes`
- `get_onchain_whale_flows`
- `audit_cluster_insider_buying`
- `get_committee_conflict_map`
- `scan_crypto_patterns`
- `get_physical_footprint`
- `get_grid_generation`
- `get_grid_interchange`
- `get_nuclear_outages`
- `get_energy_regulatory_filings`
- `get_taiwan_monthly_revenue`
- `get_reservoir_storage`
- `search_management_promises`
- `get_open_promises`
- `get_overdue_promises`
- `get_management_credibility`
- `compare_management_teams`
- `get_claim_history`
- `verify_claim`
- `get_language_drift`
- `get_guidance_accuracy`
- `search_accountability_people`
- `get_upcoming_catalysts`
- `get_breakout_watch`
- `get_precursor_signals`
- `get_event_impact_preview`
- `get_policy_intelligence_feed`
- `get_beneficiary_tickers`
- `get_event_countdown`
- `verify_event_status`

## Institutional Evaluation & Documentation

- Interactive Sample Query (Feed 1 & Feed 2): https://www.gemral.com/edge/connect?utm_source=mcp_directory&utm_medium=referral&utm_campaign=fund_pages_v1384
- Data coverage & completeness: https://www.gemral.com/edge/data-coverage?utm_source=mcp_directory&utm_medium=referral&utm_campaign=fund_pages_v1384
- Data preview (real sample rows): https://www.gemral.com/edge/data-preview?utm_source=mcp_directory&utm_medium=referral&utm_campaign=fund_pages_v1384
- Public datasets & machine feeds: https://www.gemral.com/edge/datasets?utm_source=mcp_directory&utm_medium=r5_fund_first
- Verification methodology: https://www.gemral.com/edge/methodology?utm_source=mcp_directory&utm_medium=referral&utm_campaign=fund_pages_v1384
- Public track record: https://www.gemral.com/edge/track-record?utm_source=mcp_directory&utm_medium=referral&utm_campaign=fund_pages_v1384
- API for funds & fintech: https://www.gemral.com/edge/api?utm_source=mcp_directory&utm_medium=r5_fund_first
- Data due-diligence questionnaire (methods, coverage, known limits): https://www.gemral.com/edge-ddq.md
- API quickstart: https://www.gemral.com/edge-api-quickstart.md
- Data license: https://www.gemral.com/edge-api-license.md

## Changelog

- **v1.3.2 (2026-12-18):** Added `get_reservoir_storage` (Feed 2 `edge_reservoir_storage_monthly`: monthly Western U.S. reservoir water storage, capacity, and 30-year median across 335 reservoirs in 12 states and 9 HUC2 basins mapped to Western power-grid regions, 2018-01 to 2026-11, U.S. federal water-resources and reservoir statistics; 43 tools live).
- **v1.3.1 (2026-12-16):** Added `get_nuclear_outages` (Feed 2 `edge_nuclear_outages_daily`: daily U.S. nuclear plant capacity and outage status across 61 U.S. nuclear plants, 2018-01 to 2026-12, U.S. federal energy statistics; 42 tools live).
- **v1.3.0 (2026-12-14):** Added `get_grid_interchange` (Feed 2 `edge_grid_interchange_daily`: daily bilateral electricity transmission interchange across 349 directed corridors linking 70 historical / 60 active U.S. balancing authorities and 78 interconnected neighbors including Canada and Mexico, 2018-07 to 2026-12, U.S. federal energy and electricity statistics), plus `get_energy_regulatory_filings` and `get_taiwan_monthly_revenue`.
- **v1.2.0 (2026-12-08):** Added `get_grid_generation` (Feed 2 `grid_ba_generation_daily`: daily electricity demand forecast, actual demand, net generation, regional interchange, and 12-fuel/storage generation mix across 60+ active U.S. balancing authorities and 13 grid regions, 2018-07 to 2026-12, U.S. federal energy and electricity statistics).

Fields derived from map data and satellite imagery carry these attributions: "© OpenStreetMap contributors" and "Contains modified Copernicus Sentinel data 2023-2026".

Output is informational and is not investment advice.

## License

The files in this repository (README and metadata) are MIT licensed. Data returned by the server is covered by the Gemral Edge data license linked above.
