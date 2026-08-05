# Bullet Journal — Definitions

## Entry Types

| Type | Symbol | Description |
|------|--------|-------------|
| Task | `•` | Actionable item |
| Note | `–` | Fact, idea, observation — not actionable |

> Events blur into tasks in practice — no distinct Event type.

## Task States

| Symbol | State | Meaning |
|--------|-------|---------|
| `•` | Open | Not done |
| `X` | Complete | Done |
| `>` | Migrated | Moved forward to next Monthly Log or Collection |
| `<` | Scheduled | Moved to Future Log; has a specific future date |
| ~~`•`~~ | Struck | No longer relevant; dropped |

- **Migrate** `>` — still relevant but undone; moved forward during monthly reflection
- **Schedule** `<` — belongs to a specific future date; moved to Future Log

## Entry Data Model

- `content` — freeform text
- `type` — task | note
- `state` — open | complete | migrated | scheduled | struck
- `signifier` — optional
- `collection` — canonical home
- `links` — references to named habits or projects

## Signifiers

| Symbol | Meaning |
|--------|---------|
| `*` | Priority |
| `!` | Inspiration |

Applicable to any entry type. User-configurable — defaults provided, user can extend.

## Linking Model

- Each entry lives in one canonical collection
- Entries link to named targets: a habit by name, or a project by name
- No duplication — entry exists once, visible in origin and linked target

Examples:
- "did 50 pushups" in Daily Log → linked to `Training` habit
- "reviewed PR" in Daily Log → linked to `Auth` project

## Collections

**Index** — entry point; lists all collections; navigate and create from here

**Future Log** — tasks/events beyond the current month; no notes

**Monthly Log**
- Tasks belonging to this month not yet assigned to a specific day

**Daily Log** — emerges when the first entry of a day is created; no entry = no log

## Project

Distinct from a Collection — has a lifecycle.

| Field | Description |
|-------|-------------|
| `title` | Name (used as link target) |
| `description` | Freeform goal |
| `status` | triage \| active \| complete \| abandoned |

- Tasks with a due date appear in Daily Log on that date
- Daily Log entries linked to project appear in its timeline view
- Project view = chronological timeline of linked entries

## Habit Tracker

- Named habits, user-configurable
- Boolean per day — done or not
- Detail lives in a linked Daily Log entry

## Reflection & Migration

**Daily** (~5 min, end of day):
1. Mark completed `X`
2. Remaining: migrate `>`, schedule `<`, or strike through

**Monthly** (before next month):
1. Migrate still-relevant tasks forward
2. Schedule future-dated tasks to Future Log
3. Strike through irrelevant tasks
4. Overdue tasks surface here — not via auto-notifications

> If a task isn't worth rewriting, it probably isn't worth doing.

## Rapid Logging

Terse capture with bullet symbols. Strip to essentials — no prose, no rumination.
