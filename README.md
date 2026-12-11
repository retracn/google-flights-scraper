# Google Flights Scraper & API: prices, airlines and times

[![Run on Apify](https://img.shields.io/badge/Run%20on-Apify-0b57d0)](https://apify.com/automationnation/google-flights-scraper)

Google Flights Scraper is an Apify Actor that returns Google Flights results for any route and date: price, airlines, flight numbers, departure and arrival times, duration, stops and layovers, aircraft, legroom and CO2 emissions, one way or round trip, any cabin, passengers and currency, at $0.50 per 1,000 flights.

**Price:** $0.50 per 1,000 flights ($0.35 on Gold and above) · **Run it:** [https://apify.com/automationnation/google-flights-scraper](https://apify.com/automationnation/google-flights-scraper) · **Guide:** [https://retracn.github.io/automationnation-actors/google-flights-scraper/](https://retracn.github.io/automationnation-actors/google-flights-scraper/)

## Quick facts

- One row per flight: price, airlines, flight numbers, times, duration, stops, layovers, legs with aircraft and legroom, CO2 vs typical.
- One way or round trip, economy to first, 1–9 adults, nonstop filter, any currency.
- Airport codes or city names; many routes per run.
- Price: $0.50 per 1,000 flights (a search costs under a cent).
- Migrating from the Amadeus Self-Service API? The open-source amadeus-cloud package (github.com/retracn/amadeus-cloud) keeps the Amadeus Node SDK's flightOffersSearch.get/post and returns Amadeus-shaped offers from this Actor.
- Fare alerts: with Only fare drops on, a scheduled run saves a route's flights only when its cheapest fare is lower than on the previous run, with that previous price on every row; Max price adds a threshold such as "under $900".

## Example input

```json
{
  "origin": "JFK",
  "destination": "LHR",
  "departureDate": "2026-11-12"
}
```

## Flight price alerts (fare drops)

Schedule a search with `"onlyPriceDrops": true`: each run saves the route's flights only when its cheapest fare is lower than on the previous run, with `previousCheapestPrice` on every row. Add `"maxPrice": 900` for a threshold alert. The first run saves everything (`change: "first_check"`); a run with no drop saves nothing.

```json
{ "origin": "JFK", "destination": "LHR", "departureDate": "2026-12-18", "returnDate": "2027-01-03", "maxPrice": 900, "onlyPriceDrops": true }
```

Ready-made: [n8n workflow: fare drops to Slack](https://github.com/retracn/n8n-apify-templates/blob/main/flight-fare-drops-to-slack.json) · [guide: flight price alerts by API](https://retracn.github.io/automationnation-actors/guides/flight-price-alerts-api/) · [public task: New York to London fare alert](https://apify.com/automationnation/google-flights-scraper/tasks/flight-price-alert-new-york-london)

## Run it from code

**REST API**

```bash
curl -X POST "https://api.apify.com/v2/acts/automationnation~google-flights-scraper/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"origin": "JFK", "destination": "LHR", "departureDate": "2026-11-12"}'
```

**Python** — see [`examples/python_example.py`](examples/python_example.py)

```python
# pip install apify-client
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("automationnation/google-flights-scraper").call(run_input={
  "origin": "JFK",
  "destination": "LHR",
  "departureDate": "2026-11-12"
})
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item.get("price"), item.get("airlines"), item.get("departure"), item.get("duration"))
```

**JavaScript** — see [`examples/node_example.mjs`](examples/node_example.mjs)

```js
// npm install apify-client
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });
const run = await client.actor('automationnation/google-flights-scraper').call({
  "origin": "JFK",
  "destination": "LHR",
  "departureDate": "2026-11-12"
});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
for (const item of items) console.log(item.price, item.airlines, item.departure, item.duration);
```

## Use it with AI agents (MCP)

Hosted MCP server URL (Claude, ChatGPT, Cursor and other clients with remote MCP support):

```
https://mcp.apify.com?tools=automationnation/google-flights-scraper
```

Local config for Claude Desktop / Cursor — [`mcp/claude_desktop_config.json`](mcp/claude_desktop_config.json):

```json
{
  "mcpServers": {
    "google-flights-scraper": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--tools",
        "automationnation/google-flights-scraper"
      ],
      "env": {
        "APIFY_TOKEN": "YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

## FAQ

**Is there an official Google Flights API?**
No. Google shut down its QPX Express flights API in 2018. Google Flights Scraper returns Google Flights results as data.

**Are prices per person?**
Prices include taxes and cover all passengers; round trips show the round-trip total.

**Can it send me flight price alerts?**
Yes. Schedule a search with Only fare drops on: each run saves flights only when the cheapest fare drops, with the previous price, and the task's Integrations tab sends them to Slack, email or a webhook. A run with no drop saves nothing.

## More from AutomationNation

- [AI Visibility Tracker](https://apify.com/automationnation/ai-visibility-tracker) — $0.05 per answer checked ($0.04 on Gold) + $0.50 per optional report · [GitHub examples](https://github.com/retracn/ai-visibility-tracker)
- [Google Jobs Scraper](https://apify.com/automationnation/google-jobs-scraper) — $3.50 per 1,000 jobs from 21 Dec 2026 ($2 until then; $2.75 on Gold and above) + $0.03 per search · [GitHub examples](https://github.com/retracn/google-jobs-scraper)
- [YouTube Transcript Scraper](https://apify.com/automationnation/youtube-transcript-scraper) — $1 per 1,000 transcripts ($0.70 on Gold and above) · [GitHub examples](https://github.com/retracn/youtube-transcript-api)
- [Google Shopping Scraper](https://apify.com/automationnation/google-shopping-scraper) — $1 per 1,000 products ($0.80 on Gold and above) · [GitHub examples](https://github.com/retracn/google-shopping-scraper)
- [Google Hotels Scraper](https://apify.com/automationnation/google-hotels-scraper) — $1 per 1,000 hotels ($0.80 on Gold and above) · [GitHub examples](https://github.com/retracn/google-hotels-scraper)
- [Google Ads Transparency Scraper](https://apify.com/automationnation/google-ads-transparency-scraper) — $1 per 1,000 ads ($0.80 on Gold and above) · [GitHub examples](https://github.com/retracn/google-ads-transparency-scraper)
- [Google News Scraper](https://apify.com/automationnation/google-news-scraper) — $1 per 1,000 articles ($0.80 on Gold and above) · [GitHub examples](https://github.com/retracn/google-news-scraper)
- [Google Images Scraper](https://apify.com/automationnation/google-images-scraper) — $0.25 per 1,000 images ($0.20 on Gold and above) · [GitHub examples](https://github.com/retracn/google-images-scraper)
- [Google Custom Search API Alternative](https://apify.com/automationnation/google-custom-search-api) — $5 per 1,000 searches of up to 10 results ($4 on Gold and above) · [GitHub examples](https://github.com/retracn/google-custom-search-api-alternative)
- [Google Videos Scraper](https://apify.com/automationnation/google-videos-scraper) — $1 per 1,000 videos ($0.80 on Gold and above) · [GitHub examples](https://github.com/retracn/google-videos-scraper)
- [Google Trends Scraper](https://apify.com/automationnation/google-trends-scraper) — $1 per 1,000 keyword reports ($0.27–$0.90 on paid plans) · $0.50 per 1,000 trending searches · [GitHub examples](https://github.com/retracn/google-trends-scraper)
- [App Store Reviews Scraper](https://apify.com/automationnation/app-store-reviews-scraper) — $0.08 per 1,000 reviews ($0.05–$0.07 on paid plans) · [GitHub examples](https://github.com/retracn/app-store-reviews-scraper)
- [Google Play Reviews Scraper](https://apify.com/automationnation/google-play-reviews-scraper) — $0.08 per 1,000 reviews ($0.05–$0.07 on paid plans) · [GitHub examples](https://github.com/retracn/google-play-reviews-scraper)
- [AEO & GEO Tracker — Google AI Overview Citation Checker](https://apify.com/automationnation/aeo-auditor) — $0.04 per keyword ($0.036 on Silver, $0.032 on Gold), no run fee · [GitHub examples](https://github.com/retracn/google-ai-overview-tracker)
- [Google Maps Leads Scraper](https://apify.com/automationnation/google-maps-leads) — $0.015 per lead ($0.012 on Gold); $0.05 per business found with the no-website or unclaimed filters · [GitHub examples](https://github.com/retracn/google-maps-leads-scraper)
- [Google Maps Leads Scraper UK](https://apify.com/automationnation/uk-business-leads) — $0.025 per lead ($0.02 on Gold) · [GitHub examples](https://github.com/retracn/uk-business-leads-google-maps)
- [UK Companies House Leads — Filing Signals & AI Outreach](https://apify.com/automationnation/companies-house-leads) — $0.005 per lead
- [Company Email Finder: Website Emails & UK Directors](https://apify.com/automationnation/contact-waterfall-enrichment) — $0.015 per company
- [Firecrawl-Compatible API](https://apify.com/automationnation/firecrawl-compatible-api) — $1 per 1,000 pages, $5 per 1,000 searches, $2 per 1,000 maps ($0.80 per 1,000 pages on Gold and above) · [GitHub examples](https://github.com/retracn/firecrawl-v1-api-alternative)
- [Career Site Jobs API](https://apify.com/automationnation/career-site-jobs-api) — $2 per 1,000 jobs ($1.50 on Gold and above) · [GitHub examples](https://github.com/retracn/greenhouse-lever-ashby-jobs-api)
- [YouTube Search & Channel Scraper](https://apify.com/automationnation/youtube-search-scraper) — $1 per 1,000 results + $1.50 per 1,000 full video details ($0.80 / $1.20 on Gold and above) · [GitHub examples](https://github.com/retracn/youtube-search-api-no-quota)
- [Keyword Suggestions Scraper](https://apify.com/automationnation/keyword-suggestions-scraper) — $0.50 per 1,000 keywords ($0.40 on Gold and above) · [GitHub examples](https://github.com/retracn/keyword-suggestions-api)
- [PDF & Word to Markdown](https://apify.com/automationnation/document-to-markdown) — $2 per 1,000 documents ($1.50 on Gold and above) · [GitHub examples](https://github.com/retracn/pdf-to-markdown-api)
- [Website Screenshot API](https://apify.com/automationnation/website-screenshot-api) — $1.50 per 1,000 screenshots ($1.20 on Gold and above) · [GitHub examples](https://github.com/retracn/website-screenshot-api)
- [YouTube Comments Scraper](https://apify.com/automationnation/youtube-comments-scraper) — $0.50 per 1,000 comments ($0.40 on Gold and above)
- [Website Technology Lookup](https://apify.com/automationnation/website-tech-detector) — $2 per 1,000 websites ($1.50 on Gold and above)
- [All Actors and guides](https://retracn.github.io/automationnation-actors/) · [AI visibility trackers compared](https://retracn.github.io/automationnation-actors/compare/ai-visibility-trackers/) · [Google Jobs scrapers compared](https://retracn.github.io/automationnation-actors/compare/google-jobs-scrapers/) · [Google Trends scrapers compared](https://retracn.github.io/automationnation-actors/compare/google-trends-scrapers/) · [App Store review scrapers compared](https://retracn.github.io/automationnation-actors/compare/app-store-review-scrapers/) · [Google Play review scrapers compared](https://retracn.github.io/automationnation-actors/compare/google-play-review-scrapers/) · [YouTube transcript scrapers compared](https://retracn.github.io/automationnation-actors/compare/youtube-transcript-scrapers/) · [Google Flights scrapers compared](https://retracn.github.io/automationnation-actors/compare/google-flights-scrapers/) · [Google Hotels scrapers compared](https://retracn.github.io/automationnation-actors/compare/google-hotels-scrapers/) · [Google Ads Transparency scrapers compared](https://retracn.github.io/automationnation-actors/compare/google-ads-transparency-scrapers/) · [Google Shopping scrapers compared](https://retracn.github.io/automationnation-actors/compare/google-shopping-scrapers/) · [Google News scrapers compared](https://retracn.github.io/automationnation-actors/compare/google-news-scrapers/) · [Google Search APIs compared](https://retracn.github.io/automationnation-actors/compare/google-search-apis/) · [Website to markdown crawlers compared](https://retracn.github.io/automationnation-actors/compare/website-to-markdown-scrapers/) · [AI Overview trackers compared](https://retracn.github.io/automationnation-actors/compare/ai-overview-trackers/) · [Keyword suggestion scrapers compared](https://retracn.github.io/automationnation-actors/compare/keyword-suggestion-scrapers/) · [Career site job scrapers compared](https://retracn.github.io/automationnation-actors/compare/career-site-job-scrapers/) · [YouTube search scrapers compared](https://retracn.github.io/automationnation-actors/compare/youtube-search-scrapers/) · [PDF to Markdown converters compared](https://retracn.github.io/automationnation-actors/compare/pdf-to-markdown-converters/) · [Website screenshot APIs compared](https://retracn.github.io/automationnation-actors/compare/website-screenshot-apis/)

---

This repository holds usage examples. The scraper itself runs on the [Apify platform](https://apify.com/automationnation/google-flights-scraper); you need a free Apify account and API token. Examples are MIT licensed.
