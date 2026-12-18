<p align="center">
  <a href="https://www.piloterr.com"><img src="images/banner.png" alt="Viking Cruises Scraper API by Piloterr – scrape Viking Cruises data as JSON" width="100%"></a>
</p>

# Viking Cruises Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Viking Cruises Scraper API** lets you extract public data from Viking Cruises as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Viking Ocean Cruises Search API** — Viking ocean cruises search API: search itineraries by region or search URL, with route, departure range and starting fare in US dollars from the US catalog.

Use it for price tracking, review and reputation monitoring, local market research or logistics tracking.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Viking Ocean Cruises Search API](#viking-ocean-cruises-search-api) | `/v2/vikingcruises/search` | 200 | Viking ocean cruises search API |

## Table of contents

- [How it works](#how-it-works)
- [Viking Ocean Cruises Search API](#viking-ocean-cruises-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Viking Ocean Cruises Search API

Viking ocean cruises search API: search itineraries by region or search URL, with route, departure range and starting fare in US dollars from the US catalog.

`GET | POST https://api.piloterr.com/v2/vikingcruises/search` · **200 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | A region such as Europe or North America, or a vikingcruises.com search URL. Empty returns 400. A URL on another host returns 400. A region is sent as Regions= on the ocean cruise search. country, office, and currency on… |
| `page` | number | — | Result page. The search payload is a single list, so 1 is the only page that returns itineraries. Any other positive page returns 404. Zero or a negative value returns 400. |
| `return_page_source` | boolean | — | Return the rendered HTML instead of the parsed itineraries. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/vikingcruises/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "Europe",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type VikingOceanCruisesSearch = {
  results?: {
    id?: string;
    url?: string;
    days?: number;
    name?: string;
    year?: number;
    image?: string;
    month?: number;
    price?: number;
    cities?: string[];
    regions?: string[];
    currency?: string;
    duration?: string;
    countries?: string[];
    direction?: string;
    departures?: string;
    booking_url?: string;
    price_display?: string;
    countries_count?: number;
  }[];
  pagination?: {
    next?: unknown;
    page?: number;
    per_page?: number;
    total_pages?: number;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "Europe",
});

const response = await fetch(`https://api.piloterr.com/v2/vikingcruises/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as VikingOceanCruisesSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/vikingcruises/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "Europe"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "id": "iconic-western-mediterranean/2026/12/US/USD/13/EBS",
      "url": "https://www.vikingcruises.com/oceans/cruise-destinations/western-mediterranean/iconic-western-mediterranean/index.html?startLocation=barc…",
      "days": 8,
      "name": "Iconic Western Mediterranean",
      "year": 2026,
      "image": "https://assets.viking.com/is/image/viking/Aerial-City-Duomo-Skyline-Florence:3x2-widest?wid=600&hei=400",
      "month": 12,
      "price": 2399,
      "cities": [
        "Barcelona",
        "Sète"
      ],
      "regions": [
        "Europe",
        "Mediterranean"
      ],
      "currency": "USD",
      "duration": "Up to 8 days",
      "countries": [
        "Spain",
        "France"
      ],
      "direction": "Barcelona to Rome (Civitavecchia)",
      "departures": "Dec 2026 - Aug 2029",
      "booking_url": "https://www.viking.com/reservations/start?voyageType=ocean&cruiseId=SWNvbmljIFdlc3Rlcm4gTWVkaXRlcnJhbmVhbg%3d%3d&sc=voc&referralPage=find…",
      "price_display": "$2,399",
      "countries_count": 4
    }
  ],
  "pagination": {
    "next": null,
    "page": 1,
    "per_page": 75,
    "total_pages": 1,
    "total_results": 75
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] |  |
| `results[].id` | string |  |
| `results[].url` | string |  |
| `results[].days` | integer |  |
| `results[].name` | string |  |
| `results[].year` | integer |  |
| `results[].image` | string |  |
| `results[].month` | integer |  |
| `results[].price` | integer |  |
| `results[].cities` | string[] |  |
| `results[].regions` | string[] |  |
| `results[].currency` | string |  |
| `results[].duration` | string |  |
| `results[].countries` | string[] |  |
| `results[].direction` | string |  |
| `results[].departures` | string |  |
| `results[].booking_url` | string |  |
| `results[].price_display` | string |  |
| `results[].countries_count` | integer |  |
| `pagination` | object |  |
| `pagination.next` | null |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | integer |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Viking Ocean Cruises Search |
|---|---|
| cURL (Bash) | [`search`](examples/curl/search.sh) |
| PHP | [`search`](examples/php/search.php) |
| C# | [`search`](examples/csharp/Search.cs) |
| Go | [`search`](examples/go/search.go) |
| Java | [`search`](examples/java/SearchExample.java) |
| Ruby | [`search`](examples/ruby/search.rb) |
| Node.js | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Price tracking** — Monitor rates and offers over time.
- **Reputation monitoring** — Track ratings and reviews of venues and competitors.
- **Local market research** — Map businesses, venues and events by area.
- **Logistics visibility** — Follow shipments and statuses where available.
- **Travel products** — Power comparison tools and alerts with structured data.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — Viking Cruises plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Viking Cruises?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/vikingcruises/search` **200**. See the [Piloterr website](https://www.piloterr.com) for plans.

### What data does the Viking Cruises API return?

Each endpoint returns structured JSON: **Viking Ocean Cruises Search** — `results[]`, `results[].id`, `results[].url`, `results[].days`, `results[].name`, `results[].year`.

### How do I paginate Viking Cruises results?

Use the `page` parameter and keep requesting while the response indicates more results.

### Can I get the raw HTML instead of JSON?

Yes. Set `return_page_source=true` and the response becomes `{"result": "..."}` with the page source.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use Piloterr from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@piloterr/sdk`](https://www.npmjs.com/package/@piloterr/sdk) | `npm install @piloterr/sdk` |
| Python | [`piloterr`](https://pypi.org/project/piloterr/) | `pip install piloterr` |
| Go | [`piloterr-go`](https://pkg.go.dev/github.com/piloterr/piloterr-go) | `go get github.com/piloterr/piloterr-go` |
| .NET | [`Piloterr`](https://www.nuget.org/packages/Piloterr) | `dotnet add package Piloterr` |
| Ruby | [`piloterr`](https://rubygems.org/gems/piloterr) | `gem install piloterr` |
| PHP | [`piloterr/sdk`](https://packagist.org/packages/piloterr/sdk) | `composer require piloterr/sdk` |
| Java | [`piloterr-java`](https://github.com/piloterr/piloterr-java) | build from source, see its README |
| CLI | [`@piloterr/cli`](https://www.npmjs.com/package/@piloterr/cli) | `npm install -g @piloterr/cli` |
| MCP server | [`@piloterr/mcp`](https://www.npmjs.com/package/@piloterr/mcp) | `npx -y @piloterr/mcp` |

## Related scrapers

- [AIDA Cruises Scraper API](https://github.com/piloterr/aida-scraper)
- [Auto Europe Scraper API](https://github.com/piloterr/autoeurope-scraper)
- [Booking Scraper API](https://github.com/piloterr/booking-scraper)
- [Carnival Cruise Line Scraper API](https://github.com/piloterr/carnival-scraper)
- [Celebrity Cruises Scraper API](https://github.com/piloterr/celebritycruises-scraper)
- [Costa Cruises Scraper API](https://github.com/piloterr/costacrociere-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library).
- 🔑 [Get your API key](https://app.piloterr.com).

---

<p align="center">
  <a href="https://www.piloterr.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>Viking Cruises is a trademark of its respective owner. This repository is not affiliated with or endorsed by Viking Cruises. Examples are released under the MIT license.</sub>
