# anton-tech

Project conventions for every coding agent. Keep this file under 32 KiB and self-contained:
not every harness follows imports.

## Commands

| Path | Setup | Build | Test | Lint | Typecheck | E2E |
|---|---|---|---|---|---|---|
| . |  | hugo --gc --minify | hugo --gc --minify --panicOnWarning --printPathWarnings -d "$(mktemp -d)" |  |  |  |

## Comments

Rare. One or two lines, only for a non-obvious *why* or a real trap. Never restate the code,
never narrate a change.

| Prose | Home |
|---|---|
| Why a story exists, what it must satisfy | `tasks/stories/` |
| A decision and the options rejected | `tasks/DECISIONS.md` |
| Why this diff looks like this | the pull request body |

Do not match surrounding comment density.

## Conventions

- Base branch is `main`. Nothing is pushed to it directly.
- Work is queued as story files; see `tasks/stories/README.md`. The loop's configuration is
  `tasks/story-loop.md`.
- `tasks/DECISIONS.md` is never deleted, renamed or replaced by a snapshot.
- No agent edits `tasks/` in the main checkout. `tasks/` changes ride a branch's closeout
  commit; verdicts live outside the repo, see `tasks/reviews/README.md`.
- Mark a pull request draft only because it is a draft. CI does not read draft status.
- Human-only categories, which always wait for a person to merge: deploy/CI, branding, published posts. A story
  declares its own with a `**Categories:**` header.
- Local stack policy: `none`. This is a static site with no local stack.
- No pull request CI exists yet: run the Test command before opening a pull request.
- Git write operations require an explicit command, except inside a `/story-loop` dispatch.
