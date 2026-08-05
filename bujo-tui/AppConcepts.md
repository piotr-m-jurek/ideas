# Bullet Journal TUI — App Concepts

UI-agnostic core. Domain logic decoupled from interface. First UI: TUI. Orthodox BuJo method.

## Stack

| Layer | Technology |
|-------|------------|
| Language | TypeScript |
| TUI | OpenTUI (under consideration) |
| Core | Effect (DI, UI-agnostic) |
| ORM | Drizzle |
| Database | SQLite |

## Storage

Single SQLite file on disk, user owns it. Sync via iCloud/Dropbox by placing file in a synced folder.

## V1 Scope

Single user. Configuration: SQLite file path, reflection prompting (toggle + interval).

## V2

- Sync engine (multi-device, multi-user)
- OS-level / push notifications for reflection
- Core must stay decoupled from storage layer from day one

## Collection Types (V1)

| Type | Lifecycle | Notes |
|------|-----------|-------|
| Habit Tracker | none | Named boolean habits, user-configurable |
| Project | triage \| active \| complete \| abandoned | Timeline view, bidirectional Daily Log links |
| Collection | none | Generic named container |

## Collection Lifecycle

**Auto-created:** Future Log, Monthly Log (one per month)

**Emergent:** Daily Log — exists only when an entry is created that day

**User-created:** Habit Tracker, Projects, generic Collections

## Navigation (TUI)

**Landing:** Today's Daily Log — pre-filled if entries exist, blank if not

**Quick-switch (always visible):**
- Index, Future Log, current Monthly Log
- Up to 5–6 user-favorited collections

**Index:** full list of all collections with type; select to navigate; create new collections from here

**Reflection prompt:** configurable; fires when unresolved tasks exist

## User's Usage Pattern

- Daily Log — primary capture
- Monthly Log — backlog for tasks that slipped the day/week
- Future Log — tasks beyond current month
- Habit Tracker — training, cooking, rest, reading, Spanish
- Index — navigation
