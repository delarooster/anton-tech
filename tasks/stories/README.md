# Story folders :: the state machine

The loop's index scans **`2_ready` first, then `1_backlog`, and nothing else.** Every other
folder here is a state the loop deliberately does not select from. That sentence is the
whole contract; the rest of this file is its consequences.

State is the folder a file sits in. No story carries a status field.

| Folder | Queue member | Means |
|---|---|---|
| `0_deferred` | no | Filed and consciously not being done. Later, or never |
| `1_backlog` | **yes** | Written, unblocked or blocked only by declared deps, not yet groomed |
| `2_ready` | **yes, first** | Groomed. Outranks everything in `1_backlog` regardless of id |
| `3_in-progress` | no | An implementer is in flight on it. Transient, one iteration only |
| `4_in-review` | no | Pull request open, verdict not yet clean |
| `5_blocked` | no | Returned `blocked`: underspecified, unstacked, bad return, unsatisfiable dep |
| `6_completed` | no | Merged, or on a branch whose only remaining step is the merge |
| `7_cancelled` | no | Will not be done. Kept so its id is never reused |

## `2_ready` is how you work out of alphabetical order

The index sorts alphabetically **inside** each folder, so while both sit in `1_backlog` an
`A.*` story outranks a `B.*` story on the letter alone. Priority is folder order, not file
order. **To promote a story, move it to `2_ready`.** There is no priority field.

Grooming into `2_ready` means: dependencies are parseable ids, the acceptance criteria are
testable as written, and nothing in the body says "decide X first". A story the loop would
have to ask a question about is not ready.

## `3_in-progress` is transient

It makes a crashed run visible in the tree. **Move the file out before appending the log
row**, so a resumed run sees a consistent tree. A story parked here resolves no
dependencies: dependencies are satisfied from the log first and `6_completed` second. A
stranded file here goes back to `1_backlog`.

## Never archive a story file

The loop log is untracked and starts empty on a fresh checkout, so `6_completed` is the only
durable record that a story finished. A completed story moved anywhere outside this tree is
invisible to dependency resolution, and every story that declares it stalls as
`dependency unsatisfiable`. Archiving a verdict is fine. Archiving a story is not.

## `Dependencies:` is machine-readable

It is split on whitespace and commas into ids. Write ids, or `none`. Prose on that line
parses as ids and breaks selection; put reasoning on its own line under a different key.

## Optional headers the loop reads

| Header | Meaning |
|---|---|
| `**Categories:**` | matched against the adapter's human-only categories; a match never merges unattended |
| `**Paths:**` | monorepo: the package paths whose commands the implementer runs |
| `**Repo:**` | workspace queue: the target repository, one row of the adapter's `## Repos` |

## Writing a story body

**Cite durable anchors, never line numbers.** A symbol name, an exported identifier, a
unique string literal, or the `git grep` that finds it. A count is fine if the story says how
to recompute it. Line numbers rot on the next reformat.

**Write shell criteria against tracked files: `git grep`, or an explicitly named file.**
`grep -r` over a tree walks ignored build output and vendored packages, and returns counts
that differ between a clean and a restored checkout.

## Filing a story means two files

A story is not filed until its epic's inventory table in `tasks/epics/` has a row linking
it. **Check that table for a reserved id before inventing a new one**; a reserved row is how
the same work avoids getting two ids.

## Empty folders

Every state folder carries a `.gitkeep`, because git does not track directories and each
must exist before the state it represents first occurs.
