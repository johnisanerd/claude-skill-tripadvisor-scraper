---
name: apify-tripadvisor-scraper
description: Scrape Tripadvisor places and reviews into structured JSON with the Apify Tripadvisor API Actor (johnvc/tripadvisor-api). Search mode returns ranked places for any query with placeType, rating, reviewCount, location and a placeId; reviews mode takes that placeId and returns full reviews with title, text, rating, reviewDate, tripDate, tripType, language and authorName, 10 per upstream page with paging handled for you. Ten regional domains from www.tripadvisor.com to www.tripadvisor.de. Use when the user wants a tripadvisor scraper, tripadvisor scraping, a tripadvisor api without official access, tripadvisor data export to JSON or CSV, or hotel, restaurant and attraction data from code. Pay per result, MCP-ready for Claude and other AI agents.
author: John Cole
author_url: https://github.com/johnisanerd
license: MIT
metadata:
  version: "1.0"
---

# Tripadvisor Scraper. Places and Reviews as Structured JSON

A Tripadvisor scraper with no browser automation to babysit. One call searches places; a second call turns any placeId into that place's full reviews as JSON rows.

## When to use this skill

- The user wants a "tripadvisor scraper" or asks about "tripadvisor scraping" from code.
- They want Tripadvisor hotel, restaurant, or attraction listings as JSON or CSV.
- They have a place and need its reviews exported with dates, ratings, and trip context.
- They want a regional Tripadvisor site (UK, Germany, France, Brazil and 6 more) instead of the US one.

Not for: hotel prices and availability (use Google Hotels, see `references/actor-index.md`), US local business reviews (Yelp is stronger there), or building a sentiment dataset in one step (use the companion apify-tripadvisor-hotel-reviews skill).

## What you get

One dataset row per place (search mode) or per review (reviews mode). `resultType` tells them apart.

- Search rows: `position`, `title`, `placeType`, `rating`, `reviewCount`, `location`, `description`, `placeId`, `url`, `thumbnail`
- Review rows: `placeId`, `reviewId`, `title`, `snippet` (the review text), `rating`, `reviewDate`, `tripDate`, `tripType`, `language`, `votes`, `authorName`, `authorUsername`, `authorContributions`, `url`
- Both: `resultType`, `query` echo, `errorMessage` on the single row a failed run emits

## Prerequisites

- Apify account (sign up at https://apify.com?fpr=9n7kx3&fp_sid=skillrepo).
- Authentication via `apify login`, or an `APIFY_TOKEN` environment variable (Apify Console, Settings, Integrations).

## The Actor

- Store page: https://apify.com/johnvc/tripadvisor-api?fpr=9n7kx3&fp_sid=skillrepo
- Actor ID: `johnvc/tripadvisor-api`
- Pricing: pay per event; see the cost section below and `references/gotchas.md` for live-price commands.

## Run it with the Apify CLI

Search places (30 hotels in Paris):

```bash
apify actors call "johnvc/tripadvisor-api" -i '{"search_mode":"search","query":"hotels in paris","max_results":30}' \
  --json \
  --user-agent apify-awesome-skills/apify-tripadvisor-scraper \
  2>/dev/null
```

Reviews for one place by placeId (50 reviews):

```bash
apify actors call "johnvc/tripadvisor-api" -i '{"search_mode":"reviews","place_id":"188151","max_results":50}' \
  --json \
  --user-agent apify-awesome-skills/apify-tripadvisor-scraper \
  2>/dev/null
```

Confirm live pricing and the input schema before a large batch:

```bash
apify actors info "johnvc/tripadvisor-api" --json \
  --user-agent apify-awesome-skills/apify-tripadvisor-scraper \
  2>/dev/null
```

Every call carries the three flags this repo expects: `--json`, `--user-agent apify-awesome-skills/apify-tripadvisor-scraper`, and `2>/dev/null`.

## Run it from Claude or another AI agent (MCP)

The Actor is MCP-ready. Add the hosted server URL:

`https://mcp.apify.com/?tools=actors,docs,johnvc/tripadvisor-api`

Then ask, for example: "Search Tripadvisor for boutique hotels in Lisbon and give me the top 10 with ratings and placeIds." MCP setup docs: https://docs.apify.com/platform/integrations/mcp

## Workflow

1. Pick the mode. `search` finds places; `reviews` needs a `place_id`.
2. Search first when you only have a name. The row's `placeId` is the key for reviews mode.
3. Set `tripadvisor_domain` if the user cares about a regional site; it shifts language and review mix.
4. Bound the volume with `max_results` (default 100). Reviews arrive 10 per upstream page.
5. Estimate cost, run, then read rows; filter by `resultType` when you mix modes in one dataset.

## Inputs

- `search_mode` (enum `search`, `reviews`, required, default `search`)
- `query` (string): what to search for, for example "hotels in paris"
- `place_id` (string): Tripadvisor location id, required for `reviews` mode; search rows return it as `placeId`
- `place_types` (array): optional place-type filter for search, for example hotels or restaurants
- `max_results` (integer, default 100): the cost driver
- `tripadvisor_domain` (enum of 10 regional domains, default `www.tripadvisor.com`): switches the regional site, for example `www.tripadvisor.co.uk` or `www.tripadvisor.de`

## Cost

Billing is pay per event, plus a negligible platform fee per dataset row. Prices below are the BRONZE tier at the time of writing; confirm live prices with the info command above.

- Search: about $0.0005 per place row. A 100-place search is about $0.05.
- Reviews: about $0.0015 per review row. 100 reviews are about $0.15.

Suggested confirmation thresholds: warn the user over about $5; get explicit confirmation over about $20. Present cost as "around $X", never a guarantee.

## Honest limits

- Search covers hotels, restaurants, and attractions; there is no standalone place-detail mode, so per-place metadata comes from the search row itself.
- `tripDate` and `tripType` fill only when the reviewer supplied them.
- Review `language` reflects the review, not a filter; use a regional domain to shift the mix.
- Rankings reflect Tripadvisor at crawl time and can move between runs.

## Troubleshooting

- Zero search rows: broaden the query or drop `place_types`; ultra-narrow queries can miss.
- Zero review rows: the `place_id` is wrong or the place has no reviews; re-run search and copy `placeId` exactly.
- One `errorMessage` row: the upstream fetch failed cleanly; the message says whether to retry or fix input.

See `references/gotchas.md` for cost guardrails and error recovery, and `references/actor-index.md` for the Actor routing table.

## Related Actors

- Yelp Search API: https://apify.com/johnvc/yelp-search-api?fpr=9n7kx3&fp_sid=skillrepo
- OpenTable Reviews API: https://apify.com/johnvc/opentable-reviews-api?fpr=9n7kx3&fp_sid=skillrepo
- Google Hotels Search: https://apify.com/johnvc/google-hotels-search-scraper?fpr=9n7kx3&fp_sid=skillrepo
