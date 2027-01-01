<p align="center">
  <a href="https://biking.network/mcp"><img src="https://biking.network/github/banner.jpg" alt="Biking Network: bike races, bikes and routes for your AI assistant" width="100%"></a>
</p>

<p align="center">
  <a href="https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=Biking%20Network&connectorUrl=https%3A%2F%2Fbiking.network%2Fmcp"><img src="https://img.shields.io/badge/Add_to-Claude-D97757?style=for-the-badge&logo=claude&logoColor=white" alt="Add to Claude"></a>
  <a href="https://biking.network/mcp"><img src="https://img.shields.io/badge/How_to-connect-121212?style=for-the-badge" alt="How to connect"></a>
  <a href="https://biking.network"><img src="https://img.shields.io/badge/biking.network-FF4F17?style=for-the-badge" alt="biking.network"></a>
</p>

# Biking Network MCP

Free remote [MCP](https://modelcontextprotocol.io) servers for everything around riding and racing a bike. No sign-up, no API key.

| Server | What it knows | Address |
|---|---|---|
| 🏁 **Races** | Bike races and triathlons worldwide, every course and climb analysed | `https://biking.network/mcp/races` |
| 🚲 **Bikes** | A large, growing catalogue of current bikes, size by size | `https://biking.network/mcp/bikes` |
| 🗺️ **Routes** | Cycling route planner with a live 2D and 3D map in the chat | `https://biking.network/mcp/routes` |

Want it all in one? Use `https://biking.network/mcp`.

No assistant at hand? The same planning works by hand in our [free bike route planner](https://biking.network/gpx/).

## Connect

**Claude** (web, desktop, mobile): Settings → Connectors → Add custom connector → paste an address.

**ChatGPT**: Settings → Apps & Connectors → Advanced → Developer mode → Create → paste an address, no authentication.

**Claude Code**

```bash
claude mcp add --transport http biking-network https://biking.network/mcp
```

Or install all three servers as a plugin:

```
/plugin install biking-network --marketplace bikingnetwork/biking-network-mcp
```

**Gemini CLI**, all three servers as an extension:

```bash
gemini extensions install https://github.com/bikingnetwork/biking-network-mcp
```

**Cursor, Windsurf and others**

```json
{ "mcpServers": { "biking-network": { "url": "https://biking.network/mcp" } } }
```

## Try asking

- Plan three 60 km loops from Girona and show them on a map.
- Split Kraków to Zakopane into two days and find water, food and a place to sleep.
- Find gravel races within 200 km of Girona in May with less than 1500 m of climbing.
- How long will the Marmotte take me at 230 W and 72 kg, will I make the time limits, and is 34×30 low enough?
- I am 182 cm with an 86 cm inseam. Which size of the Cervélo Caledonia, and what saddle height?
- Is there an open recall on my Canyon, and which serial numbers does it cover?

## Routes on a live map

| Loops to choose from | Climbs in 3D |
|---|---|
| ![Three loops from Girona on one map](https://biking.network/github/loops.jpg) | ![Bormio to Passo dello Stelvio in 3D](https://biking.network/github/climb-3d.jpg) |
| **Water, food and bike shops on the way** | **A tour split into days** |
| ![Places along the road from Kraków to Zakopane](https://biking.network/github/stops.jpg) | ![Kraków to Zakopane in two days](https://biking.network/github/tour-days.jpg) |

The map opens inside apps that support MCP Apps. Everywhere else you get a link, a picture and GPX, TCX or FIT files.

## Tools

<details>
<summary><b>Races</b></summary>

| Tool | What it does |
|---|---|
| `search_races` | Find and rank races by place, date, type, distance, climbing, terrain, weather |
| `get_race` | One race: dates with sources, courses, climbs, GPX, time limits, feed stations, water, fee, weather |
| `get_race_course` | Elevation profile of one distance |
| `analyze_course` | Sections, splits, gradient bands, steepest parts, finale |
| `search_climbs` | Every climb of every course, ranked and filtered |
| `races_near_race` | Races near another race in place and time |
| `race_calendar` | Season month by month, with an .ics feed |
| `compare_races` | 2 to 8 races side by side: climbing, terrain, weather, fee, time limit |
| `estimate_race_time` | Finish time against the time limits, climb splits, gearing, fuelling |
| `famous_routes` | Classic climbs and long-distance cycle routes, with drinking water on the way |
| `bike_for_race` | One exact bike against one race |
| `list_race_categories` | Catalogue sections and sources |
| `gearing`, `speed_power` | Gear and power calculators |

Prompts: `find_my_race`, `race_briefing`, `plan_my_season`, `race_day_plan`, `choose_a_bike`.

</details>

<details>
<summary><b>Bikes</b></summary>

| Tool | What it does |
|---|---|
| `search_bikes`, `get_bike`, `compare_bikes` | The bike catalogue |
| `get_bike_size` | One size in full: geometry and the parts that change with size |
| `find_bikes_by_fit` | Bikes by stack and reach or rider height |
| `match_bike_position` | Size, stem and spacers that keep your hand position |
| `bike_standing` | Where a bike stands within its category |
| `search_bike_parts`, `get_component` | Components, specs and the bikes that use them |
| `search_bike_manuals` | Torque values, limits and part numbers with page links |
| `bike_recalls` | Safety recalls that are open now: what can fail, which serial numbers, what to do |
| `search_gear` | Lights, radars, GPS computers, pumps, tyres, power meters, trainers and helmets we have compared |
| `bike_catalogue_overview` | Brands, types, field dictionary |
| `gearing`, `tyre_pressure` | Calculators |
| `list_categories`, `search_products`, `get_product`, `compare_products` | Reviewed parts and accessories |
| `list_articles`, `get_article` | Reviews |

</details>

<details>
<summary><b>Routes</b></summary>

| Tool | What it does |
|---|---|
| `plan_route` | From place to place, through up to 30 stops |
| `suggest_loops` | Loops by distance or hours, direction and climbing |
| `area_overview` | Where riding is good |
| `show_route` | Live 2D and 3D map, link, embed code, picture |
| `edit_route` | Step-by-step edits, every edit is a new version |
| `analyze_route`, `compare_routes` | Climbs, surface, traffic, splits |
| `find_along_route` | Water, food, bike shops, beds and stations on the way |
| `plan_days` | A tour in days that end near a place to sleep |
| `import_route`, `export_route` | GPX, TCX and FIT in and out |

</details>

## Good to know

- Transport: Streamable HTTP. Authentication: none.
- Official MCP Registry: `network.biking/races`, `network.biking/bikes`, `network.biking/routes`.
- The servers run at biking.network. This repository holds their description and registry files.
- Calculators are models: treat the numbers as estimates.
- What we make ourselves is © Biking Network and free to quote with a link. Manufacturer, organiser and map data belongs to its owners. [Terms](https://biking.network/terms/#content) · [Privacy](https://biking.network/privacy/)
- Map data © OpenStreetMap contributors (ODbL), OpenFreeMap, OpenMapTiles. Terrain and imagery © Mapterhorn, Copernicus Sentinel-2.

Questions or a wrong number? [Open an issue](https://github.com/bikingnetwork/biking-network-mcp/issues) or write to team@biking.network.
