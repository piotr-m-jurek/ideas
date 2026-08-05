# Bullet Journal TUI — Schema

## notebooks
| Column | Type | Notes |
|--------|------|-------|
| `id` | text (ulid) | PK |
| `created_at` | datetime | |
| `updated_at` | datetime | |
| `name` | text | |
| `date_from` | date | |
| `date_to` | date | nullable — open-ended until closed |

## collections
| Column | Type | Notes |
|--------|------|-------|
| `id` | text (ulid) | PK |
| `created_at` | datetime | |
| `updated_at` | datetime | |
| `notebook_id` | text | FK → notebooks |
| `type` | enum | future_log \| monthly_log \| weekly_log \| habit_tracker \| project \| collection |
| `name` | text | |
| `is_favorited` | boolean | surfaces in quick-switch (max 5–6) |

> **Index** is not a collection — it is a UI view over all collections in the current notebook.
> **Daily Log** is not a collection — it is a UI view over entries filtered by date.

## projects
| Column | Type | Notes |
|--------|------|-------|
| `id` | text (ulid) | PK |
| `created_at` | datetime | |
| `updated_at` | datetime | |
| `collection_id` | text | FK → collections |
| `description` | text | nullable |
| `status` | enum | triage \| active \| complete \| abandoned |

## habit_trackers
| Column | Type | Notes |
|--------|------|-------|
| `id` | text (ulid) | PK |
| `created_at` | datetime | |
| `updated_at` | datetime | |
| `collection_id` | text | FK → collections |

## habits
| Column | Type | Notes |
|--------|------|-------|
| `id` | text (ulid) | PK |
| `created_at` | datetime | |
| `updated_at` | datetime | |
| `archived_at` | datetime | nullable |
| `habit_tracker_id` | text | FK → habit_trackers |
| `name` | text | |

## habit_checks
| Column | Type | Notes |
|--------|------|-------|
| `id` | text (ulid) | PK |
| `created_at` | datetime | |
| `updated_at` | datetime | |
| `habit_id` | text | FK → habits |
| `date` | date | YYYY-MM-DD |
| `done` | boolean | |

## entries
| Column | Type | Notes |
|--------|------|-------|
| `id` | text (ulid) | PK |
| `created_at` | datetime | |
| `updated_at` | datetime | |
| `notebook_id` | text | FK → notebooks (denormalized) |
| `collection_id` | text | FK → collections, nullable — null means entry lives in daily view anchored by `created_at` |
| `content` | text | |
| `type` | enum | task \| note |
| `state` | enum | open \| complete \| migrated \| scheduled \| struck |
| `signifier` | text | nullable — symbol character, user-defined |

## entry_links
| Column | Type | Notes |
|--------|------|-------|
| `id` | text (ulid) | PK |
| `created_at` | datetime | |
| `updated_at` | datetime | |
| `entry_id` | text | FK → entries |
| `target_type` | enum | habit \| project |
| `target_id` | text | FK to habits.id or projects.id depending on target_type |

## audit_log
| Column | Type | Notes |
|--------|------|-------|
| `id` | text (ulid) | PK |
| `entity_type` | text | table name |
| `entity_id` | text | |
| `field` | text | column that changed |
| `old_value` | text | serialized |
| `new_value` | text | serialized |
| `changed_at` | datetime | |

---

## Notes

- All PKs are ULIDs — sortable, collision-safe, no autoincrement
- Migration = update `collection_id` on entry; audit log captures the trail
- Entry with null `collection_id` belongs to the notebook directly; canonical position = `created_at` date
- Signifier stored as raw symbol string on entry; junction table migration is straightforward if multi-signifier is needed later
- Weekly Log is optional — created by user, same mechanics as Monthly Log
