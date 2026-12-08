# REVIEWS

Verdicts from the verifier (`pr-judge`). One file per pull request at
`~/.local/state/pr-verdicts/anton-tech/pr-<N>.md`, **outside every checkout**, overwritten on re-judgment. The
closeout commit copies each into `tasks/archive/reviews/`. This directory holds only this
README.

A verdict inside the checkout has no commit to ride: it is either left behind uncommitted or
lands on whatever branch happens to be checked out.

## Contract

Every verdict carries `VERDICT`, `BLOCKING`, `ESCALATION` and a `CONCERN:` line. `CONCERN:`
is surfaced verbatim whatever the score and never changes the route; `none` is its literal
value when there is nothing to report.

## Calibration

Until the verifier has been checked against pull requests whose answer was already known,
treat a verdict as one opinion. Record disagreements here:

| PR | Verifier said | Actually | Note |
|---|---|---|---|

A passing assertion is evidence only about the thing it actually resolved to. Green CI is
not evidence of what was asserted.

## Restoring a mutation

Mutation evidence is only real if the green half is real. Restore with
`git checkout -- <file>`, or `touch` the file after an `mv` restore: `mv` keeps the backup's
older mtime and incremental builds skip the recompile.

**Post pull requests:** their verdicts are archived in the private writing repo, never in
this public repo. A post verdict can quote private source material.
