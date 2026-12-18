<p align="center">
  <a href="https://www.piloterr.com"><img src="images/banner.png" alt="Yale Environment 360 Scraper API by Piloterr – scrape Yale Environment 360 data as JSON" width="100%"></a>
</p>

# Yale Environment 360 Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Yale Environment 360 Scraper API** lets you extract public data from Yale Environment 360 as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Yale Environment 360 Article API** — Read one Yale Environment 360 story: headline, byline, timestamps, and paragraphs.
- **Yale Environment 360 Search API** — List Yale Environment 360 stories from the front page or a keyword.

Use it for media monitoring, news aggregation, sentiment analysis, market intelligence or grounding LLM answers with fresh articles.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Yale Environment 360 Article API](#yale-environment-360-article-api) | `/v2/e360/article` | 100 | Read one Yale Environment 360 story |
| [Yale Environment 360 Search API](#yale-environment-360-search-api) | `/v2/e360/search` | 100 | List Yale Environment 360 stories from the front page or a keyword. |

## Table of contents

- [How it works](#how-it-works)
- [Yale Environment 360 Article API](#yale-environment-360-article-api)
- [Yale Environment 360 Search API](#yale-environment-360-search-api)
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

## Yale Environment 360 Article API

Read one Yale Environment 360 story: headline, byline, timestamps, and paragraphs.

`GET | POST https://api.piloterr.com/v2/e360/article` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Yale Environment 360 article URL. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/e360/article",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://e360.yale.edu/features/2026-midterm-elections-states-environment",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type YaleEnvironment360Article = {
  url?: string;
  title?: string;
  image_url?: string;
  paragraphs?: string[];
  description?: string;
};

const params = new URLSearchParams({
  "query": "https://e360.yale.edu/features/2026-midterm-elections-states-environment",
});

const response = await fetch(`https://api.piloterr.com/v2/e360/article?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as YaleEnvironment360Article;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/e360/article
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://e360.yale.edu/features/2026-midterm-elections-states-environment"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "url": "https://e360.yale.edu/features/2026-midterm-elections-states-environment",
  "title": "Power Shift: State Election Wins Open Path for Climate Progress",
  "image_url": "https://yale-threesixty.transforms.svdcdn.com/production/GA-Gov-Win_Getty-HEADER.jpg?w=1200&q=60&auto=format&fit=max&dm=1794485015&s=2335…",
  "paragraphs": [
    "Keisha Lance Bottoms, governor-elect of Georgia, celebrating her victory in Atlanta on election night. Paras Griffin / Getty Images",
    "In the U.S. midterm elections, Democrats won control of governorships and state legislatures across the country. At a time of public outc…"
  ],
  "description": "In the U.S. midterm elections, Democrats won control of governorships and state legislatures across the country. At a time of public outc…"
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `url` | string |  |
| `title` | string |  |
| `image_url` | string |  |
| `paragraphs` | string[] |  |
| `description` | string |  |

## Yale Environment 360 Search API

List Yale Environment 360 stories from the front page or a keyword.

`GET | POST https://api.piloterr.com/v2/e360/search` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | — | Keyword, a Yale Environment 360 URL, or empty for the front page. |
| `page` | number | — | Page number. Starts at 1. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/e360/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://e360.yale.edu",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type YaleEnvironment360Search = {
  results?: {
    url?: string;
    title?: string;
    image_url?: string;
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
  "query": "https://e360.yale.edu",
});

const response = await fetch(`https://api.piloterr.com/v2/e360/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as YaleEnvironment360Search;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/e360/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://e360.yale.edu"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "url": "https://e360.yale.edu/features/2026-midterm-elections-states-environment",
      "title": "Power Shift: State Election Wins Open Path for Climate Progress",
      "image_url": "https://yale-threesixty.transforms.svdcdn.com/production/GA-Gov-Win_Getty-HEADER.jpg?w=1200&q=60&auto=format&fit=max&dm=1794485015&s=2335…"
    }
  ],
  "pagination": {
    "next": null,
    "page": 1,
    "per_page": 16,
    "total_pages": 1,
    "total_results": 16
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] |  |
| `results[].url` | string |  |
| `results[].title` | string |  |
| `results[].image_url` | string |  |
| `pagination` | object |  |
| `pagination.next` | null |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | integer |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Article | Search |
|---|---|---|
| cURL (Bash) | [`article`](examples/curl/article.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`article`](examples/php/article.php) | [`search`](examples/php/search.php) |
| C# | [`article`](examples/csharp/Article.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`article`](examples/go/article.go) | [`search`](examples/go/search.go) |
| Java | [`article`](examples/java/ArticleExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`article`](examples/ruby/article.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`article`](examples/nodejs/article.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Media monitoring** — Track mentions of your brand, competitors or topics as soon as stories are published.
- **News aggregation** — Build feeds and digests from front pages, sections and keyword searches.
- **NLP & sentiment analysis** — Run classification, entity extraction or sentiment models on clean article text.
- **Market intelligence** — Follow sector news for research, alerts and reports.
- **LLM grounding** — Feed AI agents and RAG pipelines with fresh, structured articles.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — Yale Environment 360 plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Yale Environment 360?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice. Article text is usually protected by copyright: monitoring headlines and links is common, but republishing full articles generally requires the publisher's permission.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/e360/article` **100**, `/v2/e360/search` **100**. See the [Piloterr website](https://www.piloterr.com) for plans.

### What data does the Yale Environment 360 API return?

Each endpoint returns structured JSON: **Yale Environment 360 Article** — `url`, `title`, `image_url`, `paragraphs`, `description`; **Yale Environment 360 Search** — `results[]`, `results[].url`, `results[].title`, `results[].image_url`, `pagination`, `pagination.next`.

### How do I paginate Yale Environment 360 results?

Use the `page` parameter and keep requesting while the response indicates more results.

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

- [20 Minutes Scraper API](https://github.com/piloterr/20minutes-scraper)
- [ABC News Australia Scraper API](https://github.com/piloterr/abcnetau-scraper)
- [Actu-Environnement Scraper API](https://github.com/piloterr/actuenvironnement-scraper)
- [Al Jazeera Scraper API](https://github.com/piloterr/aljazeera-scraper)
- [Al-Monitor Scraper API](https://github.com/piloterr/almonitor-scraper)
- [Ars Technica Scraper API](https://github.com/piloterr/arstechnica-scraper)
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

<sub>Yale Environment 360 is a trademark of its respective owner. This repository is not affiliated with or endorsed by Yale Environment 360. Examples are released under the MIT license.</sub>
