# usgs-earthquakes-live — Apify Actor, MCP Server & n8n Template

Extract clean, structured JSON data from `https://earthquake.usgs.gov/earthquakes/feed/v1.0/summary/all_day.geojson` in seconds — with **zero headless browser overhead** (`http-json` engine) and **Pay-Per-Event** pricing (`$0.004` per item).

- **Live Apify Store Page:** https://apify.com/furkan_orbeyi/usgs-earthquakes-live
- **Apify Actor ID:** `furkan_orbeyi/usgs-earthquakes-live`
- **Compatible with:** Claude Desktop, Cursor, n8n, Make, Zapier, LangGraph, CrewAI

---

## 1. Connect to Claude / Cursor (MCP)
Add this block to your `claude_desktop_config.json` or Cursor MCP config:

```json
{
  "mcpServers": {
    "apify-usgs-earthquakes-live": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "furkan_orbeyi/usgs-earthquakes-live"
      ],
      "env": {
        "APIFY_TOKEN": "<YOUR_APIFY_API_TOKEN>"
      }
    }
  }
}
```

## 2. Import into n8n (1-Click)
Download `n8n-workflow.json` from this repository and import it directly into n8n (**Workflows → Import from File**). Set your `APIFY_TOKEN` environment variable and run.

## 3. Sample Live JSON Output
```json
{
  "type": "Feature",
  "properties": {
    "mag": 2.08,
    "place": "9 km WSW of Manhattan Beach, CA",
    "time": 1796127877990,
    "updated": 1796128908131,
    "tz": null,
    "url": "https://earthquake.usgs.gov/earthquakes/eventpage/ci41583952",
    "detail": "https://earthquake.usgs.gov/earthquakes/feed/v1.0/detail/ci41583952.geojson",
    "felt": 2,
    "cdi": 2,
    "mmi": null,
    "alert": null,
    "status": "automatic",
    "tsunami": 0,
    "sig": 67,
    "net": "ci",
    "code": "41583952",
    "ids": ",ci41583952,",
    "sources": ",ci,",
    "types": ",dyfi,focal-mechanism,nearby-cities,origin,phase-data,scitech-link,",
    "nst": 84,
    "dmin": 0.1096,
    "rms": 0.25,
    "gap": 128,
    "magType": "ml",
    "type": "earthquake",
    "title": "M 2.1 - 9 km WSW of Manhattan Beach, CA"
  },
  "geometry": {
    "type": "Point",
    "coordinates": [
      -118.49183,
      33.848,
      11.07
    ]
  },
  "id": "ci41583952",
  "_sourceUrl": "https://earthquake.usgs.gov/earthquakes/feed/v1.0/summary/all_day.geojson",
  "_extractedAt": "2026-12-01T12:47:29.136Z"
}
```

## 4. Direct REST API Call
```bash
curl -X POST "https://api.apify.com/v2/acts/furkan_orbeyi~usgs-earthquakes-live/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 25}'
```
