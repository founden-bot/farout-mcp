# FarOut MCP Server (v2.0.0)

Remote, keyless, read-only Streamable HTTP Model Context Protocol (MCP) server for [FarOut](https://farout.now): structured 2027 pricing, live open departure dates, permit deadlines, operator comparisons, and medical evacuation insurance rules across 681 verified multi-day expeditions across 58 destination operator hubs, treks, climbs, polar voyages, safaris, and dive liveaboards.

- **Endpoint:** `https://farout.now/api/mcp`
- **Transport:** Streamable HTTP (JSON-RPC 2.0, stateless POST, MCP 2025-03-26)
- **Authentication:** None (public, read-only, keyless; every tool declares `readOnlyHint: true`)
- **Official MCP Registry:** `now.farout/experiences` (v2.0.0)
- **Discovery Metadata:** [`.well-known/mcp.json`](https://farout.now/.well-known/mcp.json) | [`.well-known/agent-card.json`](https://farout.now/.well-known/agent-card.json) | [`openapi.json`](https://farout.now/openapi.json) | [`llms.txt`](https://farout.now/llms.txt)
- **Documentation:** [farout.now/mcp-server](https://farout.now/mcp-server) | [58 Destination Operator Hubs](https://farout.now/expeditions/operators)
- **Postman API Network:** [FarOut 2027 Expedition & Adventure API (Public Workspace)](https://www.postman.com/faroutnow-3761510/farout-2027-expedition-adventure-api/overview)

## Quick Install

### Claude Code
```bash
claude mcp add --transport http farout https://farout.now/api/mcp
```

### Gemini CLI
```bash
gemini mcp add --transport http farout https://farout.now/api/mcp
```

### Claude (Web & Desktop Custom Connectors)
Open **Settings > Connectors > Add custom connector** and enter:
- **Name:** `FarOut`
- **Remote MCP server URL:** `https://farout.now/api/mcp`

### Cline / Cursor / Windsurf / VS Code
```json
{
  "mcpServers": {
    "farout": {
      "url": "https://farout.now/api/mcp",
      "type": "streamableHttp"
    }
  }
}
```

See [`llms-install.md`](./llms-install.md) for automated agent setup instructions.

## 20 Read-Only Tools (v2.0.0)

| Tool | Purpose |
| --- | --- |
| `find_experiences` | Rank 672+ verified experiences by kind, month, budget, starting city, and flight time |
| `get_experience` | Return full verified pricing, inclusions, season, gateway airport, and operator source for one experience |
| `compare_trek_operators` | Compare operators side by side across Kilimanjaro, Everest Base Camp, Annapurna, Inca Trail, Patagonia, Serengeti, and gorilla treks |
| `find_expedition_departures` | Find multi-day guided treks, safaris, and climbs across 70 routes with open 2027 dates |
| `search_expeditions` | Filter 2027 bookable expeditions by region (`himalayas`, `africa`, `patagonia`, `andes`, `polar`, `alps`, `oceans`), budget, month, and altitude |
| `estimate_expedition_budget` | Calculate itemized 2027 USD totals (land, permits, tips, flights) for flagship routes |
| `check_permit_windows` | Check 2027 weather ratings, permit quotas, sell-out lead times, and altitude profiles |
| `compare_expedition_operators` | Compare verified direct and network operators across 12 flagship 2027 destinations |
| `estimate_evacuation_coverage` | Determine altitude, polar, or marine medical evacuation coverage requirements (Global Rescue, Squaremouth, SafetyWing, Faye) |
| `plan_2027_expedition` | Return curated 2027 monthly, seasonal, and budget expedition planners (Under-$3K, Under-$5K, $5K-$15K, Jan-Dec) |
| `get_bucket_list_route_guide` | Return flagship 2027 bucket-list route guides (Antarctica, Galapagos, Kilimanjaro, EBC, Inca Trail, Patagonia, Svalbard, TMB) |
| `calculate_gear_insurance_budget` | Compute itemized 2027 budget with gear rental vs buy and altitude insurance |
| `match_2027_expedition_route` | Score and rank 12 flagship 2027 routes by travel month, altitude comfort, trip length, and budget |
| `get_2027_permit_hub` | Return exact 2027 permit and refuge booking windows, sell-out risk, and verified operators |
| `estimate_trek_budget_and_insurance` | Calculate itemized 2027 guided vs self-guided budget and exact evacuation policy thresholds |
| `build_ultralight_pack_list` | Generate route-specific 2027 ultralight packing lists and rental checklists |
| `get_trek_gear_kit_or_showdown` | Return 2027 gear-kit buyer hubs and side-by-side route showdowns |
| `find_best_month_treks` | Find snow-free, monsoon-free world treks by 2027 calendar month, budget, and difficulty |
| `get_trek_base_town_logistics` | Return base-town arrival, hut-booking, baggage, and transfer logistics for 10 flagship treks |
| `compare_guided_vs_self_guided_trek` | Compare true 2027 guided vs self-guided all-in USD costs and permit deadlines |

## Wave Season 2027 Coverage (Verified December 19, 2026)

- **Wave Season 2027 Deals Hub:** [farout.now/january-deals](https://farout.now/january-deals) and [farout.now/deals](https://farout.now/deals)
- **High-Ticket 2027 Benchmarks:** Antarctica voyages (from USD 7,900), Galapagos liveaboards (USD 5,795 to 6,950), Raja Ampat 10-night dive liveaboard (USD 6,040), Komodo 10-night liveaboard (USD 5,650), Middle Fork Salmon River 6-day expedition (USD 5,899), Kilimanjaro Lemosho direct (USD 1,650 to 1,899), Everest Base Camp direct (USD 1,450 to 1,690)
- **Winter-Sun Extreme Day Trips & Warm-Weather Skill Weeks (Jan-Mar 2027):** [farout.now/expeditions/winter-sun](https://farout.now/expeditions/winter-sun)
- **Multilingual 2027 Expedition Hubs:** [Español](https://farout.now/es/expediciones/2027) | [Deutsch](https://farout.now/de/expeditionen/2027) | [Français](https://farout.now/fr/expeditions/2027)
- **Learn 24 Wild Skills Solo:** [farout.now/learn](https://farout.now/learn)
- **Travel & Evacuation Insurance Hub:** [farout.now/insurance](https://farout.now/insurance)
- **Open Dataset (CC BY 4.0):** [farout.now/api/dataset](https://farout.now/api/dataset) (JSON & CSV)

## Example Prompts

- *"Compare 2027 Kilimanjaro Lemosho operators and prices, and tell me the best booking months."*
- *"Find $5,000 to $15,000 Wave Season expeditions for January to April 2027 across polar voyages and oceans/liveaboards."*
- *"What helicopter evacuation insurance covers Everest Base Camp at 5,500m and how do SafetyWing, Faye, and Squaremouth compare?"*
- *"Compare Arctic ice floating and self-drive husky safari operators in Rovaniemi and dog sledding from Tromso with open winter dates."*
- *"Check 2027 Mount Kinabalu Via Ferrata, Mount Rinjani, and Queenstown Nevis Bungy prices, permits, and best months."*

## License

MIT


## Live Winter & Q1 2027 Multi-Seller Coverage (Updated Dec 26, 2026)

Far Out now compares **660 guided routes** and **4,336 active Viator departures** side by side with **GetYourGuide**, **TourRadar** multi-day departures, and **DiscoverCars** gateway car rentals across English, Spanish, German, and French:

- **Peak Winter & Q1 2027 Routes**: [Acatenango Overnight Hike](https://farout.now/expeditions/acatenango-overnight-hike) (12 Viator + 7 GYG, USD 79-250; check live Dec 2026 INGUAT volcanic advisory + Pacaya/Santa Ana alternatives), [Kona Manta Ray Night Snorkel](https://farout.now/expeditions/kona-manta-ray-night-snorkel) (21 Viator + 9 GYG, USD 95-164, 24,857 reviews), [Rovaniemi Self-Drive Husky Safari](https://farout.now/expeditions/rovaniemi-husky-safari-self-drive) (16 Viator + 17 GYG, EUR 143-249), [La Paz Whale Shark Snorkel](https://farout.now/expeditions/la-paz-whale-shark-snorkel) (15 Viator + 3 GYG, USD 140), [Perito Moreno Minitrekking](https://farout.now/expeditions/perito-moreno-minitrekking-el-calafate) (9 Viator + 8 GYG, USD 436-555), [Tromso Dog Sledding](https://farout.now/expeditions/tromso-dog-sledding) (7 Viator + 13 GYG, NOK 2,590-3,950).
- **Highest-Ticket 2027 Multi-Day Expeditions**: [Serengeti Great Migration 8-Day Safari](https://farout.now/expeditions/serengeti-great-migration-safari-8-day) (USD 4,257-5,050), [Private Tanzania Safari 6-7 Days](https://farout.now/expeditions/private-tanzania-safari-6-or-7-days-from-arusha) (USD 2,300-4,840), [Kilimanjaro Lemosho](https://farout.now/expeditions/kilimanjaro-lemosho-route) (30 Viator + 3 GYG, USD 2,300-4,527), [Iceland Ring Road 6-8 Days](https://farout.now/expeditions/iceland-ring-road-6-to-8-day-tour-from-reykjavik) (USD 2,230-2,659, 2,674 reviews), [Bwindi 3-Day Gorilla Trek](https://farout.now/expeditions/gorilla-trek-bwindi-3-day) (21 Viator + 4 GYG, USD 1,538-3,300), [Galapagos 5-7 Day Island Hopping](https://farout.now/expeditions/galapagos-5-to-7-day-island-hopping-tour) (USD 1,399-2,130).
- **Open Data Mirrors (CC BY 4.0)**: [Zenodo DOI 10.5281/zenodo.25648953](https://doi.org/10.5281/zenodo.25648953) | [Figshare v2 DOI 10.6084/m9.figshare.35306656.v2](https://doi.org/10.6084/m9.figshare.35306656.v2) | [Internet Archive](https://archive.org/details/farout-winter-q1-2027-expedition-pricing-dataset)
- **2027 Hubs**: [Wave Season January Deals](https://farout.now/january-deals) | [Winter-Sun Day Trips](https://farout.now/expeditions/winter-sun) | [2027 Bucket-List Index](https://farout.now/expeditions/2027) | [ES](https://farout.now/es/expediciones/2027) | [DE](https://farout.now/de/expeditionen/2027) | [FR](https://farout.now/fr/expeditions/2027)
