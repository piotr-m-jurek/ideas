# JobHawk - LLM-Powered Job Scraper

## Overview

Web scraper that visits configured URLs periodically, uses Claude to extract structured job listings, matches them against user-defined filters, and sends notifications for relevant matches.

## Stack

| Layer | Choice | Why |
|-------|--------|-----|
| Runtime | TypeScript / Node.js | Ecosystem fit |
| Scraping | Playwright via Crawlee | JS rendering, queue/retry, bot evasion |
| LLM | Anthropic Claude (claude-sonnet-4-20250514) | Structured extraction via tool use |
| Storage | SQLite (better-sqlite3 + Drizzle ORM) | Zero infra, WAL mode |
| CLI | citty | Zero-dep, TS-native |
| Web | Hono + html templates | Ultralight, zero-dep |
| Scheduler | node-cron | Simple periodic execution |
| Notifications | Abstract interface | Console now, Telegram/email later |

## Architecture

```
src/
  cli/         CLI commands (citty): add, list, run, filter, config, serve
  scraper/     Crawlee PlaywrightCrawler + page content extractor
  llm/         Anthropic SDK client, tool schemas, system prompts
  db/          Drizzle schema, SQLite init, query helpers
  matcher.ts   Filter matching logic (keyword, location, salary, remote, job type)
  notifier/    Notification interface + console implementation
  scheduler/   node-cron periodic scraping
  web/         Hono server, API routes, HTML page routes
  config.ts    App configuration (env + ~/.config/jobhawk/config.json)
```

## Data Model

**sources** - URLs to watch (url, name, cron schedule, enabled, last_scraped_at)
**jobs** - Extracted listings (title, company, location, salary, type, tags, content_hash for dedup)
**filters** - Match criteria (keywords, excluded, locations, remote_only, min_salary, job_types)
**matches** - Jobs that passed filters (job_id, filter_id, score 0-1, notified flag)

## Core Flow

1. Scrape: Crawlee visits source URLs with Playwright (full JS rendering)
2. Extract: Page HTML cleaned -> sent to Claude with tool-use schema -> structured JobPost[]
3. Dedup: SHA256 hash of title+company+url, skip if exists
4. Match: Each new job tested against active filters, score computed
5. Notify: Matches above threshold sent via configured channel
6. Store: Everything persisted to SQLite

## CLI Usage

```bash
# Setup
jobhawk config set anthropic-key sk-ant-...

# Add sources
jobhawk add "https://company.com/careers" --name "Company"
jobhawk add "https://jobs.example.com" --schedule "0 */2 * * *"  # every 2h

# Define filters
jobhawk filter add --name "Backend TS" --keywords "typescript,backend" --remote --min-salary 100000
jobhawk filter add --name "Rust jobs" --keywords "rust,systems" --exclude "junior,intern"

# Manual scrape
jobhawk run --all
jobhawk run --source 1

# View results
jobhawk list sources
jobhawk list jobs
jobhawk list matches

# Start dashboard + scheduler
jobhawk serve --port 3000
```

## Web Dashboard

- `/` - Overview: stats + recent matches
- `/sources` - All watched URLs
- `/jobs` - Browse discovered jobs
- `/matches` - Jobs matching your filters
- `/filters` - Manage filter sets
- `/api/*` - JSON API for all CRUD operations

## Future Work

- Notification channels: Telegram bot, email, Signal (via signal-cli)
- Per-site scraping handlers (LinkedIn, Indeed, etc.)
- Fuzzy dedup (similarity matching vs exact hash)
- Pagination support for multi-page job boards
- Rate limiting / politeness configuration
- Job detail page scraping (follow links from listing pages)
- Natural language filter mode (LLM-based matching)
