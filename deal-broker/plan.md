# deal-broker — Build Plan

## Overview

Periodic CLI tool that scans user-configured retail shops for active promotions,
deduplicates against a local store, and sends an email digest of new and still-active deals.
Runs on Fly.io as a scheduled Machine (cron), exits after each scan.

---

## Tech Stack

| Concern    | Choice                        |
|------------|-------------------------------|
| Runtime    | Bun                           |
| Language   | TypeScript + Effect v4        |
| Scraping   | Playwright (Chromium)         |
| Database   | SQLite via Drizzle ORM        |
| Email      | Resend API                    |
| Deploy     | Fly.io (cron Machine)         |
| Config     | YAML + `fly secrets` for keys |

---

## Project Structure

```
deal-broker/
  src/
    config.ts              # load + validate YAML config (Effect Schema)
    shops/
      index.ts             # shop registry, resolves strategy per shop
      strategies/
        generic.ts         # Playwright-based scraper (default)
        ikea.ts            # IKEA-specific overrides
    promotions/
      detect.ts            # heuristics: %-off, was/now price, sale badges, countdowns
      dedupe.ts            # Drizzle + SQLite, tracks deal hashes
    notify/
      email.ts             # Resend SDK integration
      template.ts          # HTML email digest template
    run.ts                 # main Effect program — orchestrates one full scan
  deal-broker.yaml         # shops + email config (committed, no secrets)
  fly.toml                 # Fly.io Machine + volume config
  Dockerfile               # Bun + Playwright Chromium
  drizzle/                 # DB migrations
```

---

## Configuration (`deal-broker.yaml`)

```yaml
email:
  to: user@gmail.com
  from: scout@yourdomain.com   # verified Resend sender

shops:
  - name: Mango
    url: https://shop.mango.com/gb/women/outlet
    type: generic

  - name: Zara
    url: https://www.zara.com/uk/en/sale-l1335.html
    type: generic

  - name: IKEA
    url: https://www.ikea.com/gb/en/offers/
    type: ikea

  - name: Leroy Merlin
    url: https://www.leroymerlin.fr/promotions.html
    type: generic
```

Per-shop CSS selector overrides are optional — generic strategy uses heuristics when omitted.

---

## Promotion Detection Heuristics

The generic scraper looks for:

1. **Percentage text** — regex `/\d+%\s*off/i`
2. **Was/now price pairs** — two prices adjacent, second lower
3. **Sale class names** — `.sale`, `.discount`, `.promo`, `[data-sale]`, etc.
4. **URL keywords** — `/sale`, `/outlet`, `/offers`, `/clearance`
5. **Flash sale banners** — countdown timers, "ends in" text

Each deal is fingerprinted: `hash(shop + product_url + original_price + current_price)`.

---

## Deduplication Logic

| State                       | Action                                  |
|-----------------------------|-----------------------------------------|
| New deal (hash unseen)      | Save to DB, include in digest as new    |
| Seen deal, still active     | Update `last_seen`, include as "ongoing"|
| Seen deal, no longer found  | Mark `ended_at`, exclude from digest   |

---

## Effect v4 Design

- `Config` layer — reads and validates YAML at startup
- `ShopRegistry` layer — resolves scraping strategy per shop entry
- `Database` layer — Drizzle + SQLite at `/data/deal-broker.db`
- `Notifier` layer — Resend email client
- `Effect.forEach(shops, scanShop, { concurrency: 3 })` — bounded parallel scanning
- Playwright pages managed as `Effect.acquireRelease` resources
- Per-shop errors are caught and logged; one failing shop does not abort the run

---

## Fly.io Deployment

```toml
# fly.toml
[build]
  dockerfile = "Dockerfile"

[mounts]
  source = "deal_broker_data"
  destination = "/data"

[processes]
  scanner = "bun run src/run.ts"
```

Machine is scheduled via:
```
fly machine run --schedule every6h
```

Machine starts → scans all shops → sends digest if new/active deals found → exits.
Billed only for ~2–5 min of runtime per run.

SQLite volume at `/data/deal-broker.db` persists across runs.

Secrets managed via:
```
fly secrets set RESEND_API_KEY=re_...
```

---

## Build Order

1. Project init — `bun init`, Drizzle, Effect v4, Playwright, Resend SDK
2. Config layer — YAML schema + Effect Schema validation
3. Database layer — Drizzle schema + migrations
4. Generic Playwright scraper strategy
5. Deal detection heuristics
6. Deduplication logic
7. Resend email digest + HTML template
8. `run.ts` — wire all layers, Effect main program
9. Dockerfile + `fly.toml`
10. Deploy + smoke test on Fly.io

---

## V2 — LLM-Powered Promotion Extraction

Replace the heuristic-based `detect.ts` with an LLM extraction step.

**Motivation:** CSS selectors and regex break on site redesigns. An LLM can read
page text and return structured deal data with no selector maintenance.

### How it works

After Playwright fetches a page, strip it to readable text (remove nav, footer,
scripts) and send it to an LLM with a structured extraction prompt:

```
Given the following retail page text, extract all active promotions.
Return a JSON array matching the schema. If no promotions found, return [].
```

Response is validated against an Effect Schema:

```typescript
const Deal = Schema.Struct({
  product:        Schema.String,
  url:            Schema.optional(Schema.String),
  original_price: Schema.optional(Schema.String),
  current_price:  Schema.String,
  discount:       Schema.optional(Schema.String),  // e.g. "30% off"
  type:           Schema.Literal("percentage", "absolute", "clearance", "flash"),
  ends_at:        Schema.optional(Schema.String),
})
```

### Model choice

Gemini Flash or GPT-4o-mini — cheap, fast, sufficient for structured extraction.
Cost estimate: ~2–5k tokens per shop page, <$0.01 per run for 10 shops.

### Structure change

```
src/
  promotions/
    detect.ts        # v1: heuristics (kept, used as fallback)
    detect.llm.ts    # v2: LLM extraction
    detect.index.ts  # selects strategy based on config flag
```

### Config flag

```yaml
extraction: llm      # or "heuristic" (default)
llm:
  model: gemini-flash # or gpt-4o-mini
```

`LLM_API_KEY` added to Fly secrets.

### V2 Build Steps

1. Add LLM SDK (Vercel AI SDK or raw fetch)
2. Page-to-text cleaner (strip boilerplate from Playwright HTML)
3. `detect.llm.ts` — prompt + Effect Schema validation of response
4. `detect.index.ts` — strategy switcher
5. Fallback: if LLM returns empty or errors, fall back to heuristic
6. Smoke test across all configured shops
