# FarOut MCP Server

Remote, read-only Streamable HTTP Model Context Protocol (MCP) server for [FarOut](https://farout.now): a source-cited catalogue of 600+ intense, bookable adventure experiences and multi-day guided expeditions across 60+ countries.

- **Endpoint:** `https://farout.now/mcp`
- **Transport:** Streamable HTTP (no authentication required)
- **Official MCP Registry:** `now.farout/experiences`
- **Documentation:** [farout.now/mcp-server](https://farout.now/mcp-server)

## Tools

### `find_experiences`
Rank FarOut's checked experiences against what a traveller wants: kind (`skill`, `intense`, `access`, `ordeal`, `nature`), month or dates, budget, starting city, and maximum flight time. Returns operator-cited prices, seasons or exact dates, estimated flight time, and booking pages.

### `get_experience`
Return one experience in full: operator price and inclusions, season and dates, duration, gateway airport, requirements, the catch, and the operator page where facts were read.

### `compare_trek_operators`
Compare every operator selling major multi-day treks on Viator (Kilimanjaro routes, Everest Base Camp, Annapurna, Inca Trail and more) side by side: rating, review count, days, shared vs private group size, lowest price per person, KPAP porter-welfare status on Kilimanjaro, early-booking offers, and dated holiday/2027 pages in English, Spanish, German, and French.

### `find_expedition_departures`
Find multi-day guided treks and summit climbs with open departures for the Christmas and New Year holidays or a given month, filtered by group size (1 to 12 people), flight time from a starting city, region and language (en, es, fr, de). Returns exact open start dates, the best-reviewed operator, per-person and whole-group prices, and booking comparison pages.

## Configuration

### Claude Desktop / Cursor / Windsurf / VS Code

```json
{
  "mcpServers": {
    "farout": {
      "url": "https://farout.now/mcp"
    }
  }
}
```

## Coverage

- **Multi-day expeditions:** [English](https://farout.now/expeditions), [Spanish](https://farout.now/es/expediciones), [German](https://farout.now/de/expeditionen), [French](https://farout.now/fr/expeditions)
- **Holiday departures (20 Dec to 6 Jan):** [English](https://farout.now/expeditions/christmas-new-year), [Spanish](https://farout.now/es/expediciones/navidad), [German](https://farout.now/de/expeditionen/weihnachten), [French](https://farout.now/fr/expeditions/noel)
- **2027 early-booking hub:** [farout.now/expeditions/2027](https://farout.now/expeditions/2027)
- **Open dataset:** [farout.now/api/dataset](https://farout.now/api/dataset) (JSON and CSV)

## Licence

MIT
