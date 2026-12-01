# Data Model: Dry-Run Summary for ConfigWeaver

All entities are in memory for one run. Nothing is persisted.

## Plan item

One line of the plan file, counted once.

| Field | Type | Required | Rules |
|---|---|---|---|
| `id` | string | Yes | Non-empty, printable |
| `outcome` | string | Yes | Lowercase word, optionally hyphenated (`^[a-z]+(-[a-z]+)*$`). Recognized: `add`, `update`, `remove`, `unchanged` |
| `resources` | integer | No (default 1) | At least 1; booleans are rejected. Never affects counts |
| `details` | list of strings | No (default empty) | Each printable. May contain sensitive values |

Unknown fields, wrong types, or a rule violation make the record malformed.

## Itemized plan

The ordered plan items followed by the end marker `{"end": true}`. It is **complete** only when the marker is read and nothing follows it. A complete plan may contain no items. Unchanged items are listed like any other (FR-008).

## Dry-run summary

| Field | Type | Meaning |
|---|---|---|
| `additions` | integer ≥ 0 | Written items with outcome `add` |
| `updates` | integer ≥ 0 | Written items with outcome `update` |
| `removals` | integer ≥ 0 | Written items with outcome `remove` |
| `unchanged` | integer ≥ 0 | Written items with outcome `unchanged` |
| `has_unrecognized` | boolean | At least one written item had another outcome |
| `run_finished` | boolean | The complete itemized plan was processed |

Derived:

- `complete` = `run_finished` and not `has_unrecognized`
- `no_changes` = `complete` and `additions + updates + removals = 0`

The summary stores no identifiers, details, or resource numbers (FR-005).

## States

```mermaid
stateDiagram-v2
    [*] --> Running
    Running --> Running: item written and counted
    Running --> Finished: end marker, nothing after it
    Running --> Failed: open, read, validation, or unexpected error
    Finished --> Complete: all outcomes recognized
    Finished --> Incomplete: any unrecognized outcome
    Failed --> Incomplete
```

An interrupt, kill, or failed stdout write ends the run with no summary (research D10).
