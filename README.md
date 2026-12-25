# FarOut MCP Server (v2.0.0)

Remote, keyless, read-only Streamable HTTP Model Context Protocol (MCP) server for [FarOut](https://farout.now): structured 2027 pricing, live open departure dates, permit deadlines, operator comparisons, and medical evacuation insurance rules across 672+ verified multi-day expeditions, treks, climbs, polar voyages, safaris, and dive liveaboards.

- **Endpoint:** `https://farout.now/api/mcp`
- **Transport:** Streamable HTTP (JSON-RPC 2.0, stateless POST, MCP 2025-03-26)
- **Authentication:** None (public, read-only, keyless; every tool declares `readOnlyHint: true`)
- **Official MCP Registry:** `now.farout/experiences` (v2.0.0)
- **Discovery Metadata:** [`.well-known/mcp.json`](https://farout.now/.well-known/mcp.json) | [`.well-known/agent-card.json`](https://farout.now/.well-known/agent-card.json) | [`openapi.json`](https://farout.now/openapi.json) | [`llms.txt`](https://farout.now/llms.txt)
- **Documentation:** [farout.now/mcp-server](https://farout.now/mcp-server)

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
