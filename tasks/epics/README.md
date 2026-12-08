# anton-tech :: EPICS

```
 ______________________________________________
|   REPOSITORY BACKLOG :: REFRESHED 2026-12-08   |
|______________________________________________|
```

The repository is the backlog source of truth. Story folder placement is authoritative for
delivery state; see [`../stories/README.md`](../stories/README.md). Current operational state
lives in [`../CURRENT.md`](../CURRENT.md), rulings in [`../DECISIONS.md`](../DECISIONS.md).

Epic folders use the story vocabulary: `0_deferred` has no active work, `1_backlog` has at
least one open or blocked item, `3_in-progress` is transient, `6_completed` has no remaining
scope, `7_cancelled` will not be done. Story folders win when an epic and a story disagree.

## Current Ledger

Counts story files. Recompute with
`for d in tasks/stories/*/; do printf '%s %s\n' "$d" "$(find "$d" -name '*.md' | wc -l)"; done`.

| State | Stories |
|---|---:|
| Completed | 0 |
| Backlog | 0 |
| Ready | 0 |
| Blocked | 0 |
| Deferred | 0 |
| Cancelled | 0 |

## Streams

Stream A is not used here: posts are written in the private writing repo and arrive as
post-only pull requests (D-003).

One letter per stream. Story ids are `<letter>.<n>`; files are `<letter>-<n>-<slug>.md`.

| Stream | Status | Story state |
|---|---|---|
| [B :: Site](1_backlog/B-site.md) | **OPEN** | 0 filed |
