# anton-tech :: DECISION LOG

Newest first. One heading per decision, `## D-NNN :: TITLE IN CAPITALS`, ids never reused.
Link as `DECISIONS.md#d-nnn--title-in-lowercase`. This file is never deleted, renamed or
replaced by a snapshot; archiving means lifting content out and leaving the file standing.

Each entry says who decided and when, the ruling in one bold paragraph, what was
**Rejected**, and the **Consequence**. Add **Revisit** when the ruling is a deliberate trade.

## D-003 :: POSTS ARE WRITTEN IN THE WRITING REPO AND ALWAYS MERGED BY A PERSON

**Decided 2026-12-08 by the operator.** **Blog posts are drafted by the content loop in the
private writing repo and arrive here as post-only pull requests. `published posts` is a
human-only category: the operator reads every post and merges it on the Tuesday it ships.**

**Rejected:** a content stream in this repo, because content stories draw on private source
material and this repo is public; auto-merging posts on a clean verdict.

**Consequence:** this repo's queue holds site work only (stream B). Amends D-002.

## D-002 :: MERGE ON CLEAN VERDICT, DEPLOY/CI AND BRANDING WAIT FOR A PERSON

**Decided 2026-12-08 by the operator.** **The orchestrator may merge a story pull request on a
clean `pr-judge` verdict. Stories in the deploy/CI or branding categories always wait for a
person.** A merge to `main` publishes www.anton-tech.com through `pages.yaml`.

**Rejected:** `never`, which leaves every merge to a person; posts as a human-only category,
for now.

**Consequence:** a clean verdict on a content story ships it live without a human click.

**Amended by D-003:** posts became human-only.

## D-001 :: STORIES ARE IMPLEMENTED BY THE STORY LOOP

**Decided 2026-12-08 by the operator.** Work is filed as story files under `tasks/stories/` and
drained by `/story-loop` against the adapter in `tasks/story-loop.md`.

**Rejected:** a forge issue tracker as a parallel queue. Two queues drift.

**Consequence:** a story that is not a file in `tasks/stories/` does not exist to the loop.
