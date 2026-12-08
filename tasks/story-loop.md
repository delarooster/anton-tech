# story-loop adapter

Per-repo configuration for the `story-loop` skill. Written once by `init-loop`, read on every
run. The skill's `adapter.md` is the field contract and `chain.md` holds the forge verbs;
this file only supplies values. Validate
with `loop-state.sh adapter-check tasks/story-loop.md`.

| Field | Value |
|---|---|
| Queue root | tasks/stories |
| Log path | tasks/loop-log.md |
| Base branch | main |
| Remote | origin |
| Stack mode | linear |
| Stack depth cap | 10 |
| Forge | gh |
| CI system | github-actions |
| CI wait | 4 |
| Verifier | pr-judge |
| Verdict dir | ~/.local/state/pr-verdicts/anton-tech |
| Review rubric | none |
| Unverifiable gates | none |
| Escalation threshold | 8 |
| Merge policy | clean-verdict |
| Human-only categories | deploy/CI, branding, published posts |
| Remediate should-fix | off |
| Setup command | none |
| Build command | hugo --gc --minify |
| Test command | hugo --gc --minify --panicOnWarning --printPathWarnings -d "$(mktemp -d)" |
| E2E command | none |
| E2E in PR CI | no |
| Narrowed e2e | none |
| Stack policy | none |
| Stack up command | none |
| Stack down command | none |
| Test DB command | none |
| Worktree env files | none |
| Scratch root | ${TMPDIR:-/tmp}/story-loop/anton-tech |
| Model tiers | implementer=standard verifier=standard filer=light |
| Implementer agent | story-implementer |
| Closeout by | orchestrator |
| Full runs at | implementer worktree: run the Test command before opening the pull request (no PR CI yet) |

## Commands

Per-path overrides of the command fields above; an empty cell falls back to the field. A
story's `**Paths:**` header selects the rows whose commands it must run.

| Path | Setup | Build | Test | Lint | Typecheck | E2E |
|---|---|---|---|---|---|---|
| . |  | hugo --gc --minify | hugo --gc --minify --panicOnWarning --printPathWarnings -d "$(mktemp -d)" |  |  |  |

## Repos

Workspace mode only: this queue feeds several repositories, each keeping its own adapter for
base, forge, commands and merge policy. A story's `**Repo:**` header names one row.

| Repo | Checkout | Adapter |
|---|---|---|


## Repo notes

- **Never push to `main`.** It is the chain root.
- **Closeout before merge.** The last commit on the branch moves the story to `6_completed`,
  copies the verdict into `tasks/archive/reviews/` and brings `CURRENT.md` current. It touches
  `tasks/` only. Nothing edits `tasks/` in the main checkout.
- **Depth is measured even when uncapped.** When a story touches a file an ancestor in the
  chain already touched, say so in the pull request body and the log row.
- **Post verdicts stay private.** A verdict on a post pull request is archived in the writing
  repo, never in `tasks/archive/reviews/` here.
- **Shared environments are seeded add-only.** No seed clears or rewrites data it did not add.

## Log format

`Story | Outcome | PR | Branch | Base | AC | CI | Verdict | Notes`. The log is untracked;
`6_completed` is the durable ledger.
