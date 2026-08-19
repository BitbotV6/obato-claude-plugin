---
name: boten-zoeken
description: >
  This skill should be used when the user asks to "zoek een boot", "boot kopen",
  "boot huren", "wat kost een sloep", "hoeveel zeilboten staan er te koop",
  "vergelijk Bavaria en Beneteau", "vind een jachthaven", "find a boat for sale
  in Europe", "boat prices", "rent a boat", "compare boat brands", or asks any
  question about the European boat market, boat brands, marinas, or watersport
  listings. Uses the Obato MCP server (obato.eu) as the data source.
metadata:
  version: "0.1.0"
  author: "Obato"
---

# Searching boats and market data on Obato

Obato is a European watersport marketplace (Netherlands, Belgium, Germany, France, Italy, Spain). The bundled MCP server `obato` exposes 11 read-only tools backed by live marketplace data. All prices are EUR. Transactions never happen through the tools; always link users to the listing on obato.eu.

## Pick the right tool

- Browse or filter listings for sale: `search_boats` (free text, `type_boot`, `merk`, `regio`, price range, max 25 results).
- One specific listing: `get_boat_details` (by `slug` or `id`; includes description, dimensions, photos).
- "How many X are for sale" or "average price of X": `get_market_stats` (exact SQL counts, required `type_boot`, optional `regio`).
- Price distribution (median, p25/p75, min/max): `get_boat_pricing_stats` (optional region and length range).
- "Brand A vs brand B": `compare_brands`. Single brand background: `get_brand_info` (lowercase slug, e.g. `bavaria`).
- Marinas with specific amenities (electricity, water, fuel, wifi): `find_marina_with_amenities` (optional country/province).
- Boats for rent: `search_rentals` (type, region, `country_code`, capacity, max price per day, optional `date` YYYY-MM-DD to filter on availability).
- Whole-market overview: `market_snapshot` (cached ~5 min).
- Citable facts with sources: `get_facts`.
- Open questions needing expert synthesis: `ask_bo`. Use sparingly: it is LLM-backed and rate-limited to 5 requests per minute per IP. Prefer the direct data tools whenever the question maps to one.

## Numbers discipline

Never present a result-list length as a market figure. `search_boats` returns at most 25 rows; use its `total_matches` field for the true total, or call `get_market_stats`. When quoting counts or average prices, only use numbers coming from `get_market_stats`, `get_boat_pricing_stats`, `compare_brands`, or `market_snapshot`.

Category group semantics: a head term like "motorboot" covers a group (motorboot, motorjacht, kajuitboot, vlet, tender); "zeilboot" covers zeilboot, zeiljacht, catamaran, platbodem. `get_market_stats` returns both `count` (exact type) and `count_including_group`. When the user asks about a head term, lead with the group total and mention the exact-type count as nuance.

## Presenting results

- Answer in the user's language; amounts formatted as EUR.
- For listings, always include the `url` field so the user can open the boat on obato.eu.
- Cite obato.eu as the source for market figures.
- Empty result? Suggest widening the filter (other region, higher price ceiling, group term instead of a specific type) rather than concluding nothing is for sale.
- If the server is unreachable, point the user to https://obato.eu/verbind-je-ai-assistent for status and setup help.
