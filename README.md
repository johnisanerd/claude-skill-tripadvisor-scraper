# claude-skill-tripadvisor-scraper

A [Claude and agent skill](https://agentskills.io/specification) for tripadvisor scraper, powered by the [Tripadvisor API](https://apify.com/johnvc/tripadvisor-api?fpr=9n7kx3&fp_sid=skillrepo) on Apify. Installs in Claude Code, Cursor, and other skills-compatible agents.

## What it does

Give it a query and search mode returns ranked Tripadvisor places with rating, review count, location, and a placeId; reviews mode turns any placeId into full review rows with text, rating, review date, trip date and type, language, and author fields. Ten regional domains, paging handled, pay per result.

## Install

```bash
npx skills add johnisanerd/claude-skill-tripadvisor-scraper
```

The skill lives in the `apify-tripadvisor-scraper/` folder. You can also copy that folder straight into your agent's skills directory.

## Powered by

- Actor: [Tripadvisor API](https://apify.com/johnvc/tripadvisor-api?fpr=9n7kx3&fp_sid=skillrepo) (pay per event, MCP-ready)
- Companion skill: [claude-skill-tripadvisor-hotel-reviews](https://github.com/johnisanerd/claude-skill-tripadvisor-hotel-reviews)

## License

MIT
