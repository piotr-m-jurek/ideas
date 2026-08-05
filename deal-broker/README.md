# deal-broker

Scans retail shops for promotions and sends you an email digest.

Configure a list of shops in a YAML file. Run on a schedule. Get an email when
there are new or ongoing deals — no duplicates, no noise.

## How it works

1. Reads shop URLs from `deal-broker.yaml`
2. Scrapes each shop using Playwright (handles JS-rendered pages)
3. Detects promotions: percentage discounts, price reductions, sale sections, flash sales
4. Compares against previously seen deals stored in SQLite
5. Sends an email digest via Resend with new and still-active deals
6. Exits — next run is triggered by the OS scheduler or Fly.io cron

## Deployment

Designed to run on **Fly.io** as a scheduled Machine. Boots, scans, sends email, exits.
SQLite database persists on a Fly volume between runs.

## Stack

- **Bun** — runtime
- **TypeScript + Effect v4** — language and effect system
- **Playwright** — headless browser scraping
- **Drizzle + SQLite** — deal persistence and deduplication
- **Resend** — transactional email
- **Fly.io** — hosting and scheduling
