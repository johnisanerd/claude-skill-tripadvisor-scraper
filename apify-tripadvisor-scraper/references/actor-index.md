# Actor index: Tripadvisor API

The primary Actor for this skill, plus the Actors worth chaining for adjacent intents. The agent reads this after `SKILL.md` to pick the right Actor for a specific user intent.

| Platform | User intent | Actor ID | Tier | Notes |
|----------|-------------|----------|------|-------|
| Tripadvisor API | tripadvisor scraper | `johnvc/tripadvisor-api` | community | Pay per event: `place_returned` about $0.0005 per place returned in search mode; `review_returned` about $0.0015 per review returned in reviews mode. |

## Chain with adjacent Actors

| User intent | Actor ID | Notes |
|-------------|----------|-------|
| United States business reviews instead of travel | `johnvc/yelp-search-api` | Yelp search, place details and reviews. |
| Restaurant reservation reviews | `johnvc/opentable-reviews-api` | OpenTable diner reviews with dined dates. |
| Hotel rates and availability | `johnvc/google-hotels-search-scraper` | Google Hotels prices for the same properties. |

## How to extend

1. Fetch the input schema: `apify actors info "johnvc/tripadvisor-api" --input --json --user-agent apify-awesome-skills/apify-tripadvisor-scraper 2>/dev/null`
2. Add a row above with the user intent that should trigger it.

Note: `Tier` here is `community` because these are third-party Actors published by John Cole on the Apify Store, not Apify-maintained Actors.
