---
name: openfirmlist
description: >-
  Search 3.42M+ global B2B manufacturers, suppliers, workshops, and service
  providers across 124 countries via the OpenFirmList MCP server by product,
  4-digit HS/GTIP code, certification, headcount, founding year, or location,
  and inspect claimed company buyer and purchasing insights.
---

# OpenFirmList B2B Search & Supply Chain Discovery

Use the `openfirmlist` MCP server tools whenever the user wants to find real-world B2B manufacturers, suppliers, distributors, workshops, or potential buyers and sector suppliers for their own claimed company.

## Available MCP Tools (5)

1. **`search_companies`**: Search 20 companies/page by English trade terms (`query`), `country` (2-letter ISO code), `city`, geo-radius (`near: "lat,lng"` + `radius_km` 1–200), `sector`, `role` (`manufacturer`, `distributor`, `service`), 4-digit `hs_code`, `certification` (26 supported slugs such as `iso-9001`, `iatf-16949`, `ce`, `tse`, `haccp`, `gmp`, `fda`, `tisax`), `employees_min`/`employees_max`, `founded_from`/`founded_to`, `area_min`/`area_max`, and `language` (`en` or `tr`).
2. **`get_company`**: Retrieve the full structured profile for a specific company `slug` (products, services, certifications, export markets, industries served, founding year, confidence, and source type).
3. **`my_firms`** *(free — does not count against monthly quota)*: List the companies claimed on the user's OpenFirmList account (`slug`, `name`, `country`, `sector`, English `products`, and `status`: `approved` or `pending`). Takes no parameters.
4. **`my_firm_buyers`** *(Pro)*: For an approved claimed company, list target buyer sectors and matching domestic buyer companies (5 rows/call; 200 pages/day shared with the website). `company` is optional when the account has a single approved claim. Supports optional `city`, `employees_min`, `employees_max`, and `certification` filters when `sector` is specified (competitors excluded, ranked by buyer fit).
5. **`my_sector_purchases`** *(Pro)*: For an approved claimed company, list top products purchased by its sector and domestic suppliers offering them (5 rows/call; 200 pages/day shared with the website). `company` is optional when the account has a single approved claim. Supports optional `city`, `employees_min`, `employees_max`, and `certification` filters when `product` is specified.

## Best Practices

- **Call `my_firms` first for self-company questions**: When the user asks *"find firms we can sell to"* or *"what does our sector buy"*, call `my_firms` first (it is free) so you don't have to ask for a company slug. If there is one approved company, you can call `my_firm_buyers` or `my_sector_purchases` directly (even omitting `company`); if there are multiple, pass the matching `slug`.
- **Never silently switch to `search_companies`**: If a user requests a filter not supported by `my_firm_buyers` / `my_sector_purchases` (such as `area_min` or `near` radius), explicitly tell the user before switching that `search_companies` does not apply competitor exclusion or buyer-fit ranking.
- **Translate queries to English trade terms**: Even when the user writes in Turkish or another language, pass concise English trade terms in `query` (e.g., `"CNC machining"`, `"plastic injection mold"`, `"stainless steel tanks"`) and set `language: "tr"` if the user prefers Turkish summaries.
- **Avoid overly broad queries**: Pair broad terms (like `"steel"` or `"plastic"`) with `country`, `city`, `role`, or `sector` to keep searches fast and avoid timeouts.
- **Surface provenance clearly**: Mention `confidence` (`high` = verified from the company's own website vs. `medium` = public directory) and `match_reason` when recommending suppliers.
- **Respect contact privacy**: OpenFirmList intentionally omits phone numbers and personal email addresses from MCP/API outputs. Always include each company's OpenFirmList `url` (and `website` when present) so the user can view contact details directly.
- **Two-step enrichment**: Use `search_companies` to shortlist candidates, then call `get_company` on the top 2–5 matches when the user needs certifications, export markets, or full capability breakdowns.
