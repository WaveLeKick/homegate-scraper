[Homegate Scraper](https://apify.com/santamaria-automations/homegate-scraper?fpr=data)

# Homegate.ch Scraper

Scrape real estate listings from [Homegate.ch](https://www.homegate.ch/) — Switzerland's largest property portal with over 100,000 active listings.

## Anti-Bot Protection Note

Homegate.ch uses DataDome anti-bot protection. Success rates depend on proxy IP reputation — residential proxies (`RESIDENTIAL` group) provide the best results. If you experience empty results, try running again (a fresh residential IP often passes the challenge).

## Use with AI Agents (MCP)

Connect this actor to any MCP-compatible AI client — Claude Desktop, Claude.ai, Cursor, VS Code, LangChain, LlamaIndex, or custom agents.

**Apify MCP server URL:**

```
https://mcp.apify.com?tools=santamaria-automations/homegate-scraper
```

**Example prompt once connected:**

> "Use `homegate-scraper` to scrape property listings from homegate. Return results as a table."

Clients that support dynamic tool discovery (Claude.ai, VS Code) will receive the full input schema automatically via `add-actor`.

## What You Get

- **Prices** in CHF (gross, net, extra costs)
- **Location** with address, city, postal code, canton, and GPS coordinates
- **Property details** — rooms, area in m², floor, property type
- **Features** — balcony, parking, elevator, dishwasher, pets allowed, and more
- **Images** — all listing photos with full URLs
- **Listing metadata** — listing date, source URL, platform

## How To Use

### Option 1: Paste a search URL

Copy any Homegate.ch search URL directly from your browser:

```
https://www.homegate.ch/mieten/immobilien/ort-zuerich/trefferliste
https://www.homegate.ch/kaufen/immobilien/ort-bern/trefferliste
https://www.homegate.ch/mieten/immobilien/kanton-zuerich/trefferliste
```

### Option 2: Use filters

Set the listing type, city, canton, price range, and minimum rooms in the input fields.

## Input Example

```
{
  "searchUrls": ["https://www.homegate.ch/mieten/immobilien/ort-zuerich/trefferliste"],
  "maxResults": 100,
  "includeDetails": false
}
```

## Output Example

```
{
  "id": "4002927362",
  "title": "2.5-Zimmer-Wohnung mit Wintergarten",
  "price": 2225,
  "price_net": 2050,
  "price_extra": 175,
  "currency": "CHF",
  "price_type": "rent",
  "rooms": 2.5,
  "area_sqm": 60,
  "floor": 4,
  "property_type": "apartment",
  "listing_type": "rent",
  "address": "Im Isengrind, 8046 Zürich",
  "city": "Zürich",
  "postal_code": "8046",
  "canton": "ZH",
  "latitude": 47.42223,
  "longitude": 8.51208,
  "features": ["balcony", "parking", "elevator", "washing_machine", "nice_view", "quiet", "pets_allowed"],
  "image_url": "https://media2.homegate.ch/listings/...",
  "source_url": "https://www.homegate.ch/mieten/4002927362",
  "source_platform": "homegate.ch",
  "listed_at": "2026-02-13T12:45:58.392Z"
}
```

## What You Get Without Detail Pages

The search results already include rich data for every listing — no need to enable `includeDetails` in most cases:

- Title, price, rooms, area, floor
- Full address, city, postal code, canton
- GPS coordinates (latitude/longitude)
- All listing images (15-20 per listing)
- Features (balcony, parking, elevator, etc.)
- Description text
- Listing date and source URL

Enable `includeDetails` to also get agent contact info (name, company, phone) and price breakdown (net rent, extra costs) from the detail page.

## Pricing

Pay-per-result pricing. You only pay for the data you receive.

| Event | Price | Description |
| --- | --- | --- |
| Listing scraped | $0.003 | A property listing from search results |
| Detail page extracted | $0.008 | Agent contact info and price breakdown from a listing page |

**Examples:**

- 100 rental listings in Zurich = **$0.30**
- 500 listings across Switzerland = **$1.50**
- 100 listings with full details = **$1.10**

No monthly fees. No minimum spend.

## Proxy

Residential proxy with Swiss IP (`countryCode: CH`) is recommended for best results.

## Related Actors

**Real Estate**

- [Immowelt.de Scraper — German real estate](https://apify.com/santamaria-automations/immowelt-de-scraper)
- [Oikotie.fi Scraper — Finnish real estate](https://apify.com/santamaria-automations/oikotie-fi-scraper)

**Classifieds**

- [Tutti.ch Scraper — Switzerland](https://apify.com/santamaria-automations/tutti-ch-scraper)
- [Willhaben.at Scraper — Austria](https://apify.com/santamaria-automations/willhaben-at-scraper)
- [Kleinanzeigen.de Scraper — Germany](https://apify.com/santamaria-automations/kleinanzeigen-de-scraper)
- [Subito.it Scraper — Italy](https://apify.com/santamaria-automations/subito-it-scraper)

**Enrich your data**

- [Website Email & Phone Scraper](https://apify.com/santamaria-automations/website-email-scraper)
- [Google Maps Scraper](https://apify.com/santamaria-automations/google-maps-scraper)
- [Website Contact Extractor](https://apify.com/santamaria-automations/website-contact-extractor)

## Issues & Feature Requests

If something is not working or you're missing a feature or data field, please [open an issue](https://console.apify.com/actors/be3Av24vUFcXX6dfi/issues) and we'll look into it.