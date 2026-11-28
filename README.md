# OpenFirmList MCP Server

[![Glama](https://glama.ai/mcp/connectors/com.openfirmlist/openfirmlist/badges/score.svg)](https://glama.ai/mcp/connectors/com.openfirmlist/openfirmlist)

Official remote **Model Context Protocol (MCP)** server and Antigravity plugin for **[OpenFirmList](https://openfirmlist.com)** — a global, AI-enriched B2B company directory and map-based search engine indexing **3.38M+ manufacturers, suppliers, workshops, and industrial service providers** across **16 sectors**, **914 regions**, and **176,508 products & trades**.

- **Remote MCP Endpoint (Streamable HTTP):** `https://openfirmlist.com/mcp`
- **REST API (OpenAPI 3.1):** `https://openfirmlist.com/api/v1` (`/api/v1/openapi.json`)
- **Developer Docs:** https://openfirmlist.com/developers
- **Pricing:** https://openfirmlist.com/pricing

---

## Available MCP Tools (4)

| Tool | Description |
|---|---|
| `search_companies` | Search 20 companies/page across 16 filter parameters: product/service query, country, city, geo-radius (1–200 km), sector, role (`manufacturer`, `distributor`, `service`), 4-digit HS/GTIP code, 26 certifications (`iso-9001`, `iatf-16949`, `ce`, `fda`, `haccp`, `gmp`, `tisax`, etc.), headcount, founding year, production area (m²), and language (`en` / `tr`). |
| `get_company` | Retrieve the full structured profile for a company slug (products, services, certifications, export markets, industries served, confidence, and source type). |
| `my_firm_buyers` | For a claimed company on your OpenFirmList account, list buyer sectors and matching domestic target buyer companies. |
| `my_sector_purchases` | For a claimed company, list top products purchased by its sector and domestic suppliers offering them. |

Every response includes `confidence` (`high` / `medium` / `low`), `source_type` (`company_website` vs. `public_directory`), and `match_reason`. Phone numbers and personal emails are intentionally omitted from API/MCP responses; each record links to its OpenFirmList profile page.

---

## Quick Setup

### Google Antigravity
Install this repository directly as a plugin (bundles the remote OAuth MCP server and the `openfirmlist` skill):

```bash
agy plugin install https://github.com/rtulunay/openfirmlist-mcp
```

### Claude / ChatGPT (OAuth Remote Connector)
Add `https://openfirmlist.com/mcp` as a custom remote MCP connector and authorize with your OpenFirmList account (passwordless email sign-in, no API key copy-pasting needed).

### Claude Code
```bash
claude mcp add --transport http openfirmlist https://openfirmlist.com/mcp \
  --header "Authorization: Bearer ofl_YOUR_KEY"
```

### Cursor (`.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "openfirmlist": {
      "url": "https://openfirmlist.com/mcp",
      "headers": {
        "Authorization": "Bearer ofl_YOUR_KEY"
      }
    }
  }
}
```

---

## Quotas & Limits

- **Free Tier:** `1,000` successful queries/month (failed calls are free, no credit card required).
- **Pro Tier:** `10,000` queries/month (`$29/month` or `$290/year`).
- **Rate Limit:** `60 requests/minute` per API key or connected app.

---

## License

MIT — see [LICENSE](./LICENSE).
