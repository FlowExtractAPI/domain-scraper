**[Domain.com.au Scraper](https://apify.com/dz_omar/domain-scraper?fpr=smcx63)** extracts **Australian property listings from domain.com.au** — paste any search URL straight from your browser and get **prices, addresses with GPS, beds/baths/cars, photos and floor plans**, plus, in detail mode, **agent and agency contacts, nearby schools, market insights and inspection/auction info**.

Perfect for **property investors**, **real estate agencies** and **proptech and data teams** who need Australian listing data at scale.

## What does Domain.com.au Scraper do?

- **Any search URL** — every filter you set on domain.com.au is honored, including map-area and inspection-times searches.
- **Large searches handled end-to-end** — searches returning thousands of listings (even a whole state) go well beyond the page limit a single search normally exposes, with no duplicates.
- **Single property URLs** — a direct listing link returns that property's full detail record; mix them freely with search URLs.
- **Two speeds** — fast mode for essentials at scale, detail mode for the complete record.
- **No results dropped** — if a detail lookup fails, the listing is still saved and flagged `enrichment_failed: true`.

### What data can you extract from domain.com.au?

| | Fast mode (`detailMode: false`) | Detail mode (`detailMode: true`) |
|---|---|---|
| Speed | ⚡ Fastest | 🐢 Slower (one lookup per property) |
| ID, URL, price, address, beds/baths/cars | ✅ | ✅ |
| GPS coordinates, photos | ✅ | ✅ |
| Description, features list | — | ✅ |
| Agent & agency contacts | — | ✅ |
| Nearby schools | — | ✅ |
| Market insights (price guide, multi-year trend, recent sales) | — | ✅ |
| Inspection / auction details, floor plans | — | ✅ |

### Why use Domain.com.au Scraper on Apify?

Running it on Apify gives you **API access**, **scheduling**, **monitoring**, **integrations** (Make, Zapier, n8n, webhooks) and **proxy rotation** without managing infrastructure.

## How to scrape domain.com.au

1. Open [Domain.com.au Scraper](https://apify.com/dz_omar/domain-scraper?fpr=smcx63) in Apify Console.
2. Run your search on domain.com.au and copy the URL (or copy a single listing's URL).
3. Paste it into **Start URLs** — add as many as you like.
4. Set **Max results** per URL (start small: `10`; `0` = everything) and choose **Detail mode** if you need agents, schools and market insights.
5. Click **Start**, then download the results as JSON, CSV or Excel, or fetch them over the API.

## How much does it cost to scrape domain.com.au?

You pay per listing returned — no run-start fee:

| Event | FREE | BRONZE | SILVER | GOLD |
|---|---|---|---|---|
| Property listing | $0.00095 | $0.0008 | $0.00075 | $0.0007 |
| Property listing with full detail | $0.0015 | $0.001 | $0.0009 | $0.0008 |

- **1,000 listings** cost about **$0.95** on the FREE plan price ($1.50 with full detail) and **$0.70** on GOLD ($0.80 with detail).
- If a listing's detail can't be retrieved, it is charged at the standard listing price, never the detail price.
- Search runs return **at least 10 listings** (results arrive in blocks); single property URLs always return exactly one.
- Set a **maximum cost per run**: the Actor checks it before starting and stops cleanly if it can't pay for a single result.

## Input and output examples

### Input

```json
{
  "start_urls": [
    { "url": "https://www.domain.com.au/sale/melbourne-region-vic/house/3-bedrooms/?bathrooms=2-any&price=500000-1500000" },
    { "url": "https://www.domain.com.au/342-whale-beach-road-palm-beach-nsw-2108-2020501730" }
  ],
  "maxResults": 25,
  "detailMode": true
}
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `start_urls` | array | — (required) | domain.com.au search URLs or single-property listing URLs |
| `maxResults` | integer | 10 | Listings **per URL** (`0` = all). Ignored for single-property URLs |
| `detailMode` | boolean | `false` | `true` = full detail per property (slower). Ignored for single-property URLs, which are always full |

| Example | URL pattern |
|---------|-------------|
| State/region sale | `https://www.domain.com.au/sale/sydney-region-nsw/` |
| Rent | `https://www.domain.com.au/rent/?bedrooms=2-any&price=400-800` |
| Bedrooms + bathrooms | `/sale/melbourne-region-vic/house/3-bedrooms/?bathrooms=2-any` |
| Price range | `/sale/brisbane-region-qld/?price=400000-800000` |
| Property type | `/sale/?ptype=town-house,pent-house` |
| Multiple filters | `/sale/?ptype=house&carspaces=2-any&features=gardencourtyard,gas` |
| Map-area search | `/rent/?...&displaymap=1` |
| Inspection times | `/rent/inspection-times/?...&inspectiondate=2026-06-22` |
| Sort order | `/sale/sydney-region-nsw/?sort=price-asc` |
| Exclude under offer | `/sale/sydney-region-nsw/?excludeunderoffer=1` |
| Single property | `/342-whale-beach-road-palm-beach-nsw-2108-2020501730` |

### Output (fast mode)

```json
{
  "id": 2020908421,
  "seo_url": "https://www.domain.com.au/1880-frankston-flinders-road-hastings-vic-3915-2020908421",
  "price": "$3,000,000 - $3,300,000",
  "address": "1880 Frankston-Flinders Road, Hastings VIC 3915",
  "dwelling_type": "House",
  "bedroom_count": 3,
  "bathroom_count": 2,
  "carspace_count": 8,
  "geo_location": { "latitude": -38.2898318, "longitude": 145.1833328 },
  "metadata": { "address_components": { "suburb": "Hastings", "state": "VIC", "postcode": "3915" } },
  "thumbnails": [
    { "url": "https://rimh2.domainstatic.com.au/.../2020908421_1_1_...", "type": "photo", "category": "image" }
  ],
  "media": [
    { "media_type": "image", "type": "photo", "image_url": "https://rimh2.domainstatic.com.au/.../2020908421_1_1_..." }
  ],
  "enrichment_failed": true
}
```

In fast mode `enrichment_failed: true` only means the record holds search-layer essentials (no detail lookup was requested) — it is **not** an error.

### Output (detail mode)

```json
{
  "id": 2020313302,
  "seo_url": "https://www.domain.com.au/67-32-manning-street-manning-point-nsw-2430-2020313302",
  "listing_type": "property",
  "lifecycle_status": "Live",
  "search_mode": "buy",
  "headline": "Cosy Retreat by the Beach & River",
  "description": "Positioned in the much-loved Big 4 Holiday Park, this bright and tidy cabin...",
  "price": "$280,000",
  "promo_level": "Elite",
  "dwelling_type": "House",
  "bedroom_count": 2.0,
  "bathroom_count": 1.0,
  "carspace_count": 1,
  "additional_features": ["Air conditioning", "Built in wardrobes", "Balcony / Deck", "Outdoor Entertaining"],
  "days_on_market": 227.0,
  "address": "67/32 Manning Street, Manning Point",
  "geo_location": { "latitude": -31.8974479, "longitude": 152.6613378 },
  "media": [
    { "media_type": "image", "type": "photo", "image_url": "https://rimh2.domain.com.au/.../2020313302_1_1_..." },
    { "media_type": "image", "type": "floor_plan", "image_url": "https://rimh2.domain.com.au/.../2020313302_19_3_..." }
  ],
  "advertiser": {
    "id": 11789,
    "name": "Lauders Real Estate Old Bar",
    "type": "Agent",
    "address": "52 Old Bar Road\nOld Bar NSW 2430",
    "agency_listing_contacts": [
      {
        "agent_id": "1903069",
        "display_full_name": "Lauders Real Estate - Old Bar",
        "email_address": "agent@example.com",
        "phone_numbers": [{ "type": "Mobile", "number": "02 6553 7700" }]
      }
    ]
  },
  "schools": [
    {
      "name": "Mitchells Island Public School",
      "education_level": "Primary",
      "year_range": "K-6",
      "system": "Government",
      "website_url": "https://mitchellsi-p.schools.nsw.gov.au"
    }
  ],
  "inspection_schedule": { "is_by_appointment_only": true, "is_bookings_enabled": false },
  "market_insights": {
    "price_guide": 699000,
    "price_series": [680000, 640000, 627500, 670000, 699000],
    "price_series_years": [2022, 2023, 2024, 2025, 2026],
    "price_direction": "positive",
    "recent_sales_count": 43,
    "recent_sales_duration": "12 Months"
  },
  "enrichment_failed": false
}
```

### Field reference

| Field | Mode | Description |
|-------|------|-------------|
| `id`, `seo_url` | Both | Listing ID and canonical URL |
| `price`, `address`, `dwelling_type` | Both | Display price, full address, property type |
| `bedroom_count`, `bathroom_count`, `carspace_count` | Both | Rooms and car spaces |
| `geo_location`, `metadata` | Both | Coordinates; address breakdown (detail mode adds area, region, suburb ID) |
| `media` | Both | Photos (detail mode adds floor plans) |
| `thumbnails` | Fast | Thumbnail references |
| `enrichment_failed` | Both | `false` = full detail record |
| `listing_type`, `lifecycle_status`, `search_mode` | Detail | Listing type, status (`Live`, `New Home`…), buy/rent/newdev |
| `headline`, `description`, `promo_level`, `additional_features` | Detail | Agent's title, full text, listing tier, features |
| `days_on_market`, `time_on_market_formats` | Detail | Days active (`null` for new developments) |
| `advertiser` | Detail | Agency name, address, logo, banner, agent contacts, phones, emails, social URLs |
| `schools` | Detail | Nearby schools with level, year range, gender, system, geo, website |
| `inspection_schedule`, `inspection_metadata`, `auction_metadata` | Detail | Inspection and auction info |
| `tracking_metadata` | Detail | `saleMethod`, `adType`, `daysListed`, `corePropertyID`, `hasInteractiveFloorplan` |
| `market_insights` | Detail | Price guide, multi-year series, direction, recent sales (some listings only) |
| `phone_enquiry_preference`, `homepass_enabled` | Detail | Agent enquiry preference; Homepass access |

## Other Actors you might need

<!-- RECOMMENDED:START (generated by apify-actor-forge/tools/recommend.py; edits inside are overwritten) -->

| Actor | What it adds |
|---|---|
| **[realestate.com.au Scraper](https://apify.com/dz_omar/realestate-com-au-scraper?fpr=smcx63)** | Buy, rent & sold listings from any search URL with agent contacts, inspections & photos |
| **[realestate.com.au Agents Scraper](https://apify.com/dz_omar/realestate-com-au-agents-scraper?fpr=smcx63)** | Agents & agencies by suburb or postcode: emails, phones, listing counts & median sold price |
| **[realcommercial.com.au Scraper](https://apify.com/dz_omar/realcommercial-com-au-scraper?fpr=smcx63)** | Sold, Leased & Agent Phones |
| **[Idealista Scraper API](https://apify.com/dz_omar/idealista-scraper-api?fpr=smcx63)** | Any Search URL, No Result Cap & France |
| **[Realtor.com Scraper](https://apify.com/dz_omar/realtor-scraper?fpr=smcx63)** | Sold, Rentals & Risk Data |

<!-- RECOMMENDED:END -->

## Frequently asked questions

### Does `maxResults` apply to the whole run?

No — per URL. Five URLs at `maxResults: 20` can return up to 100 listings. `0` removes the limit, including for very large searches.

### Which mode should I use?

Fast mode for lots of listings quickly (lead lists, market scans); detail mode when you need the full record — agents, schools, market insights — for each property.

### What does `enrichment_failed` mean?

In fast mode it only marks search-layer records. In detail mode it means the full lookup for that property couldn't be completed; the search data is still saved and charged at the standard listing price.

### Do I need a domain.com.au account?

No. The Actor reads publicly available listings — no login and no account-gated content.

### Is it legal to scrape domain.com.au?

The Actor collects publicly available listing data. Comply with domain.com.au's terms and data-protection laws (GDPR, CCPA, Australian Privacy Act), especially for agent contact details. This is not legal advice.

### Can I use Domain.com.au Scraper in Make, Zapier, n8n or my own code?

Yes — through Apify's integrations, or with the Apify API and client libraries.

## Support

- 🌐 **Website:** [flowextractapi.com](https://flowextractapi.com)
- 📧 **Email:** [support@flowextractapi.com](mailto:support@flowextractapi.com)
- 💬 **GitHub:** [FlowExtractAPI](https://github.com/FlowExtractAPI)
- 💼 **LinkedIn:** [flowextract-api](https://www.linkedin.com/in/flowextract-api/)
- 🐦 **X (Twitter):** [@FlowExtractAPI](https://x.com/FlowExtractAPI)
- 📱 **Facebook:** [flowextractapi](https://www.facebook.com/flowextractapi)
- 🎵 **TikTok:** [@flowextractapi](https://www.tiktok.com/@flowextractapi)

## Legal & compliance

- **Public data only** — listing data visible to any visitor, no login, no account-gated content.
- **Rate limiting** — modest request rates with back-off.
- **Data protection** — stores no personal information; agent contact details come from the public listing page.
- **Commercial use** — suitable for business intelligence and research.
- No affiliation with or endorsement by domain.com.au is implied.

---

*Domain.com.au Scraper — by FlowExtract API. Turn any website into structured data.*
