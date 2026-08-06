# Gotchas: Tripadvisor API (`johnvc/tripadvisor-api`)

Cost guardrails, error recovery, and input quirks. The agent reads this on demand when building inputs or when a run fails.

## Cost guardrails

Pricing model: pay per event, plus a platform fee of about $0.00001 per dataset row. Charge events:

- `place_returned`: about $0.0005 per place returned in search mode (BRONZE tier at the time of writing).
- `review_returned`: about $0.0015 per review returned in reviews mode (BRONZE tier at the time of writing).

Confirm the live price before a large batch:

```bash
apify actors info "johnvc/tripadvisor-api" --json \
  --user-agent apify-awesome-skills/apify-tripadvisor-scraper \
  2>/dev/null
```

Worked estimates for this skill:

- Search: about $0.0005 per place row. A 100-place search is about $0.05.
- Reviews: about $0.0015 per review row. 100 reviews are about $0.15.

Suggested confirmation thresholds:

- Rough estimate over $5: warn the user.
- Rough estimate over $20: get explicit confirmation before running.
- Always present cost as "around $X", not a guarantee.

## Actor-specific notes

- Output shape: one dataset row per place (search mode) or per review (reviews mode). `resultType` says which.
- Search rows carry `placeId`. Pass it back as `place_id` with `search_mode` `reviews` to fetch that place's reviews; there is no standalone place-detail mode.
- Reviews page 10 at a time upstream, so `max_results` 50 means 5 upstream pages; the run handles paging for you.
- Review rows include `tripDate` and `tripType` when the reviewer filled them in; treat missing values as unknown.
- `language` on a review row is the review's language, not a filter. Use the regional `tripadvisor_domain` to shift the language mix.
- A query with zero matches finishes cleanly with a single `errorMessage` row instead of crashing; you are not charged for results that never arrived.

## Error recovery

- A failed run emits a single row whose `errorMessage` explains the failure in plain terms; rows that never arrived are not charged.
- Transient upstream failures: retry once before changing inputs.
- Input rejections happen before any charge; fix the named field and re-run.
- If a run stops early at your budget limit, rows already delivered are kept and billed; raise the limit or narrow the input.
